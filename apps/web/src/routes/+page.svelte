<script lang="ts">
  import mask from '$lib/assets/minuteman-mask.png'
  import scanlines from '$lib/assets/minuteman-scanlines.png'
  import { intervalToDuration } from '$lib/utils/time'
  import { onMount } from 'svelte'

  const masks = [
    { x: '7%', y: '14%', mobile: ['12%', '10%'], size: '16vw', angle: '-24deg' },
    { x: '36%', y: '20%', size: '12vw', angle: '16deg' },
    { x: '64%', y: '10%', mobile: ['82%', '22%'], size: '15vw', angle: '-8deg' },
    { x: '92%', y: '29%', mobile: ['5%', '43%'], size: '17vw', angle: '21deg' },
    { x: '18%', y: '75%', mobile: ['91%', '65%'], size: '18vw', angle: '12deg' },
    { x: '47%', y: '76%', mobile: ['16%', '83%'], size: '12vw', angle: '-18deg' },
    { x: '80%', y: '71%', size: '16vw', angle: '17deg' },
  ]

  // The printed schedule gives both deadlines in Amherst local time.
  const startsAt = Date.parse('2026-12-04T18:00:00-05:00')
  const endsAt = Date.parse('2026-12-06T18:00:00-05:00')
  let now = $state(Date.now())
  const started = $derived(now >= startsAt)
  const ended = $derived(now >= endsAt)
  const countdownLabel = $derived(started ? 'Time until the CTF ends' : 'Time until kickoff')
  const remaining = $derived(intervalToDuration((started ? endsAt : startsAt) - now))
  const countdown = $derived(
    [remaining.days * 24 + remaining.hours, remaining.minutes, remaining.seconds]
      .map(part => String(part).padStart(2, '0'))
      .join(':')
  )

  onMount(() => {
    if (ended) return
    const timer = setInterval(() => {
      now = Date.now()
      if (now >= endsAt) clearInterval(timer)
    }, 1000)
    return () => clearInterval(timer)
  })
</script>

<section class="splash-screen" aria-labelledby="splash-title">
  <div class="mask-pattern" aria-hidden="true">
    {#each masks as placement (placement.x)}
      <img
        src={mask}
        alt=""
        width="1254"
        height="1254"
        class:desktop-mask={!placement.mobile}
        style:--mask-x={placement.x}
        style:--mask-y={placement.y}
        style:--mobile-x={placement.mobile?.[0]}
        style:--mobile-y={placement.mobile?.[1]}
        style:--mask-size={placement.size}
        style:--mask-angle={placement.angle}
      />
    {/each}
  </div>

  <div
    class="scanline-texture"
    aria-hidden="true"
    style:background-image={'url("' + scanlines + '")'}
  ></div>

  <div class="splash-copy">
    <h1 id="splash-title">Minuteman<span>CTF 2026</span></h1>
    <p>
      UMass Amherst's in-person capture-the-flag competition with beginner-friendly
      challenges, talks, panels, and hands-on workshops. Open to all 5-College students.
    </p>
  </div>

  <footer class="countdown">
    {#if ended}
      <p>CTF ended</p>
    {:else}
      <div role="timer" aria-label={countdownLabel}>{countdown}</div>
    {/if}
  </footer>
</section>

<style>
  :global(html:has(.splash-screen)) {
    scrollbar-gutter: auto;
  }

  .splash-screen {
    position: relative;
    isolation: isolate;
    display: grid;
    grid-template-rows: minmax(5rem, 1fr) auto minmax(5rem, 1fr);
    justify-items: center;
    min-block-size: 100dvh;
    inline-size: 100%;
    overflow: clip;
    padding: 1rem;
    padding-block-end: max(1rem, env(safe-area-inset-bottom));
    background: #28241f;
    color: #e4cfaa;
    text-align: center;
  }

  .mask-pattern {
    position: absolute;
    z-index: -1;
    inset: 0;
    overflow: hidden;
    opacity: 0.25;
    pointer-events: none;

    img {
      position: absolute;
      inset-inline-start: var(--mobile-x, var(--mask-x));
      inset-block-start: var(--mobile-y, var(--mask-y));
      inline-size: clamp(6.25rem, var(--mask-size), 16rem);
      block-size: auto;
      transform: translate(-50%, -50%) rotate(var(--mask-angle));
      filter: grayscale(1) sepia(0.55);
    }

    .desktop-mask {
      display: none;
    }

    @media (width >= 48rem) {
      img {
        inset-inline-start: var(--mask-x);
        inset-block-start: var(--mask-y);
      }

      .desktop-mask {
        display: block;
      }
    }
  }

  .scanline-texture {
    position: absolute;
    z-index: -1;
    inset: 0;
    pointer-events: none;
  }

  .splash-copy {
    grid-row: 2;

    p {
      max-inline-size: 64ch;
      margin: 1rem auto 0;
      color: #f1e4cf;
      font-family: var(--font-mono);
      font-size: var(--step--1);
      letter-spacing: 0.015em;
      line-height: 1.6;
      text-wrap: balance;
    }
  }

  h1 {
    font-family: var(--font-display);
    font-size: clamp(1.6rem, 7.5vw, 7.75rem);
    font-weight: 400;
    line-height: 1.05;
    text-transform: uppercase;

    span {
      color: #e64336;
    }
  }

  .countdown {
    grid-row: 3;
    align-self: end;
    padding-block-start: 1rem;

    p {
      font-size: var(--step--1);
    }

    [role='timer'] {
      font-family: var(--font-mono);
      font-size: clamp(1.35rem, 3.5vw, 2.25rem);
      font-variant-numeric: tabular-nums;
    }
  }
</style>
