<script setup lang="ts" generic="T">
/**
 * Bar chart adapter.
 *
 * Accepts the `nuxt-charts` v2 `BarChartProps` config API and composes the
 * `vccs` `<BarChart>` + one `<Bar>` per series. Series come from `yAxis`
 * (the value keys); `categories` supplies each series' colour and label.
 *
 * `variant` picks how a bar is drawn: `"cubes"` swaps the rectangle for a
 * cube-grid column ({@link CubeBarShape}), while the patterned variants keep
 * the rectangle and paint it from a generated `<defs>` fill
 * ({@link BarVariantDefs}). All of them support single, grouped and stacked
 * series, and a category's own `variant` overrides the chart's for that series.
 *
 * A category with `type: "line"` is drawn as a `<Line>` instead, so a rate or
 * trend can sit over the bars — typically on its own axis via `yAxis`.
 * Vertical orientation only; horizontal charts keep drawing it as a bar.
 */
import { useChartUi } from "../composables/useChartUi";
import { isAnimated } from "../utils/animation";
import { computed, ref, useId } from "vue";
import {
  Bar,
  BarChart as VccsBarChart,
  ComposedChart,
  LabelList,
  Line,
  Rectangle,
} from "vccs";
import CartesianFrame from "./internal/CartesianFrame.vue";
import CubeBarShape from "./internal/CubeBarShape.vue";
import VariantBarShape from "./internal/VariantBarShape.vue";
import BarVariantDefs from "./internal/BarVariantDefs";
import type { BarCategory, BarChartProps } from "../types/charts";
import type { AxisId } from "../types/shared";
import {
  categoriesToSeries,
  normalizeCategories,
  PRIMARY_Y_AXIS_ID,
  type SeriesDescriptor,
} from "../utils/categories";
import {
  DEFAULT_CUBE_EMPTY_COLOR,
  DEFAULT_CUBE_GAP,
  DEFAULT_CUBE_RADIUS,
  DEFAULT_CUBE_SIZE,
} from "../utils/cubes";
import { curveTypeToVccs } from "../utils/curve";
import { PATTERNED_BAR_VARIANTS, variantId, type BarVariant } from "../utils/variants";

const props = withDefaults(defineProps<BarChartProps<T>>(), {
  accessibleDataTable: true,
  backgroundFade: true,
  variant: "solid",
  cubeGap: DEFAULT_CUBE_GAP,
  cubeRadius: DEFAULT_CUBE_RADIUS,
  cubeSize: DEFAULT_CUBE_SIZE,
  cubeEmptyColor: DEFAULT_CUBE_EMPTY_COLOR,
});
useChartUi("barChart", props);

/** Scopes this chart's `<defs>` ids so several charts on a page never collide. */
const variantScope = useId();

/** Whether any series paints from a generated pattern rather than a flat colour. */
const hasPatterned = computed(() =>
  series.value.some((s) => PATTERNED_BAR_VARIANTS.includes(s.variant)),
);

/**
 * A custom `#shape` is only worth its cost when something about the bar's
 * geometry actually changes; the plain variants stay on the `vccs` rectangle.
 */
function usesVariantShape(variant: BarVariant): boolean {
  return variant === "stripped" || props.bufferBar === true || props.glow === true;
}

/**
 * Variant one series resolved to. The `#shape` slot reads it through this
 * lookup because `vccs` captures the slot once, so a series object closed over
 * by the slot would keep its first variant.
 */
function variantOf(dataKey: string): BarVariant {
  return series.value.find((s) => s.dataKey === dataKey)?.variant ?? props.variant;
}

/** Series colour for the outline a `hatched-outline` bar draws around its hatch. */
function outlineFor(dataKey: string, color: string | undefined): string | undefined {
  return variantOf(dataKey) === "hatched-outline" ? color : undefined;
}

/**
 * Index of the row the pointer is over, or `null`. Only tracked when
 * `hoverHighlight` is on, so the default chart does no work per mousemove.
 */
const hoveredIndex = ref<number | null>(null);

