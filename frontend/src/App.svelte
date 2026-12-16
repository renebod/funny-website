<script>
  import { onMount } from 'svelte'

  let scrollY = 0
  let mouseX = 0
  let mouseY = 0
  let joke = { setup: 'Loading a certified giggle...', punchline: 'Please hold while we tickle the server.' }
  let excuse = "Summoning a believable excuse..."
  let compliment = "Calibrating the compliment cannon..."
  let fortune = "Peeking into the snack-based future..."
  let chaos = "Initializing harmless chaos..."
  let loading = { joke: false, excuse: false, compliment: false, fortune: false }
  let gooseClicks = 0
  let gooseMood = "Suspiciously calm"
  let revealPunchline = false

  const layers = [
    { emoji: '☁️', x: 8, y: 12, size: 4.5, speed: 0.12, rotate: -5 },
    { emoji: '☁️', x: 72, y: 18, size: 5.5, speed: 0.18, rotate: 4 },
    { emoji: '⭐', x: 18, y: 38, size: 2.2, speed: 0.35, rotate: 12 },
    { emoji: '🪐', x: 82, y: 42, size: 3.2, speed: 0.28, rotate: -10 },
    { emoji: '🍞', x: 12, y: 68, size: 2.8, speed: 0.45, rotate: 18 },
    { emoji: '🥔', x: 86, y: 72, size: 3.0, speed: 0.4, rotate: -15 },
    { emoji: '🧦', x: 28, y: 82, size: 2.4, speed: 0.55, rotate: 8 },
    { emoji: '🫧', x: 64, y: 78, size: 2.0, speed: 0.5, rotate: 0 },
  ]

  const moods = [
    "Suspiciously calm",
    "Mildly chaotic",
    "Professionally unhinged",
    "MAXIMUM HONK ENERGY",
    "Transcended into pure silliness",
  ]

  function parallax(speed) {
    return `transform: translate3d(${mouseX * speed * 12}px, ${scrollY * speed * -0.25 + mouseY * speed * 12}px, 0);`
  }

  async function fetchJson(path) {
    const res = await fetch(path)
    if (!res.ok) throw new Error('Network wobble')
    return res.json()
  }

  async function loadJoke() {
    loading.joke = true
    revealPunchline = false
    try {
      joke = await fetchJson('/api/joke')
    } catch {
      joke = { setup: 'Why did the frontend panic?', punchline: 'It lost its backend and its composure.' }
    } finally {
      loading.joke = false
    }
  }

  async function loadExcuse() {
    loading.excuse = true
    try {
      const data = await fetchJson('/api/excuse')
      excuse = data.excuse
    } catch {
      excuse = "The API is shy. Try again after giving it a compliment."
    } finally {
      loading.excuse = false
    }
  }

  async function loadCompliment() {
    loading.compliment = true
    try {
      const data = await fetchJson('/api/compliment')
      compliment = data.compliment
    } catch {
      compliment = "You are so cool even the error message blushed."
    } finally {
      loading.compliment = false
    }
  }

  async function loadFortune() {
    loading.fortune = true
    try {
      const data = await fetchJson('/api/fortune')
      fortune = data.fortune
    } catch {
      fortune = "A retry in your near future will be surprisingly effective."
    } finally {
      loading.fortune = false
    }
  }

  async function loadChaos() {
    try {
      const data = await fetchJson('/api/chaos')
      chaos = data.chaos
    } catch {
      chaos = "🦆 Chaos is offline. The goose is on a coffee break."
    }
  }

  function honk() {
    gooseClicks += 1
    gooseMood = moods[Math.min(moods.length - 1, Math.floor(gooseClicks / 3))]
    loadChaos()
    const el = document.getElementById('goose')
    if (el) {
      el.animate(
        [
          { transform: 'translateY(0) rotate(0deg) scale(1)' },
          { transform: 'translateY(-14px) rotate(-6deg) scale(1.05)' },
          { transform: 'translateY(0) rotate(6deg) scale(1)' },
          { transform: 'translateY(-6px) rotate(-3deg) scale(1.02)' },
          { transform: 'translateY(0) rotate(0deg) scale(1)' },
        ],
        { duration: 450, easing: 'cubic-bezier(.2,.8,.2,1)' }
      )
    }
  }

  function handleMouse(e) {
    const x = (e.clientX / window.innerWidth - 0.5)
    const y = (e.clientY / window.innerHeight - 0.5)
    mouseX = x
    mouseY = y
  }

  onMount(() => {
    loadJoke()
    loadExcuse()
    loadCompliment()
    loadFortune()
    loadChaos()
    window.addEventListener('mousemove', handleMouse)
    return () => window.removeEventListener('mousemove', handleMouse)
  })
