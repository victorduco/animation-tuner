<script setup>
import { computed, reactive } from 'vue'

const EPS = 1e-6
const FIRST_START_X = 0.2
const FIRST_TRANSITION_X_FALLBACK = 0.75
const THIRD_TRANSITION_X_FALLBACK = 0.25
const THIRD_END_X = 0.85
const START_SLOPE_FIRST = 1
const END_SLOPE_THIRD = 1
const BEZIER_SAMPLE_POINTS = [
  0.1, 0.15, 0.2, 0.25, 0.3, 0.35, 0.4, 0.45, 0.5,
  0.55, 0.6, 0.65, 0.7, 0.75, 0.8, 0.85, 0.9, 0.95,
]

const TOOLTIP_RATE =
  'r = ln(end/start) / duration — natural log of the value ratio divided by duration.'
const TOOLTIP_SLOPE =
  "E'(0) = y₁/x₁, E'(1) = (1 - y₂)/(1 - x₂) — easing slope at the segment start and end."
const TOOLTIP_RECALC =
  "y₂ = 1 - E'(1) · (1 - x₂) and y₁ = E'(0) · x₁ — recompute control points from slope targets."
const TOOLTIP_ALIGNMENT =
  'k tells how much faster one animation runs than another: k₁₂ = r₂ / r₁, k₂₃ = r₂ / r₃.'

const form = reactive({
  duration1: 5,
  duration2: 5,
  duration3: 5,
  valueStart1: 5000,
  valueEnd1: 500,
  valueEnd2: 400,
  valueEnd3: 40,
  x1_2: 0.25,
  y1_2: 0.25,
  x2_2: 0.75,
  y2_2: 0.75,
})

const valueStart2 = computed(() => form.valueEnd1)
const valueStart3 = computed(() => form.valueEnd2)

const r1 = computed(() =>
  logRate(form.valueStart1, form.valueEnd1, form.duration1)
)
const r2 = computed(() =>
  logRate(valueStart2.value, form.valueEnd2, form.duration2)
)
const r3 = computed(() =>
  logRate(valueStart3.value, form.valueEnd3, form.duration3)
)

const slopeStart2 = computed(() => slopeAtStart(form.x1_2, form.y1_2))
const slopeEnd2 = computed(() => slopeAtEnd(form.x2_2, form.y2_2))

const normalizedSecondControls = computed(() => {
  const x1 = clamp01(form.x1_2)
  const y1 = clamp01(form.y1_2)
  const x2 = clamp01(form.x2_2)
  const y2 = clamp01(form.y2_2)
  if ([x1, y1, x2, y2].some((value) => value === null)) return null
  return { x1, y1, x2, y2 }
})

const transitionXForFirst = computed(() => {
  const controls = normalizedSecondControls.value
  if (!controls) return FIRST_TRANSITION_X_FALLBACK
  return controls.x2
})

const transitionXForThird = computed(() => {
  const controls = normalizedSecondControls.value
  if (!controls) return THIRD_TRANSITION_X_FALLBACK
  return controls.x1
})

const endSlope1 = computed(() => {
  if (!isFiniteNumber(r1.value) || !isFiniteNumber(r2.value)) return null
  if (Math.abs(r1.value) < EPS) return null
  return r2.value / r1.value
})

const startSlope3 = computed(() => {
  if (!isFiniteNumber(r2.value) || !isFiniteNumber(r3.value)) return null
  if (Math.abs(r3.value) < EPS) return null
  return r2.value / r3.value
})

const k12 = computed(() => {
  if (!isFiniteNumber(r1.value) || !isFiniteNumber(r2.value)) return null
  if (Math.abs(r1.value) < EPS) return null
  return r2.value / r1.value
})

const k23 = computed(() => {
  if (!isFiniteNumber(r2.value) || !isFiniteNumber(r3.value)) return null
  if (Math.abs(r3.value) < EPS) return null
  return r2.value / r3.value
})

const k12Label = computed(() => formatCoefficient(k12.value))
const k23Label = computed(() => formatCoefficient(k23.value))

const speedLabels = computed(() => {
  const rates = [r1.value, r2.value, r3.value]

  return rates.map((rate, index) => {
    const label = `r${toSubscript(index + 1)}`
    if (!isFiniteNumber(rate)) return `${label} = —`
    return `${label} = ${formatNumber(rate)}`
  })
})

