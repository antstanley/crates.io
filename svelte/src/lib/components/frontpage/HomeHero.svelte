<script lang="ts">
  import { resolve } from '$app/paths';

  import prideLogo from '$lib/assets/crates-io-pride.svg';
  import Icon from '$lib/components/Icon.svelte';
  import SearchForm from '$lib/components/SearchForm.svelte';

  // Quick-link chips, mirroring npmx's framework links. A curated set of
  // well-known crates so the row renders instantly (no data dependency).
  const POPULAR = [
    'serde',
    'tokio',
    'clap',
    'rand',
    'anyhow',
    'regex',
    'reqwest',
    'tracing',
    'syn',
    'itertools',
    'axum',
    'hyper',
    'thiserror',
    'rayon',
    'tower',
  ];

  // Cosmetic only — crates.io search is not instant; this mirrors npmx's toggle.
  let instant = $state(true);
</script>

<section class="hero">
  <div class="hero-inner">
    <img class="logo" src={prideLogo} alt="crates.io" />

    <h1 class="tagline">The Rust community&rsquo;s crate registry</h1>

    <div class="search">
      <SearchForm size="big" autofocus />
    </div>

    <p class="instant">
      <Icon class="i-mdi:flash instant-icon" />
      Instant search <strong>{instant ? 'on' : 'off'}</strong> &mdash;
      <button type="button" class="link-button" onclick={() => (instant = !instant)}>
        {instant ? 'turn off' : 'turn on'}
      </button>
    </p>

    <p class="meta">
      open source &middot;
      <!-- eslint-disable-next-line svelte/no-navigation-without-resolve -->
      <a href="https://github.com/rust-lang/crates.io">
        rust-lang/crates.io
        <Icon class="i-mdi:open-in-new ext" />
      </a>
    </p>
  </div>

  <nav class="quick-links" aria-label="Popular crates">
    <ul>
      {#each POPULAR as name (name)}
        <li>
          <a href={resolve('/crates/[crate_id]', { crate_id: name })} class="chip">
            <span class="dot" aria-hidden="true"></span>{name}
          </a>
        </li>
      {/each}
    </ul>
  </nav>
</section>

<style>
  .hero {
    display: flex;
    flex-direction: column;
    /* Fill the viewport below the sticky header, like npmx's full-height hero. */
    min-height: calc(100dvh - 5rem);
  }

  .hero-inner {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    gap: var(--space-s);
    /* Bias the centred group upward, matching npmx's high hero. */
    padding-top: var(--space-2xl);
    padding-bottom: var(--space-xl);
  }

  .logo {
    width: clamp(260px, 38vw, 480px);
    height: auto;
    margin-bottom: calc(-1 * var(--space-xs));
  }

  .tagline {
    margin: 0;
    /* Body voice, not a mono heading — matches npmx's sans tagline. */
    font-family: var(--font-body);
    font-weight: 400;
    font-size: 1.125rem;
    line-height: 1.4;
    color: var(--fg-muted);
    max-width: 34ch;
  }

  .search {
    width: 100%;
    max-width: 560px;
    margin-top: var(--space-2xs);
  }

  .instant,
  .meta {
    margin: 0;
    display: inline-flex;
    align-items: center;
    gap: var(--space-3xs);
    font-family: var(--font-monospace);
    font-size: 0.8125rem;
    color: var(--fg-muted);
  }

  .instant {
    margin-top: var(--space-2xs);
  }

  .instant strong {
    color: var(--fg);
    font-weight: 500;
  }

  .instant :global(.instant-icon) {
    color: var(--accent);
  }

  .meta {
    color: var(--fg-subtle);
  }

  .meta a {
    display: inline-flex;
    align-items: center;
    gap: var(--space-4xs);
    color: var(--fg-muted);
  }

  .meta a:hover {
    color: var(--fg);
  }

  .meta :global(.ext) {
    --icon-size: 0.85em;
  }

  .link-button {
    padding: 0;
    border: none;
    background: none;
    font: inherit;
    color: var(--accent);
    text-decoration: underline;
    cursor: pointer;
  }

  .link-button:hover {
    color: var(--accent-hover);
  }

  .quick-links {
    /* Large bottom padding pins the chips low and lifts the hero group up
       (npmx uses pt-4 / pb-36). */
    padding: var(--space-m) 0 9rem;
    text-align: center;
  }

  .quick-links ul {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: center;
    gap: var(--space-2xs) var(--space-m);
    list-style: none;
    /* `margin-inline: auto` centres the capped-width block within the hero. */
    margin: 0 auto;
    padding: 0;
    max-width: 720px;
  }

  .chip {
    display: inline-flex;
    align-items: center;
    gap: var(--space-2xs);
    font-family: var(--font-monospace);
    font-size: 0.875rem;
    color: var(--fg-muted);
    text-decoration: underline;
    text-decoration-color: var(--border-hover);
    text-underline-offset: 3px;
    transition:
      color var(--transition-fast),
      text-decoration-color var(--transition-fast);

    &:hover {
      color: var(--fg);
      text-decoration-color: var(--fg-muted);
    }
  }

  .dot {
    width: 4px;
    height: 4px;
    border-radius: var(--radius-full);
    background: var(--accent);
    flex-shrink: 0;
  }
</style>
