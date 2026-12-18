<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Roll the Credits — README</title>
  <style>
    :root {
      --bg: #07090d;
      --surface: #11151d;
      --surface-alt: #171c27;
      --border: rgba(255, 255, 255, 0.1);
      --text: #f4f6fa;
      --muted: #93a0b5;
      --brand: #e50914;
      --accent: #00b0ff;
      --radius: 14px;
    }

    @media (prefers-color-scheme: light) {
      :root {
        --bg: #f4f1ec;
        --surface: #ffffff;
        --surface-alt: #f9f7f3;
        --border: rgba(15, 23, 42, 0.12);
        --text: #141821;
        --muted: #5a6578;
        --brand: #d90429;
        --accent: #0077b6;
      }
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.65;
      padding: clamp(20px, 4vw, 48px) clamp(14px, 3vw, 28px);
    }

    .readme-wrap {
      max-width: 920px;
      margin: 0 auto;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: clamp(22px, 4vw, 44px);
      box-shadow: 0 16px 42px rgba(0, 0, 0, 0.28);
    }

    .hero {
      border-bottom: 1px solid var(--border);
      padding-bottom: 22px;
      margin-bottom: 28px;
    }

    .kicker {
      display: inline-block;
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--brand);
      margin-bottom: 8px;
    }

    h1 {
      font-size: clamp(28px, 4vw, 38px);
      font-weight: 800;
      letter-spacing: -0.02em;
      margin-bottom: 8px;
    }

    .tagline {
      color: var(--muted);
      font-size: 16px;
    }

    h2 {
      font-size: 20px;
      font-weight: 700;
      margin: 28px 0 12px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    h2::before {
      content: "";
      width: 4px;
      height: 18px;
      border-radius: 999px;
      background: linear-gradient(180deg, var(--brand), var(--accent));
    }

    p {
      color: var(--text);
      margin-bottom: 12px;
    }

    .feature-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 14px;
      margin-top: 12px;
    }

    .feature-card {
      background: var(--surface-alt);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 16px;
    }

    .feature-card h3 {
      font-size: 15px;
      margin-bottom: 6px;
      color: var(--accent);
    }

    .feature-card p {
      font-size: 13.5px;
      color: var(--muted);
      margin: 0;
    }

    ul, ol {
      padding-left: 22px;
      margin-bottom: 14px;
    }

    li {
      margin-bottom: 7px;
    }

    code {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 0.9em;
      background: rgba(128, 128, 128, 0.14);
      padding: 2px 6px;
      border-radius: 5px;
    }
  </style>
</head>
<body>
  <main class="readme-wrap">
    <header class="hero">
      <div class="kicker">Documentation</div>
      <h1>Roll the Credits</h1>
      <p class="tagline">Your one-stop shop when you don't know what to watch.</p>
    </header>

    <section>
      <p>
        Roll the Credits is a single-file web application (<code>rollthecredits.html</code>) for tracking movies and TV shows
        across streaming platforms, managing household and private watchlists, syncing with Supabase, and picking what to watch next.
      </p>
    </section>

    <section>
      <h2>Key Features</h2>
      <div class="feature-grid">
        <article class="feature-card">
          <h3>Randomizer &amp; Poster Backdrops</h3>
          <p>Spin across <em>Anything</em>, <em>Movies Only</em>, <em>TV Shows Only</em>, or <em>Collections</em>, filter by Source, Watchlist, and Genre Limit, and reveal blurred card and full-page poster backdrops.</p>
        </article>
        <article class="feature-card">
          <h3>Backlog (Shared &amp; Private)</h3>
          <p>Search, sort, filter by media type, collection, genre, or platform, refresh TMDB availability, and use Multi-Select mode for bulk actions.</p>
        </article>
        <article class="feature-card">
          <h3>Private Library (Rewatch Queue)</h3>
          <p>Scoped strictly to your active profile, combining your Backlog with Watched titles bookmarked for rewatching (<code>rewatchLibraryKeys</code>).</p>
        </article>
        <article class="feature-card">
          <h3>Collections &amp; Custom Ordering</h3>
          <p>Assign franchises via dropdown or inline creation, and reorder collection modals with drag-and-drop, arrow controls, or Reset Order.</p>
        </article>
        <article class="feature-card">
          <h3>Watched Vault &amp; Ratings</h3>
          <p>Track half-star ratings out of 10 per household member, toggle visibility, and track TV season and episode progress.</p>
        </article>
        <article class="feature-card">
          <h3>Import, Backup &amp; Cloud Sync</h3>
          <p>Import from <code>.txt</code>, <code>.csv</code>, <code>.json</code>, <code>.xlsx</code>, or <code>.xls</code>, export/restore JSON backups, and sync via Supabase or Local Storage Mode.</p>
        </article>
      </div>
    </section>

    <section>
      <h2>Responsive &amp; Mobile Polish</h2>
      <ul>
        <li>Adaptive card grids and modal sizing across desktop and mobile viewports.</li>
        <li>Compact bottom-docked multi-select action bar on mobile.</li>
        <li><code>16px</code> mobile form/search font sizes to prevent auto-zoom, centered mobile tabs/headlines, and full-width single action buttons in <code>.section-actions-group</code>.</li>
      </ul>
    </section>

    <section>
      <h2>Getting Started</h2>
      <ol>
        <li>Open <code>rollthecredits.html</code> in a modern browser (or serve over HTTPS for full cloud auth and sync).</li>
        <li>Sign in to Cloud Sync or choose <strong>Continue in Local Storage Mode</strong>.</li>
        <li>Create or select a profile, add titles manually or via mass import, and roll the credits.</li>
      </ol>
    </section>
  </main>
</body>
</html>