</script>

<svelte:window bind:scrollY />

<div class="page">
  <!-- Parallax background layers -->
  <div class="sky" aria-hidden="true">
    <div class="blob blob-a" style={parallax(0.08)}></div>
    <div class="blob blob-b" style={parallax(0.05)}></div>
    <div class="blob blob-c" style={parallax(0.1)}></div>
    <div class="grid-paper" style={`transform: translateY(${scrollY * 0.12}px);`}></div>
    {#each layers as item}
      <div
        class="floaty"
        style={`left:${item.x}%; top:${item.y}%; font-size:${item.size}rem; ${parallax(item.speed)} rotate(${item.rotate}deg);`}
      >
        {item.emoji}
      </div>
    {/each}
  </div>

  <header class="nav">
    <div class="brand">
      <span class="brand-icon">🦆</span>
      <span class="brand-name">Chaos Goose Labs</span>
    </div>
    <nav class="nav-links">
      <a href="#experiments">Experiments</a>
      <a href="#excuses">Excuse-o-matic</a>
      <a href="#fortune">Fortune</a>
    </nav>
  </header>

  <main>
    <section class="hero">
      <div class="hero-copy" style={`transform: translateY(${scrollY * -0.06}px);`}>
        <p class="eyebrow">A VERY SERIOUS SCIENTIFIC INSTITUTION*</p>
        <h1>
          <span class="line">Making the internet</span>
          <span class="line accent">sillier, one honk at a time.</span>
        </h1>
        <p class="lead">
          Welcome to Chaos Goose Labs — a one-page shrine to bad excuses, suspiciously
          accurate fortunes, and a goose who definitely has a business plan.
        </p>
        <div class="hero-actions">
          <a class="btn btn-primary" href="#experiments">Start the nonsense</a>
          <button class="btn btn-secondary" on:click={honk}>Honk the goose</button>
        </div>
        <p class="fine-print">*not a real institution. do not cite us in your thesis.</p>
      </div>

      <div class="hero-stage">
        <div class="sun" style={parallax(0.06)}></div>
        <div class="cloud cloud-1" style={parallax(0.14)}>☁️</div>
        <div class="cloud cloud-2" style={parallax(0.1)}>☁️</div>
        <div class="goose-card" style={parallax(0.04)}>
          <div class="goose-halo"></div>
          <button id="goose" class="goose" on:click={honk} aria-label="Honk the goose">
            <span class="goose-emoji">🦆</span>
          </button>
          <div class="speech">
            <div class="speech-label">Goose status</div>
            <div class="speech-text">{gooseMood}</div>
            <div class="speech-mini">Honks: {gooseClicks} · {chaos}</div>
          </div>
        </div>
        <div class="float-badge badge-a" style={parallax(0.22)}>100% scientifically goofy</div>
        <div class="float-badge badge-b" style={parallax(0.16)}>no bugs, only features*</div>
      </div>
    </section>

    <div class="marquee" aria-hidden="true">
      <div class="marquee-track">
        <span>HONK</span><span>•</span><span>BAD IDEAS WELCOME</span><span>•</span>
        <span>PARALLAX GO BRRR</span><span>•</span><span>POWERED BY SNACKS</span><span>•</span>
        <span>HONK</span><span>•</span><span>BAD IDEAS WELCOME</span><span>•</span>
        <span>PARALLAX GO BRRR</span><span>•</span><span>POWERED BY SNACKS</span><span>•</span>
        <span>HONK</span><span>•</span><span>BAD IDEAS WELCOME</span><span>•</span>
        <span>PARALLAX GO BRRR</span><span>•</span><span>POWERED BY SNACKS</span><span>•</span>
      </div>
    </div>

    <section id="experiments" class="section">
      <div class="section-head">
        <p class="eyebrow">Live experiments (from the FastAPI lab)</p>
        <h2>Pick your flavor of nonsense</h2>
        <p class="section-lead">Each button pokes the Python backend, which responds with something profoundly unhelpful.</p>
      </div>

      <div class="cards">
        <article class="card card-joke">
          <div class="card-top">
            <span class="card-emoji">🎤</span>
            <h3>The Joke-o-tron</h3>
          </div>
          <p class="card-label">Setup</p>
          <p class="card-big">{joke.setup}</p>
          {#if revealPunchline}
            <p class="punchline">{joke.punchline}</p>
          {:else}
            <button class="reveal" on:click={() => (revealPunchline = true)}>Reveal punchline</button>
          {/if}
          <button class="btn btn-card" on:click={loadJoke} disabled={loading.joke}>
            {loading.joke ? 'Cooking...' : 'Hit me with another'}
          </button>
        </article>

        <article class="card card-excuse" id="excuses">
          <div class="card-top">
            <span class="card-emoji">🫠</span>
            <h3>Excuse-o-matic 3000</h3>
          </div>
          <p class="card-label">Your alibi</p>
          <p class="card-big">"{excuse}"</p>
          <p class="card-note">Use responsibly. (Or don't. We're not your boss.)</p>
          <button class="btn btn-card" on:click={loadExcuse} disabled={loading.excuse}>
            {loading.excuse ? 'Concocting...' : 'Generate excuse'}
          </button>
        </article>

        <article class="card card-compliment">
          <div class="card-top">
            <span class="card-emoji">✨</span>
            <h3>Compliment Cannon</h3>
          </div>
          <p class="card-label">Incoming niceness</p>
          <p class="card-big">{compliment}</p>
          <p class="card-note">Warning: may cause unexpected smiling.</p>
          <button class="btn btn-card" on:click={loadCompliment} disabled={loading.compliment}>
            {loading.compliment ? 'Aiming...' : 'Fire compliment'}
          </button>
        </article>
      </div>
    </section>

    <section id="fortune" class="fortune-section">
      <div class="fortune-bg" style={`transform: translateY(${(scrollY - 1200) * 0.08}px);`} aria-hidden="true">
        <span class="fortune-float f1">🔮</span>
        <span class="fortune-float f2">🌙</span>
        <span class="fortune-float f3">✨</span>
        <span class="fortune-float f4">🪐</span>
      </div>
      <div class="fortune-inner">
        <div class="fortune-copy">
          <p class="eyebrow light">The oracle speaks</p>
          <h2>Your extremely reliable fortune</h2>
          <p class="section-lead light">
            Gaze into the crystal potato. It knows things. Mostly snack-related things.
          </p>
        </div>
        <div class="fortune-card">
          <div class="crystal">🔮</div>
          <p class="fortune-text">"{fortune}"</p>
          <button class="btn btn-primary" on:click={loadFortune} disabled={loading.fortune}>
            {loading.fortune ? 'Consulting...' : 'Read my fortune'}
          </button>
        </div>
      </div>
    </section>

    <section class="section about">
      <div class="about-grid">
        <div class="about-card">
          <div class="about-emoji">🧪</div>
          <h3>Questionable science</h3>
          <p>Our R&amp;D department is a goose with a lab coat and a dream.</p>
        </div>
        <div class="about-card">
          <div class="about-emoji">⚡</div>
          <h3>Powered by vibes</h3>
          <p>FastAPI in the back, Svelte in the front, chaos in the middle.</p>
        </div>
        <div class="about-card">
          <div class="about-emoji">🧡</div>
          <h3>Ethically silly</h3>
          <p>No dark patterns. Just a goose, some parallax, and your new favorite excuse.</p>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="footer-inner">
      <div>
        <div class="footer-brand">🦆 Chaos Goose Labs</div>
        <p class="footer-tag">Built with FastAPI + Svelte + an irresponsible amount of emojis.</p>
      </div>
      <div class="footer-right">
        <p>Made in <code>~/code/funnysite</code></p>
        <p class="footer-small">No geese were harmed. One was mildly confused.</p>
      </div>
    </div>
  </footer>
</div>

<style>
  .page {
    position: relative;
    min-height: 100vh;
    isolation: isolate;
  }

  /* Background */
  .sky {
    position: fixed;
    inset: 0;
    z-index: 0;
    pointer-events: none;
    background:
      radial-gradient(ellipse 900px 500px at 10% -5%, #ffe6a6 0%, transparent 70%),
      radial-gradient(ellipse 700px 500px at 90% 10%, #ffd0e6 0%, transparent 70%),
      linear-gradient(180deg, #fff7ea 0%, #fff1d6 40%, #fef6ef 100%);
    overflow: hidden;
  }
  .grid-paper {
    position: absolute;
    inset: -20% 0;
    background-image:
      linear-gradient(rgba(107, 78, 255, 0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(107, 78, 255, 0.04) 1px, transparent 1px);
    background-size: 40px 40px;
  }
  .blob {
    position: absolute;
    border-radius: 50%;
    filter: blur(2px);
    opacity: 0.7;
  }
  .blob-a {
    width: 420px; height: 420px;
    top: 8%; left: -6%;
    background: radial-gradient(circle at 30% 30%, #ffe08a, #ffbe5c);
  }
  .blob-b {
    width: 340px; height: 340px;
    top: 45%; right: -4%;
    background: radial-gradient(circle at 30% 30%, #b8f0e0, #7ee6c8);
  }
  .blob-c {
    width: 260px; height: 260px;
    top: 70%; left: 15%;
    background: radial-gradient(circle at 30% 30%, #ffc2dd, #ff8fc0);
  }
  .floaty {
    position: absolute;
    line-height: 1;
    filter: drop-shadow(0 8px 12px rgba(42,31,26,0.12));
    will-change: transform;
  }

  /* Nav */
  .nav {
    position: relative;
    z-index: 5;
    max-width: 1180px;
    margin: 0 auto;
    padding: 24px 28px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
  }
  .brand {
    display: flex;
    align-items: center;
    gap: 10px;
    font-family: 'Baloo 2', cursive;
    font-weight: 800;
    font-size: 1.5rem;
    color: var(--ink);
  }
  .brand-icon {
    font-size: 1.9rem;
    display: inline-block;
    transform-origin: 60% 70%;
    animation: wobble 3.5s ease-in-out infinite;
  }
  @keyframes wobble {
    0%, 90%, 100% { transform: rotate(0deg); }
    92% { transform: rotate(-14deg); }
    96% { transform: rotate(12deg); }
  }
  .nav-links {
    display: flex;
    gap: 26px;
    font-weight: 700;
    color: var(--ink-soft);
  }
  .nav-links a {
    text-decoration: none;
    position: relative;
    padding: 6px 0;
  }
  .nav-links a::after {
    content: '';
    position: absolute;
    left: 0; bottom: 0;
    width: 100%; height: 3px;
    background: var(--pink);
    border-radius: 3px;
    transform: scaleX(0);
    transform-origin: left;
    transition: transform 0.2s ease;
  }
  .nav-links a:hover::after { transform: scaleX(1); }

  /* Hero */
  .hero {
    position: relative;
    z-index: 2;
    max-width: 1180px;
    margin: 10px auto 0;
    padding: 30px 28px 40px;
    display: grid;
    grid-template-columns: minmax(0, 1.1fr) minmax(0, 0.9fr);
    gap: 20px;
    align-items: center;
    min-height: calc(100vh - 120px);
  }
  .eyebrow {
    display: inline-block;
    font-weight: 800;
    font-size: 0.85rem;
    letter-spacing: 0.16em;
    text-transform: uppercase;
    color: #b24a7a;
    background: rgba(255, 111, 177, 0.14);
    padding: 8px 14px;
    border-radius: 999px;
    margin: 0 0 18px;
  }
  .eyebrow.light {
    color: #ffe6f2;
    background: rgba(255,255,255,0.12);
  }
  h1 {
    font-family: 'Baloo 2', cursive;
    font-size: clamp(2.6rem, 6vw, 4.6rem);
    line-height: 1.02;
    margin: 0 0 22px;
    letter-spacing: -0.02em;
  }
  h1 .line { display: block; }
  h1 .accent {
    color: #e84f96;
    position: relative;
  }
  .lead {
    font-size: 1.25rem;
    color: var(--ink-soft);
    max-width: 640px;
    margin: 0 0 28px;
    line-height: 1.7;
  }
  .hero-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 14px;
    align-items: center;
    margin-bottom: 18px;
  }
  .btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    padding: 14px 26px;
    border-radius: 14px;
    font-weight: 800;
    font-size: 1rem;
    text-decoration: none;
    border: 2px solid transparent;
    transition: transform 0.15s ease, box-shadow 0.15s ease, background-color 0.15s ease;
    box-shadow: 0 4px 0 rgba(42,31,26,0.12);
  }
  .btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 7px 0 rgba(42,31,26,0.12);
  }
  .btn:active {
    transform: translateY(2px);
    box-shadow: 0 2px 0 rgba(42,31,26,0.12);
  }
  .btn:disabled {
    opacity: 0.7;
    cursor: wait;
    transform: none;
  }
  .btn-primary {
    background: var(--pink);
    color: white;
  }
  .btn-secondary {
    background: #fff;
    color: var(--ink);
    border-color: #f0d9cf;
  }
  .fine-print {
    font-size: 0.85rem;
    color: #8a7a72;
    margin: 0;
  }

  /* Hero stage */
  .hero-stage {
    position: relative;
    min-height: 480px;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .sun {
    position: absolute;
    width: 280px; height: 280px;
    border-radius: 50%;
    background: radial-gradient(circle at 35% 35%, #fff3a8, #ffd86b 60%, #ffbf5f);
    top: 30px; right: 40px;
    box-shadow: 0 0 0 18px rgba(255, 216, 107, 0.25), 0 0 0 40px rgba(255, 216, 107, 0.15);
  }
  .cloud {
    position: absolute;
    font-size: 5rem;
    line-height: 1;
    filter: drop-shadow(0 10px 10px rgba(42,31,26,0.08));
    z-index: 2;
  }
  .cloud-1 { top: 40px; left: 20px; font-size: 5.5rem; }
  .cloud-2 { bottom: 60px; right: 10px; font-size: 4rem; }
  .goose-card {
    position: relative;
    width: min(420px, 100%);
    background: rgba(255, 253, 248, 0.72);
    backdrop-filter: blur(6px);
    border: 3px solid #f3e3d8;
    border-radius: 36px;
    padding: 34px 28px 28px;
    box-shadow: var(--shadow);
    text-align: center;
    z-index: 3;
  }
  .goose-halo {
    position: absolute;
    width: 220px; height: 220px;
    border-radius: 50%;
    background: radial-gradient(circle, #fff0a8 0%, rgba(255,216,107,0.0) 70%);
    top: 10px; left: 50%;
    transform: translateX(-50%);
    z-index: 0;
  }
  .goose {
    position: relative;
    z-index: 1;
    width: 200px;
    height: 200px;
    margin: 0 auto 10px;
    border-radius: 50%;
    background: linear-gradient(180deg, #fffdf6 0%, #fff1d6 100%);
    border: 4px solid #ffe3a3;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: transform 0.15s ease;
  }
  .goose:hover { transform: scale(1.04) rotate(-3deg); }
  .goose:active { transform: scale(0.98); }
  .goose-emoji {
    font-size: 8rem;
    line-height: 1;
    filter: drop-shadow(0 10px 10px rgba(42,31,26,0.15));
  }
  .speech { margin-top: 10px; }
  .speech-label {
    font-size: 0.75rem;
    font-weight: 800;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: #8a7a72;
    margin-bottom: 4px;
  }
  .speech-text {
    font-family: 'Baloo 2', cursive;
    font-size: 1.7rem;
    font-weight: 800;
    color: var(--ink);
    line-height: 1.2;
    margin-bottom: 8px;
  }
  .speech-mini {
    font-size: 0.9rem;
    color: #7a6a62;
    background: #fff6e6;
    padding: 10px 12px;
    border-radius: 10px;
    min-height: 42px;
  }
  .float-badge {
    position: absolute;
    background: #fff;
    padding: 12px 18px;
    border-radius: 999px;
    font-weight: 800;
    font-size: 0.9rem;
    box-shadow: 0 8px 20px rgba(42,31,26,0.1);
    border: 2px solid #f3e3d8;
    z-index: 4;
    white-space: nowrap;
  }
  .badge-a {
    top: 40px; left: -10px;
    background: #fff0f7;
    color: #c23f7a;
    transform: rotate(-6deg);
  }
  .badge-b {
    bottom: 50px; left: 0;
    background: #effff9;
    color: #2a8a6a;
    transform: rotate(4deg);
  }

  /* Marquee */
  .marquee {
    position: relative;
    z-index: 2;
    background: #2a1f1a;
    color: #ffe9a8;
    padding: 16px 0;
    overflow: hidden;
    transform: rotate(-1.2deg) scale(1.02);
    margin: 10px 0 0;
    border-top: 3px solid #ffcf5e;
    border-bottom: 3px solid #ffcf5e;
  }
  .marquee-track {
    display: flex;
    gap: 28px;
    align-items: center;
    white-space: nowrap;
    font-family: 'Baloo 2', cursive;
    font-weight: 800;
    font-size: 1.25rem;
    letter-spacing: 0.04em;
    animation: scroll-marquee 28s linear infinite;
    width: max-content;
    padding: 0 20px;
  }
  .marquee-track span:nth-child(even) { color: #ff8fc0; }
  @keyframes scroll-marquee {
    from { transform: translateX(0); }
    to { transform: translateX(-50%); }
  }

  /* Sections */
  .section {
    position: relative;
    z-index: 2;
    max-width: 1180px;
    margin: 0 auto;
    padding: 80px 28px;
  }
  .section-head { max-width: 720px; margin-bottom: 34px; }
  .section-head h2, .fortune-copy h2 {
    font-family: 'Baloo 2', cursive;
    font-size: clamp(2rem, 4.5vw, 3.2rem);
    line-height: 1.1;
    margin: 0 0 14px;
  }
  .section-lead { font-size: 1.1rem; color: var(--ink-soft); margin: 0; line-height: 1.75; }
  .section-lead.light { color: #f3e3ef; }
  .cards { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 24px; align-items: stretch; }
  .card {
    background: var(--card); backdrop-filter: blur(6px); border: 3px solid #efe0d5;
    border-radius: 28px; padding: 28px 26px; box-shadow: var(--shadow);
    display: flex; flex-direction: column; align-items: flex-start; min-height: 340px;
    transition: transform 0.18s ease, box-shadow 0.18s ease;
  }
  .card:hover { transform: translateY(-6px) rotate(-0.3deg); box-shadow: 0 18px 40px rgba(42,31,26,0.14); }
  .card-joke { background: rgba(255, 250, 235, 0.9); border-color: #f6e3a8; }
  .card-excuse { background: rgba(255, 243, 248, 0.9); border-color: #f5cfe0; }
  .card-compliment { background: rgba(241, 255, 250, 0.9); border-color: #cfeee2; }
  .card-top { display: flex; align-items: center; gap: 12px; margin-bottom: 18px; }
  .card-emoji { font-size: 2rem; line-height: 1; }
  .card h3 { font-family: 'Baloo 2', cursive; font-size: 1.6rem; margin: 0; line-height: 1.2; }
  .card-label { font-size: 0.75rem; font-weight: 800; letter-spacing: 0.14em; text-transform: uppercase; color: #8a7a72; margin: 0 0 10px; }
  .card-big { font-size: 1.2rem; line-height: 1.7; color: var(--ink); margin: 0 0 16px; flex-grow: 1; }
  .punchline { font-size: 1.15rem; line-height: 1.7; color: #b03f78; font-weight: 800; margin: -4px 0 16px; padding: 14px 16px; background: rgba(255,111,177,0.1); border-radius: 14px; width: 100%; }
  .reveal { font-weight: 800; color: #b03f78; text-decoration: underline; text-decoration-thickness: 3px; text-underline-offset: 3px; margin: -4px 0 18px; padding: 4px 0; text-align: left; }
  .card-note { font-size: 0.9rem; color: #7a6a62; margin: -6px 0 18px; }
  .btn-card { margin-top: auto; background: #2a1f1a; color: #fff8ef; width: 100%; }
  .btn-card:hover { background: #443530; }

  .fortune-section { position: relative; z-index: 2; margin: 30px 0; padding: 90px 28px; background: linear-gradient(135deg, #5a3fd9 0%, #8a4fc9 45%, #d86aa8 100%); color: white; overflow: hidden; }
  .fortune-bg { position: absolute; inset: 0; pointer-events: none; }
  .fortune-float { position: absolute; font-size: 4rem; opacity: 0.2; }
  .f1 { top: 10%; left: 6%; font-size: 6rem; } .f2 { top: 15%; right: 10%; font-size: 4.5rem; } .f3 { bottom: 15%; left: 18%; font-size: 3.5rem; } .f4 { bottom: 10%; right: 20%; font-size: 5rem; }
  .fortune-inner { position: relative; max-width: 1180px; margin: 0 auto; display: grid; grid-template-columns: minmax(0, 0.9fr) minmax(0, 1.1fr); gap: 40px; align-items: center; }
  .fortune-card { background: rgba(255,255,255,0.14); backdrop-filter: blur(10px); border: 2px solid rgba(255,255,255,0.25); border-radius: 30px; padding: 36px 32px; text-align: center; box-shadow: 0 20px 50px rgba(20,10,40,0.2); }
  .crystal { font-size: 4.5rem; line-height: 1; margin-bottom: 16px; display: inline-block; animation: hover-crystal 3s ease-in-out infinite; }
  @keyframes hover-crystal { 0%,100% { transform: translateY(0);} 50% { transform: translateY(-10px);} }
  .fortune-text { font-family: 'Baloo 2', cursive; font-size: clamp(1.5rem, 3vw, 2.1rem); line-height: 1.5; margin: 0 0 24px; min-height: 3em; }
  .fortune-card .btn-primary { background: #ffd86b; color: #3a2a1a; }

  .about-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 24px; }
  .about-card { padding: 28px 10px; text-align: center; }
  .about-emoji { font-size: 3rem; margin-bottom: 10px; line-height: 1; }
  .about-card h3 { font-family: 'Baloo 2', cursive; font-size: 1.5rem; margin: 0 0 10px; }
  .about-card p { color: var(--ink-soft); margin: 0 auto; font-size: 1.05rem; line-height: 1.7; max-width: 300px; }

  .footer { position: relative; z-index: 2; padding: 10px 28px 50px; }
  .footer-inner { max-width: 1180px; margin: 0 auto; padding: 28px 0 0; border-top: 2px solid #ecdacc; display: flex; justify-content: space-between; gap: 24px; align-items: flex-end; flex-wrap: wrap; }
  .footer-brand { font-family: 'Baloo 2', cursive; font-size: 1.4rem; font-weight: 800; margin-bottom: 6px; }
  .footer-tag { margin: 0; color: var(--ink-soft); }
  .footer-right { text-align: right; color: var(--ink-soft); }
  .footer-right p { margin: 0 0 4px; }
  .footer-right code { background: #fff0e6; padding: 2px 8px; border-radius: 6px; font-size: 0.9em; }
  .footer-small { font-size: 0.9rem; color: #8a7a72; }

  @media (max-width: 980px) {
    .hero { grid-template-columns: 1fr; min-height: auto; padding-top: 10px; gap: 10px; }
    .hero-stage { min-height: 420px; order: -1; }
    .cards { grid-template-columns: 1fr; }
    .fortune-inner { grid-template-columns: 1fr; }
    .about-grid { grid-template-columns: 1fr; gap: 8px; }
    .badge-a { left: 0; top: 10px; }
  }
  @media (max-width: 640px) {
    .nav { padding: 20px 20px; flex-wrap: wrap; }
    .nav-links { gap: 16px; font-size: 0.95rem; }
    .hero { padding: 10px 20px 30px; }
    .section { padding: 60px 20px; }
    .hero-stage { min-height: 380px; }
    .goose-card { padding: 28px 20px 22px; }
    .goose { width: 160px; height: 160px; }
    .goose-emoji { font-size: 6.5rem; }
    .float-badge { font-size: 0.75rem; padding: 10px 14px; }
    .badge-b { display: none; }
    .sun { width: 200px; height: 200px; right: 10px; }
    .footer-right { text-align: left; }
    .fortune-section { padding: 70px 20px; }
  }

</style>
