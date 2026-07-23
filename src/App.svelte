<script>
  import { onMount } from 'svelte'

  let ready = $state(false)
  let buildTime = $state('')

  onMount(() => {
    requestAnimationFrame(() => {
      ready = true
    })
    buildTime = new Date().toLocaleString(undefined, {
      dateStyle: 'medium',
      timeStyle: 'short',
    })
  })
</script>

<div class="page" class:ready>
  <div class="atmosphere" aria-hidden="true">
    <div class="wash wash-a"></div>
    <div class="wash wash-b"></div>
    <div class="grain"></div>
    <svg class="horizon" viewBox="0 0 1440 320" preserveAspectRatio="none">
      <path
        d="M0,224 C240,176 480,288 720,240 C960,192 1200,96 1440,144 L1440,320 L0,320 Z"
        fill="currentColor"
      />
    </svg>
  </div>

  <header class="hero">
    <p class="brand">Beacon</p>
    <h1>Your static deploy made it.</h1>
    <p class="lede">
      A lightweight Svelte page for verifying Bunny Magic Containers pipelines —
      if you can read this, the build and CDN path are live.
    </p>
    <div class="actions">
      <a class="cta" href="#status">Confirm status</a>
      <a class="ghost" href="https://bunny.net" target="_blank" rel="noreferrer">
        Bunny docs
      </a>
    </div>
  </header>

  <section id="status" class="status" aria-label="Deploy status">
    <h2>Pipeline check</h2>
    <p class="status-copy">
      This page ships as plain static assets from Vite. Use it to confirm
      build output, edge caching, and container routing without app-server noise.
    </p>
    <dl class="facts">
      <div>
        <dt>Stack</dt>
        <dd>Svelte + Vite</dd>
      </div>
      <div>
        <dt>Output</dt>
        <dd>dist/</dd>
      </div>
      <div>
        <dt>Loaded</dt>
        <dd>{buildTime || '—'}</dd>
      </div>
    </dl>
  </section>

  <footer class="footer">
    <span>Beacon · deploy probe</span>
  </footer>
</div>