/** Row index of the final bar — the one `bufferBar` renders as a projection. */
const lastIndex = computed(() => props.data.length - 1);

/**
 * Row index holding the largest total across the plotted series, or `null` when
 * `maxHighlight` is off. Summing the series means a grouped or stacked chart
 * highlights the tallest *category*, which is what the eye reads as the peak.
 */
const maxIndex = computed<number | null>(() => {
  if (!props.maxHighlight) return null;

  let best = -1;
  let bestTotal = Number.NEGATIVE_INFINITY;

  props.data.forEach((row, index) => {
    const total = series.value.reduce((sum, s) => {
      const value = (row as Record<string, unknown>)[s.dataKey];
      return sum + (typeof value === "number" ? value : 0);
    }, 0);
    if (total > bestTotal) {
      bestTotal = total;
      best = index;
    }
  });

  return best >= 0 ? best : null;
});

/**
 * Adapt the v2 `valueLabel.label(d, index)` callback to the `vccs` `LabelList`
 * `valueAccessor(entry, index)`. v2 reads the value off `d.y`, so expose both
 * `y` and the raw `entry` fields to the user callback.
 */
const valueAccessor = computed(() => {
  const fn = props.valueLabel?.label;
  if (!fn) return undefined;
  return (
    entry: { value?: number | string | Array<number | string> },
    index: number,
  ): string | number => {
    const y = Array.isArray(entry.value) ? entry.value[entry.value.length - 1] : entry.value;
    return fn({ ...entry, y }, index);
  };
});

const categories = computed(() => normalizeCategories<BarCategory>(props.categories));

/** Index categories by key so a `yAxis` entry can look up its colour / label. */
const categoryByKey = computed(() => {
  const map = new Map<string, SeriesDescriptor>();
  for (const s of categoriesToSeries(props.categories)) map.set(s.dataKey, s);
  return map;
});

/** One descriptor per `yAxis` value key, enriched from `categories`. */
const allSeries = computed(() =>
  (props.yAxis ?? Object.keys(categories.value)).map((key) => {
    const k = String(key);
    const cat = categoryByKey.value.get(k);
    return {
      dataKey: k,
      name: cat?.name ?? k,
      color: cat?.color,
      hidden: cat?.hidden ?? false,
      yAxisId: cat?.yAxisId ?? PRIMARY_Y_AXIS_ID,
      dashArray: cat?.dashArray,
      isLine: categories.value[k]?.type === "line" && props.orientation !== "horizontal",
      variant: categories.value[k]?.variant ?? props.variant,
    };
  }),
);

/** Series drawn as bars; every bar-specific feature works on these only. */
const series = computed(() => allSeries.value.filter((s) => !s.isLine));

/** Series drawn as lines over the bars. */
const lineSeries = computed(() => allSeries.value.filter((s) => s.isLine));

const curve = computed(() => curveTypeToVccs(props.curveType));

/** `vccs` only draws a `<Line>` inside a line or composed chart container. */
const chartContainer = computed(() => (lineSeries.value.length ? ComposedChart : VccsBarChart));

/** Series narrowed to those with a resolved colour, which the `<defs>` need. */
const paintedSeries = computed(() =>
  series.value
    .filter((s) => typeof s.color === "string")
    .map((s) => ({ dataKey: s.dataKey, color: s.color as string, variant: s.variant })),
);

/**
 * Flat colour per legend label. A patterned bar reports its `fill` — a
 * `url(#…)` paint reference — as its legend colour, which cannot paint a CSS
 * swatch, so hand the legend the underlying colours instead.
 */
const legendColors = computed(() =>
  Object.fromEntries(
    allSeries.value.filter((s) => s.color).map((s) => [s.name, s.color as string]),
  ),
);

/** Resolve the `fill` for one series: a variant pattern, or its flat colour. */
function fillFor(s: { dataKey: string; color?: string; variant: BarVariant }): string | undefined {
  if (!PATTERNED_BAR_VARIANTS.includes(s.variant) || s.color === undefined) return s.color;
  return `url(#${variantId(s.variant, s.dataKey, variantScope)})`;
}