const controlTableRows = computed(() => {
  const ratioFirst = k12.value
  const ratioThird = k23.value
  return BEZIER_SAMPLE_POINTS.map((x) => {
    const xLabel = formatPlain(x, 2)
    let y1Value = null
    let y2Value = null
    if (isFiniteNumber(ratioThird)) {
      const raw = ratioThird * x
      y1Value = clamp01(raw)
    }
    if (isFiniteNumber(ratioFirst)) {
      const raw = 1 - ratioFirst * (1 - x)
      y2Value = clamp01(raw)
    }
    return {
      x: xLabel,
      y1: isFiniteNumber(y1Value) ? formatNumber(y1Value, 2) : '—',
      y2: isFiniteNumber(y2Value) ? formatNumber(y2Value, 2) : '—',
    }
  })
})

const infoBlocks = computed(() => {
  const rateSummary = [r1.value, r2.value, r3.value]
    .map((value, index) => {
      const label = `r${toSubscript(index + 1)}`
      return `${label} = ${formatNumber(value)}`
    })
    .join(', ')

  const ratioSummary = [
    { label: 'k₁₂', value: k12.value },
    { label: 'k₂₃', value: k23.value },
  ]
    .map(({ label, value }) => `${label} = ${formatNumber(value)}`)
    .join(', ')

  return [
    {
      title: 'Log-speed rᵢ',
      text: `rᵢ = ln(end/start) / duration. Current values: ${rateSummary}.`,
    },
    {
      title: 'Relative ratios k',
      text: `k captures how faster one segment runs than its neighbor. Current ratios: ${ratioSummary}.`,
    },
    {
      title: 'Join slopes',
      text: "We match slopes at the joins with E'(0) = y₁/x₁ and E'(1) = (1 - y₂)/(1 - x₂) so velocity stays continuous.",
    },
    {
      title: 'Control points',
      text: "Given a slope target m, the control points follow y₂ = 1 - m · (1 - x₂) and y₁ = m · x₁. The table shows these values for reference.",
    },
  ]
})

const bezierCssSnippets = computed(() => {
  const entries = [
    { label: 'Segment 1 → 2 easing', bezier: firstBezier.value },
    { label: 'Segment 2 → 3 easing', bezier: thirdBezier.value },
  ]
  return entries
    .map(({ label, bezier }) => {
      if (!bezier) return null
      const { x1, y1, x2, y2 } = bezier
      if ([x1, y1, x2, y2].some((coord) => coord === null || !isFiniteNumber(coord))) {
        return null
      }
      const value = `cubic-bezier(${formatNumber(x1, 2)}, ${formatNumber(y1, 2)}, ${formatNumber(
        x2,
        2
      )}, ${formatNumber(y2, 2)})`
      return { label, css: value }
    })
    .filter(Boolean)
})

const firstBezier = computed(() => {
  const startSlope = START_SLOPE_FIRST
  const endSlope = endSlope1.value
  const transitionX = transitionXForFirst.value
  const y1 = clamp01(startSlope * FIRST_START_X)
  const y2 = isFiniteNumber(endSlope) && isFiniteNumber(transitionX)
    ? clamp01(1 - endSlope * (1 - transitionX))
    : null
  return {
    x1: FIRST_START_X,
    y1,
    x2: transitionX,
    y2,
    startSlope,
    endSlope,
  }
})

const secondBezier = computed(() => {
  const controls = normalizedSecondControls.value
  return {
    x1: controls ? controls.x1 : clamp01(form.x1_2),
    y1: controls ? controls.y1 : clamp01(form.y1_2),
    x2: controls ? controls.x2 : clamp01(form.x2_2),
    y2: controls ? controls.y2 : clamp01(form.y2_2),
    startSlope: slopeStart2.value,
    endSlope: slopeEnd2.value,
  }
})

const thirdBezier = computed(() => {
  const startSlope = startSlope3.value
  const endSlope = END_SLOPE_THIRD
  const transitionX = transitionXForThird.value
  const y1 = isFiniteNumber(startSlope) && isFiniteNumber(transitionX)
    ? clamp01(startSlope * transitionX)
    : null
  const y2 = clamp01(1 - endSlope * (1 - THIRD_END_X))
  return {
    x1: transitionX,
    y1,
    x2: THIRD_END_X,
    y2,
    startSlope,
    endSlope,
  }
})

const firstPath = computed(() => makePath(firstBezier.value))
const secondPath = computed(() => makePath(secondBezier.value))
const thirdPath = computed(() => makePath(thirdBezier.value))

