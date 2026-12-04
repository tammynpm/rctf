<script module lang="ts">
  import { monotoneCubicPath, type Point } from '$lib/chart/path'

  export interface SparklinePoint {
    time: number
    score: number
  }

  const WIDTH = 96
  const HEIGHT = 40
  const PAD_X = 2
  const PAD_Y = 4
  const pathCache = new WeakMap<SparklinePoint[], string>()

  function getPath(data: SparklinePoint[]): string {
    const cached = pathCache.get(data)
    if (cached !== undefined) return cached
    if (data.length < 2) return ''

    let minT = data[0]!.time
    let maxT = minT
    let minS = data[0]!.score
    let maxS = minS
    for (const point of data) {
      if (point.time < minT) minT = point.time
      if (point.time > maxT) maxT = point.time
      if (point.score < minS) minS = point.score
      if (point.score > maxS) maxS = point.score
    }

    const tRange = maxT - minT || 1
    const sRange = maxS - minS
    const innerW = WIDTH - PAD_X * 2
    const innerH = HEIGHT - PAD_Y * 2
    const points: Point[] = data.map(point => ({
      x: PAD_X + ((point.time - minT) / tRange) * innerW,
      y:
        sRange === 0
          ? HEIGHT / 2
          : PAD_Y + (1 - (point.score - minS) / sRange) * innerH,
    }))
    const path = monotoneCubicPath(points)
    pathCache.set(data, path)
    return path
  }
</script>

<script lang="ts">
  interface Props {
    data: SparklinePoint[]
    color: string
  }

  let { data, color }: Props = $props()

  const pathD = $derived(getPath(data))
</script>

{#if pathD}
  <score-sparkline>
    <svg
      viewBox="0 0 {WIDTH} {HEIGHT}"
      preserveAspectRatio="none"
      aria-hidden="true"
    >
      <path
        d={pathD}
        fill="none"
        stroke={color}
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
        vector-effect="non-scaling-stroke"
      />
    </svg>
  </score-sparkline>
{:else}
  <score-sparkline data-empty>
    <sparkline-placeholder></sparkline-placeholder>
  </score-sparkline>
{/if}

<style>
  score-sparkline {
    display: block;
    inline-size: 6rem;
    block-size: 2.5rem;

    svg {
      inline-size: 100%;
      block-size: 100%;

      path {
        transition: stroke-width 150ms ease;
      }
    }

    &:hover path {
      stroke-width: 4;
    }

    &[data-empty] {
      display: flex;
      align-items: center;
      justify-content: center;
    }
  }

  sparkline-placeholder {
    display: block;
    inline-size: 100%;
    block-size: 0.125rem;
    background: color-mix(in oklab, var(--foreground-l5) 20%, transparent);
    border-radius: var(--radius-full);
  }
</style>