/** `url(#…)` of the hollow hatch a projection bar paints from. */
function bufferFillFor(dataKey: string): string {
  return `url(#${variantId("buffer", dataKey, variantScope)})`;
}

/** `url(#…)` of the outer-glow filter, or `undefined` when the series does not glow. */
function glowFor(dataKey: string): string | undefined {
  return props.glow ? `url(#${variantId("glow", dataKey, variantScope)})` : undefined;
}

/** How far a de-emphasised bar drops back from the one being highlighted. */
const DIMMED_OPACITY = 0.3;

/**
 * Opacity for one bar.
 *
 * Hover wins over `maxHighlight` while the pointer is in the plot, so pointing
 * at a column always promotes that column rather than fighting the peak for
 * attention. With neither active — or with the pointer outside the plot and no
 * `maxHighlight` — every bar stays fully opaque.
 */
function opacityFor(index: number | undefined): number {
  if (props.hoverHighlight && hoveredIndex.value !== null) {
    return index === hoveredIndex.value ? 1 : DIMMED_OPACITY;
  }
  if (maxIndex.value !== null) {
    return index === maxIndex.value ? 1 : DIMMED_OPACITY;
  }
  return 1;
}

/**
 * Track the hovered column. Bound per bar rather than on the container so it
 * does not depend on the `vccs` container forwarding DOM listeners.
 */
function onBarEnter(index: number | undefined) {
  if (props.hoverHighlight) hoveredIndex.value = index ?? null;
}

function onBarLeave() {
  if (props.hoverHighlight) hoveredIndex.value = null;
}

/**
 * Stacking is per-axis: series on different y-axes plot against different scales,
 * so summing them into one stack would be meaningless. Each axis gets its own
 * stack id; single-axis charts keep a single `stack-0` group as before.
 */
const stackIdFor = (yAxisId: AxisId) => (props.stacked ? `stack-${yAxisId}` : undefined);
const xAxisKey = computed(() => {
  const key = props.xAxis ?? props.index;
  return key !== undefined ? String(key) : undefined;
});

/** Forward spacing and stack-offset props onto the `vccs` chart container. */
const chartContainerProps = computed(() => {
  const barGap = props.barGap ?? props.barPadding;
  const barCategoryGap = props.barCategoryGap ?? props.groupPadding;
  return {
    ...(barGap !== undefined ? { barGap } : {}),
    ...(barCategoryGap !== undefined ? { barCategoryGap } : {}),
    // Normalising only means something once the series are summed into a stack.
    ...(props.stacked && props.percent ? { stackOffset: "expand" } : {}),
  };
});

/**
 * Only the outer edge of a stack gets rounded corners; inner segment joins
 * stay square. `radius` order is `[top-left, top-right, bottom-right, bottom-left]`.
 *
 * A stripped bar rounds its top corners only — the flat foot lets the faint
 * body sit on the axis while the cap strip above carries the value.
 */
function barRadius(
  index: number,
  variant: BarVariant,
): number | [number, number, number, number] {
  const r = props.radius ?? 2;
  const horizontal = props.orientation === "horizontal";

  if (variant === "stripped" && !props.stacked) {
    return horizontal ? [0, r, r, 0] : [r, r, 0, 0];
  }
  if (!props.stacked) return r;

  const isLast = index === series.value.length - 1;
  if (horizontal) return isLast ? [0, r, r, 0] : 0;
  return isLast ? [r, r, 0, 0] : 0;
}

defineSlots<{
  tooltip?: (props: { values: T | undefined }) => unknown;
}>();
</script>