const componentGradientId = `grad-${Math.random().toString(36).slice(2)}`
const gradientIds = {
  first: `${componentGradientId}-first`,
  second: `${componentGradientId}-second`,
  third: `${componentGradientId}-third`,
}

const gradientStops = computed(() => ({
  first: slopeGradient(firstBezier.value),
  second: slopeGradient(secondBezier.value),
  third: slopeGradient(thirdBezier.value),
}))

function logRate(start, end, duration) {
  if (!isFiniteNumber(start) || !isFiniteNumber(end)) return null
  if (!isFiniteNumber(duration) || duration <= 0) return null
  if (start <= 0 || end <= 0) return null
  return Math.log(end / start) / duration
}

function slopeAtStart(x, y) {
  if (!isFiniteNumber(x) || !isFiniteNumber(y)) return null
  if (Math.abs(x) < EPS) return 1
  return y / x
}

function slopeAtEnd(x, y) {
  if (!isFiniteNumber(x) || !isFiniteNumber(y)) return null
  if (Math.abs(1 - x) < EPS) return 1
  return (1 - y) / (1 - x)
}

function makePath(points) {
  if (!points) return ''
  const { x1, y1, x2, y2 } = points
  if (!isFiniteNumber(x1) || !isFiniteNumber(y1)) return ''
  if (!isFiniteNumber(x2) || !isFiniteNumber(y2)) return ''
  return `M 0 1 C ${x1} ${1 - y1} ${x2} ${1 - y2} 1 0`
}

function speedToColor(speed, baseline) {
  if (!isFiniteNumber(speed) || !isFiniteNumber(baseline)) return '#111827'
  let reference = baseline
  if (Math.abs(reference) < EPS) reference = reference >= 0 ? EPS : -EPS
  const ratio = speed / reference
  if (!isFiniteNumber(ratio) || Math.abs(ratio - 1) <= 0.02) return '#111827'
  if (ratio > 1) {
    const intensity = Math.min(1, (ratio - 1) * 0.6 + 0.2)
    return mixColors('#111827', '#d94c4c', intensity)
  }
  const intensity = Math.min(1, (1 - ratio) * 0.6 + 0.2)
  return mixColors('#111827', '#2eaf6b', intensity)
}

function slopeGradient(bezier) {
  if (!bezier) {
    return [
      { offset: '0%', color: '#111827' },
      { offset: '50%', color: '#111827' },
      { offset: '100%', color: '#111827' },
    ]
  }
  const start = slopeToColor(bezier.startSlope)
  const midSlope = isFiniteNumber(bezier.startSlope) && isFiniteNumber(bezier.endSlope)
    ? (bezier.startSlope + bezier.endSlope) / 2
    : bezier.startSlope
  const mid = slopeToColor(midSlope)
  const end = slopeToColor(bezier.endSlope)
  return [
    { offset: '0%', color: start },
    { offset: '50%', color: mid },
    { offset: '100%', color: end },
  ]
}

function slopeToColor(slope) {
  return speedToColor(slope, 1)
}

function mixColors(base, target, amount) {
  const clamp = (n) => Math.min(255, Math.max(0, n))
  const b = hexToRgb(base)
  const t = hexToRgb(target)
  if (!b || !t) return target
  const r = clamp(Math.round(b.r + (t.r - b.r) * amount))
  const g = clamp(Math.round(b.g + (t.g - b.g) * amount))
  const bl = clamp(Math.round(b.b + (t.b - b.b) * amount))
  return `rgb(${r}, ${g}, ${bl})`
}