<style>
  .page {
    position: relative;
    isolation: isolate;
    min-height: 100vh;
    overflow: hidden;
  }

  .atmosphere {
    position: absolute;
    inset: 0;
    z-index: -1;
    background:
      radial-gradient(ellipse 80% 55% at 70% 10%, rgba(158, 212, 200, 0.55), transparent 55%),
      radial-gradient(ellipse 60% 50% at 15% 30%, rgba(240, 160, 90, 0.22), transparent 50%),
      linear-gradient(165deg, #e8f5f2 0%, #c5e4df 42%, #8fbfb8 100%);
  }

  .wash {
    position: absolute;
    border-radius: 50%;
    filter: blur(60px);
    opacity: 0.55;
    will-change: transform;
  }

  .wash-a {
    width: min(55vw, 520px);
    height: min(55vw, 520px);
    top: -8%;
    right: -5%;
    background: #9ed4c8;
    animation: drift-a 18s ease-in-out infinite alternate;
  }

  .wash-b {
    width: min(45vw, 420px);
    height: min(45vw, 420px);
    bottom: 18%;
    left: -8%;
    background: #f0a05a;
    opacity: 0.28;
    animation: drift-b 22s ease-in-out infinite alternate;
  }

  .grain {
    position: absolute;
    inset: 0;
    opacity: 0.08;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
    pointer-events: none;
  }

  .horizon {
    position: absolute;
    left: 0;
    right: 0;
    bottom: 0;
    width: 100%;
    height: clamp(140px, 28vh, 280px);
    color: rgba(11, 61, 68, 0.14);
  }

  .hero {
    display: flex;
    flex-direction: column;
    justify-content: center;
    min-height: 100vh;
    max-width: 42rem;
    padding: clamp(2rem, 6vw, 4.5rem);
    padding-bottom: clamp(5rem, 14vh, 8rem);
  }

  .brand,
  .hero h1,
  .lede,
  .actions {
    opacity: 0;
    transform: translateY(18px);
    transition:
      opacity 0.7s ease,
      transform 0.7s ease;
  }

  .page.ready .brand,
  .page.ready .hero h1,
  .page.ready .lede,
  .page.ready .actions {
    opacity: 1;
    transform: translateY(0);
  }

  .page.ready .hero h1 {
    transition-delay: 0.08s;
  }

  .page.ready .lede {
    transition-delay: 0.16s;
  }

  .page.ready .actions {
    transition-delay: 0.24s;
  }

  .brand {
    font-family: var(--font-display);
    font-weight: 800;
    font-size: clamp(3.25rem, 10vw, 5.75rem);
    line-height: 0.92;
    letter-spacing: -0.04em;
    color: var(--deep);
    margin-bottom: 1.25rem;
  }

  .hero h1 {
    font-family: var(--font-display);
    font-weight: 700;
    font-size: clamp(1.55rem, 3.6vw, 2.15rem);
    line-height: 1.2;
    letter-spacing: -0.02em;
    color: var(--ink);
    max-width: 16ch;
    margin-bottom: 1rem;
  }

  .lede {
    font-size: clamp(1rem, 2.2vw, 1.125rem);
    line-height: 1.65;
    color: var(--ink-soft);
    max-width: 36ch;
    margin-bottom: 2rem;
  }

  .actions {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.85rem 1.25rem;
  }

  .cta {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 0.85rem 1.35rem;
    border-radius: 4px;
    background: var(--deep);
    color: var(--foam);
    font-weight: 600;
    font-size: 0.95rem;
    transition: background 0.2s ease, transform 0.2s ease;
  }

  .cta:hover {
    background: var(--sea);
    transform: translateY(-1px);
  }

  .cta:focus-visible {
    outline: 2px solid var(--signal);
    outline-offset: 3px;
  }

  .ghost {
    font-weight: 500;
    font-size: 0.95rem;
    color: var(--deep);
    border-bottom: 1px solid transparent;
    transition: border-color 0.2s ease, color 0.2s ease;
  }

  .ghost:hover {
    border-bottom-color: var(--signal);
    color: var(--ink);
  }

  .status {
    position: relative;
    max-width: 42rem;
    margin: 0 auto;
    padding: clamp(3rem, 8vw, 5.5rem) clamp(2rem, 6vw, 4.5rem);
    background: rgba(244, 251, 249, 0.72);
    backdrop-filter: blur(8px);
    border-top: 1px solid rgba(11, 61, 68, 0.1);
  }

  .status h2 {
    font-family: var(--font-display);
    font-weight: 700;
    font-size: clamp(1.5rem, 3vw, 1.85rem);
    letter-spacing: -0.02em;
    margin-bottom: 0.75rem;
  }

  .status-copy {
    color: var(--ink-soft);
    line-height: 1.65;
    max-width: 40ch;
    margin-bottom: 2rem;
  }

  .facts {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 1.25rem;
  }

  .facts dt {
    font-size: 0.75rem;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: var(--sea);
    margin-bottom: 0.35rem;
  }

  .facts dd {
    font-weight: 600;
    font-size: 0.95rem;
    color: var(--ink);
  }

  .footer {
    padding: 1.5rem clamp(2rem, 6vw, 4.5rem) 2.25rem;
    font-size: 0.85rem;
    color: var(--ink-soft);
  }

  @keyframes drift-a {
    from {
      transform: translate(0, 0) scale(1);
    }
    to {
      transform: translate(-4%, 6%) scale(1.08);
    }
  }

  @keyframes drift-b {
    from {
      transform: translate(0, 0) scale(1);
    }
    to {
      transform: translate(6%, -5%) scale(1.12);
    }
  }

  @media (max-width: 640px) {
    .facts {
      grid-template-columns: 1fr;
      gap: 1rem;
    }
  }
</style>