<template>
  <CartesianFrame
    :container="chartContainer"
    :x-axis-key="xAxisKey"
    :container-props="chartContainerProps"
    :percent-axis="stacked === true && percent === true"
    :value-stacked="stacked === true"
    :legend-colors="legendColors"
    v-bind="props"
  >
    <!--
      Same namespace/`Customized` constraints as GradientDefs: these are built
      with `h()` so they land in the SVG namespace and `url(#…)` resolves.
    -->
    <BarVariantDefs
      v-if="hasPatterned || glow || bufferBar"
      :series="paintedSeries"
      :scope="variantScope"
      :glow="glow === true"
      :buffer="bufferBar === true"
    />
    <template v-if="$slots.tooltip" #tooltip="scope">
      <slot name="tooltip" v-bind="scope" />
    </template>
    <Bar
      v-for="(s, i) in series"
      :key="s.dataKey"
      :data-key="s.dataKey"
      :name="s.name"
      :y-axis-id="s.yAxisId"
      :stack-id="stackIdFor(s.yAxisId)"
      :fill="fillFor(s)"
      :radius="s.variant === 'cubes' ? 0 : barRadius(i, s.variant)"
      :hide="s.hidden"
      :is-animation-active="isAnimated(duration)"
      :transition="{ duration: (duration ?? 400) / 1000, ease: 'easeOut' }"
    >
      <!--
        Always register `#shape`. vccs reads `slots.shape` once in Bar setup, so a
        `v-if` on the slot means switching solid→cubes never picks up the cube renderer.
      -->
      <template #shape="shapeProps">
        <CubeBarShape
          v-if="variantOf(s.dataKey) === 'cubes'"
          :x="shapeProps.x"
          :y="shapeProps.y"
          :width="shapeProps.width"
          :height="shapeProps.height"
          :background="shapeProps.background"
          :fill="shapeProps.fill ?? s.color"
          :gap="cubeGap"
          :radius="cubeRadius"
          :preferred-size="cubeSize"
          :min-size="typeof cubeMinSize === 'number' ? cubeMinSize : undefined"
          :min-opacity="typeof cubeMinOpacity === 'number' ? cubeMinOpacity : undefined"
          :empty-color="cubeEmptyColor"
          :include-empty="!stacked || i === 0"
        />
        <VariantBarShape
          v-else-if="usesVariantShape(variantOf(s.dataKey))"
          :x="shapeProps.x"
          :y="shapeProps.y"
          :width="shapeProps.width"
          :height="shapeProps.height"
          :radius="barRadius(i, variantOf(s.dataKey))"
          :fill="shapeProps.fill ?? s.color"
          :color="s.color"
          :capped="variantOf(s.dataKey) === 'stripped'"
          :outlined="variantOf(s.dataKey) === 'hatched-outline'"
          :is-buffer="bufferBar === true && shapeProps.index === lastIndex"
          :buffer-fill="bufferFillFor(s.dataKey)"
          :filter="glowFor(s.dataKey)"
          :opacity="opacityFor(shapeProps.index)"
          @mouseenter="onBarEnter(shapeProps.index)"
          @mouseleave="onBarLeave"
        />
        <Rectangle
          v-else
          v-bind="shapeProps"
          :stroke="outlineFor(s.dataKey, s.color)"
          :stroke-width="outlineFor(s.dataKey, s.color) ? 1 : undefined"
          :opacity="opacityFor(shapeProps.index)"
          @mouseenter="onBarEnter(shapeProps.index)"
          @mouseleave="onBarLeave"
        />
      </template>
      <LabelList
        v-if="valueLabel && s.variant !== 'cubes'"
        :data-key="s.dataKey"
        :value-accessor="valueAccessor"
        :position="orientation === 'horizontal' ? 'right' : 'top'"
        :offset="valueLabel.labelSpacing ?? 8"
        :font-size="valueLabel.labelFontSize ?? 12"
        :fill="valueLabel.color ?? 'currentColor'"
      />
    </Bar>
    <Line
      v-for="s in lineSeries"
      :key="s.dataKey"
      :data-key="s.dataKey"
      :name="s.name"
      :y-axis-id="s.yAxisId"
      :type="curve"
      :stroke="s.color"
      :stroke-width="lineWidth ?? 2"
      :stroke-dasharray="s.dashArray"
      :dot="false"
      :hide="s.hidden"
      :is-animation-active="isAnimated(duration)"
      :transition="{ duration: (duration ?? 400) / 1000, ease: 'easeOut' }"
    />
  </CartesianFrame>
</template>