function hexToRgb(hex) {
  if (!/^#?[0-9a-fA-F]{6}$/.test(hex)) return null
  const normalized = hex.startsWith('#') ? hex.slice(1) : hex
  const r = parseInt(normalized.slice(0, 2), 16)
  const g = parseInt(normalized.slice(2, 4), 16)
  const b = parseInt(normalized.slice(4, 6), 16)
  return { r, g, b }
}

function isFiniteNumber(value) {
  return typeof value === 'number' && Number.isFinite(value)
}

function clamp01(value) {
  if (!isFiniteNumber(value)) return null
  if (value < 0) return 0
  if (value > 1) return 1
  return value
}

function formatCoefficient(value) {
  const formatted = formatNumber(value)
  return `k = ${formatted}`
}

function formatPlain(value, digits = 4) {
  if (!isFiniteNumber(value)) return '—'
  const fixed = value.toFixed(digits)
  if (!fixed.includes('.')) return fixed
  const trimmed = fixed.replace(/\.?0+$/, '')
  return trimmed.length ? trimmed : '0'
}

function formatNumber(value, digits = 4) {
  if (!isFiniteNumber(value)) return '—'
  return value.toFixed(digits)
}

function toSubscript(number) {
  const subscripts = ['₀', '₁', '₂', '₃', '₄', '₅', '₆', '₇', '₈', '₉']
  return String(number)
    .split('')
    .map((digit) => subscripts[Number(digit)] ?? digit)
    .join('')
}

function cubicBezierComponent(p1, p2, t) {
  const inv = 1 - t
  return (
    3 * p1 * inv * inv * t +
    3 * p2 * inv * t * t +
    t * t * t
  )
}

function bezierLabel(points) {
  if (!points) return '—'
  const { x1, y1, x2, y2 } = points
  if ([x1, y1, x2, y2].some((v) => v === null || !isFiniteNumber(v))) return '—'
  return `cubic-bezier(${formatNumber(x1, 2)}, ${formatNumber(
    y1,
    2
  )}, ${formatNumber(x2, 2)}, ${formatNumber(y2, 2)})`
}
</script>

<template>
  <main class="tuner">
    <header class="tuner__header">
      <h1>Three-Stage Animation Bridge</h1>
      <p>
        Adjust values and easing curves next to the charts to align speeds
        and smooth each hand-off between segments.
      </p>
    </header>

    <section class="layout">
      <div class="layout__board">
        <div class="bridge-grid">
          <label
            class="bridge-input bridge-input--value bridge-input--start"
            data-label="Value"
          >
            <input
              v-model.number="form.valueStart1"
              type="number"
              step="0.1"
            />
          </label>

          <label
            class="bridge-input bridge-input--duration bridge-input--duration-first"
            data-label="Duration"
          >
            <input
              v-model.number="form.duration1"
              type="number"
              step="0.05"
              min="0.05"
            />
          </label>

          <label
            class="bridge-input bridge-input--value bridge-input--joint bridge-input--joint-12"
            data-label="Value"
          >
            <input
              v-model.number="form.valueEnd1"
              type="number"
              step="0.1"
            />
          </label>

          <label
            class="bridge-input bridge-input--duration bridge-input--duration-second"
            data-label="Duration"
          >
            <input
              v-model.number="form.duration2"
              type="number"
              step="0.05"
              min="0.05"
            />
          </label>

          <label
            class="bridge-input bridge-input--value bridge-input--joint bridge-input--joint-23"
            data-label="Value"
          >
            <input
              v-model.number="form.valueEnd2"
              type="number"
              step="0.1"
            />
          </label>

          <label
            class="bridge-input bridge-input--duration bridge-input--duration-third"
            data-label="Duration"
          >
            <input
              v-model.number="form.duration3"
              type="number"
              step="0.05"
              min="0.05"
            />
          </label>

          <label
            class="bridge-input bridge-input--value bridge-input--end"
            data-label="Value"
          >
            <input
              v-model.number="form.valueEnd3"
              type="number"
              step="0.1"
            />
          </label>
        </div>

        <div class="chart-grid">
          <div class="chart-slot chart-slot--first">
            <svg class="chart-slot__svg" viewBox="0 0 1 1" preserveAspectRatio="none">
              <defs>
                <linearGradient :id="gradientIds.first" x1="0%" y1="100%" x2="100%" y2="0%">
                  <stop v-for="stop in gradientStops.first" :key="stop.offset" :offset="stop.offset" :stop-color="stop.color" />
                </linearGradient>
              </defs>
              <rect class="chart-slot__bg" x="0" y="0" width="1" height="1" />
              <path :d="firstPath" class="chart-slot__curve" :stroke="`url(#${gradientIds.first})`" />
            </svg>
          </div>

          <div class="chart-slot chart-slot--second">
            <svg class="chart-slot__svg" viewBox="0 0 1 1" preserveAspectRatio="none">
              <defs>
                <linearGradient :id="gradientIds.second" x1="0%" y1="100%" x2="100%" y2="0%">
                  <stop v-for="stop in gradientStops.second" :key="stop.offset" :offset="stop.offset" :stop-color="stop.color" />
                </linearGradient>
              </defs>
              <rect class="chart-slot__bg" x="0" y="0" width="1" height="1" />
              <path :d="secondPath" class="chart-slot__curve" :stroke="`url(#${gradientIds.second})`" />
            </svg>
          </div>

          <div class="chart-slot chart-slot--third">
            <svg class="chart-slot__svg" viewBox="0 0 1 1" preserveAspectRatio="none">
              <defs>
                <linearGradient :id="gradientIds.third" x1="0%" y1="100%" x2="100%" y2="0%">
                  <stop v-for="stop in gradientStops.third" :key="stop.offset" :offset="stop.offset" :stop-color="stop.color" />
                </linearGradient>
              </defs>
              <rect class="chart-slot__bg" x="0" y="0" width="1" height="1" />
              <path :d="thirdPath" class="chart-slot__curve" :stroke="`url(#${gradientIds.third})`" />
            </svg>
          </div>
        </div>

        <div class="result-grid result-grid--metrics">
          <div class="result-cell result-cell--spacer"></div>
          <div class="result-cell result-cell--value">{{ speedLabels[0] }}</div>
          <div class="result-cell result-cell--value">{{ k12Label }}</div>
          <div class="result-cell result-cell--value">{{ speedLabels[1] }}</div>
          <div class="result-cell result-cell--value">{{ k23Label }}</div>
          <div class="result-cell result-cell--value">{{ speedLabels[2] }}</div>
          <div class="result-cell result-cell--spacer"></div>
        </div>
      </div>
      
    </section>

    <section class="layout">
      <div class="layout__board layout__board--bezier">
        <div class="bezier-table">
          <div class="bezier-table__scroll">
            <h2 class="bezier-table__heading">
              Bezier control points aligned to shared slope targets
            </h2>
            <table>
              <thead>
                <tr>
                  <th scope="col">x</th>
                  <th scope="col">y₁ (start of segment 3)</th>
                  <th scope="col">y₂ (end of segment 1)</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="row in controlTableRows" :key="row.x">
                  <td>{{ row.x }}</td>
                  <td>{{ row.y1 }}</td>
                  <td>{{ row.y2 }}</td>
                </tr>
              </tbody>
            </table>
            <div
              v-if="bezierCssSnippets.length"
              class="bezier-table__css"
            >
              <p class="bezier-table__note">
                Plug the easing back into CSS as shown below:
              </p>
              <div
                class="bezier-table__snippet"
                v-for="snippet in bezierCssSnippets"
                :key="snippet.label"
              >
                <h3 class="bezier-table__snippet-title">{{ snippet.label }}</h3>
                <pre class="bezier-table__code"><code>transition-timing-function: {{ snippet.css }};</code></pre>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="layout">
      <div class="layout__board layout__board--info">
        <div class="info-grid">
          <article class="info-card" v-for="block in infoBlocks" :key="block.title">
            <h2 class="info-card__title">{{ block.title }}</h2>
            <p class="info-card__text">{{ block.text }}</p>
          </article>
        </div>
      </div>
    </section>
  </main>
</template>

<style scoped>
.tuner {
  display: grid;
  gap: 2rem;
}

.tuner__header h1 {
  margin: 0 0 0.5rem;
  font-size: 2rem;
}

.tuner__header p {
  margin: 0;
  max-width: 60ch;
}

.layout {
  display: grid;
  row-gap: 2rem;
}

.layout__board {
  --field-size: 60px;
  background: #ffffff;
  border-radius: 1.4rem;
  padding: 1.4rem 1.6rem;
  box-shadow: 0 12px 32px -28px rgba(15, 23, 42, 0.4);
  display: grid;
  row-gap: 1rem;
}



.layout__board--bezier {
  row-gap: 0;
}

.layout__board--info {
  row-gap: 0.75rem;
}

.chart-grid {
  margin: 0 calc(var(--field-size) / 2);
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1rem;
}

.chart-slot {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}


.chart-slot__svg {
  width: 100%;
  height: 170px;
  border-radius: 1rem;
}

.chart-slot__bg {
  fill: rgba(0, 0, 0, 0.05);
}

.chart-slot__curve {
  fill: none;
  stroke-width: 0.014;
  stroke-linecap: round;
}


.bridge-grid {
  display: grid;
  grid-template-columns: repeat(7, var(--field-size));
  justify-content: space-between;
  align-items: end;
  gap: 0.75rem;
}

.result-grid {
  display: grid;
  grid-template-columns: repeat(7, minmax(0, 1fr));
  align-items: center;
  column-gap: 0.75rem;
  margin-top: 0.6rem;
}

.result-cell {
  min-height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.78rem;
  font-weight: 600;
  color: #111827;
  text-align: center;
}

.result-grid--metrics .result-cell--value {
  white-space: nowrap;
  font-weight: 600;
}

.result-cell--spacer {
  visibility: hidden;
}

.bezier-table__scroll {
  overflow-x: auto;
}

.bezier-table__heading {
  margin: 0 0 0.75rem;
  font-size: 1rem;
  font-weight: 700;
  color: #111827;
}

.bezier-table table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.75rem;
}

.bezier-table caption {
  caption-side: top;
  padding: 0 0 0.75rem;
  font-weight: 600;
  color: #1f2937;
  text-align: left;
}

.bezier-table thead th {
  font-weight: 600;
  color: #111827;
  background: rgba(15, 23, 42, 0.04);
}

.bezier-table thead tr:first-child th {
  border-bottom: 1px solid rgba(17, 24, 39, 0.12);
}

.bezier-table th,
.bezier-table td {
  padding: 0.45rem 0.5rem;
  border-bottom: 1px solid rgba(17, 24, 39, 0.12);
  text-align: center;
  white-space: nowrap;
}

.bezier-table tbody th {
  text-align: left;
  font-weight: 600;
  background: transparent;
}

.bezier-table__css {
  margin-top: 1rem;
  display: grid;
  gap: 0.75rem;
}

.bezier-table__note {
  margin: 0;
  font-size: 0.78rem;
  color: #4b5563;
}

.bezier-table__snippet {
  border: 1px solid rgba(17, 24, 39, 0.12);
  border-radius: 0.65rem;
  padding: 0.75rem 0.85rem;
  background: rgba(249, 250, 251, 0.7);
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.bezier-table__snippet-title {
  margin: 0;
  font-size: 0.83rem;
  font-weight: 600;
  color: #1f2937;
}

.bezier-table__code {
  margin: 0;
  font-size: 0.74rem;
  background: #0f172a;
  color: #f9fafb;
  padding: 0.6rem 0.75rem;
  border-radius: 0.5rem;
  overflow-x: auto;
}

.bezier-table__code code {
  font-family: 'SFMono-Regular', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, 'Liberation Mono', 'Courier New', monospace;
}

.info-grid {
  display: grid;
  gap: 1rem;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
}

.info-card {
  padding: 1rem;
  border: 1px solid rgba(17, 24, 39, 0.1);
  border-radius: 0.75rem;
  background: rgba(249, 250, 251, 0.65);
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}

.info-card__title {
  margin: 0;
  font-size: 0.95rem;
  font-weight: 700;
  color: #111827;
}

.info-card__text {
  margin: 0;
  font-size: 0.78rem;
  line-height: 1.5;
  color: #374151;
}


.bridge-input {
  position: relative;
  display: flex;
  justify-content: center;
}

.bridge-input::before {
  content: attr(data-label);
  position: absolute;
  top: 1px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 0.62rem;
  text-transform: uppercase;
  letter-spacing: 0.03em;
  color: #4b5563;
  pointer-events: none;
}

.bridge-input input {
  border: 1px solid rgba(17, 24, 39, 0.18);
  border-radius: 0.45rem;
  font-size: 0.78rem;
  background: #ffffff;
  width: var(--field-size);
  height: 30px;
  text-align: center;
  padding: 10px 0 1px;
  line-height: 1;
}

.bridge-input input:focus {
  outline: 2px solid rgba(74, 115, 255, 0.35);
  outline-offset: 1px;
}

.bridge-input input::-webkit-outer-spin-button,
.bridge-input input::-webkit-inner-spin-button {
  margin: 0;
}

.bridge-input input[type=number] {
  -moz-appearance: textfield;
}

.layout__bezier {
  display: flex;
  justify-content: center;
}

@media (max-width: 1080px) {
  .layout__board {
    padding: 1.2rem 1.2rem 1rem;
  }
}

@media (max-width: 1024px) {
  .chart-grid {
    margin: 0 calc(var(--field-size) / 2);
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  }
}

@media (max-width: 960px) {
  .bridge-grid,
  .result-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 0.5rem;
  }

  .bridge-input,
  .result-cell {
    align-items: flex-start;
    text-align: left;
    grid-column: 1 / -1;
  }
}

@media (max-width: 640px) {
  .chart-slot__svg {
    height: 140px;
  }
}
</style>
