<script lang="ts">
  import Icon from '$lib/components/Icon.svelte';

  const CARDS = [
    {
      icon: 'i-simple-icons:github',
      title: 'Contribute',
      body: 'Help us build the crate registry the community wants.',
      cta: 'View on GitHub',
      href: 'https://github.com/rust-lang/crates.io',
    },
    {
      icon: 'i-simple-icons:zulip',
      title: 'Join the community',
      body: 'Chat, ask questions, and share ideas.',
      cta: 'Join Zulip',
      href: 'https://rust-lang.zulipchat.com/#streams/318791/t-crates-io',
    },
    {
      icon: 'i-simple-icons:x',
      title: 'Stay updated',
      body: 'Find out the latest on crates.io.',
      cta: 'Follow @cratesiostatus',
      href: 'https://twitter.com/cratesiostatus',
    },
  ];
</script>

<section class="get-involved">
  <div class="gi-inner">
    <h2 class="eyebrow">GET INVOLVED</h2>

    <div class="cards">
      {#each CARDS as c (c.title)}
        <!-- eslint-disable-next-line svelte/no-navigation-without-resolve -->
        <a class="card" href={c.href}>
          <span class="card-head">
            <Icon class={c.icon} />
            <span class="card-title">{c.title}</span>
          </span>
          <span class="card-body">{c.body}</span>
          <span class="card-cta">{c.cta} <span class="arrow" aria-hidden="true">→</span></span>
        </a>
      {/each}
    </div>
  </div>
</section>

<style>
  /* Full-bleed so the top divider spans the page (like npmx), while the content
     stays in the centered column. */
  .get-involved {
    border-top: 1px solid var(--border);
    margin-inline: calc(50% - 50vw);
    padding-block: var(--space-2xl);
    background: color-mix(in oklch, var(--bg-subtle) 35%, transparent);
  }

  .gi-inner {
    max-width: 960px;
    margin: 0 auto;
    padding-inline: var(--space-m);
  }

  .eyebrow {
    margin: 0 0 var(--space-m);
    font-family: var(--font-monospace);
    font-size: var(--space-s);
    font-weight: 500;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: var(--fg);
  }

  .cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: var(--space-m);

    @media only screen and (max-width: 760px) {
      grid-template-columns: 1fr;
    }
  }

  .card {
    display: flex;
    flex-direction: column;
    gap: var(--space-2xs);
    padding: var(--space-m);
    background: var(--bg-subtle);
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    text-decoration: none;
    transition:
      background-color var(--transition-fast),
      border-color var(--transition-fast);

    &:hover {
      background: var(--bg-muted);
      border-color: var(--border-hover);
      text-decoration: none;
    }
  }

  .card-head {
    display: inline-flex;
    align-items: center;
    gap: var(--space-2xs);
    color: var(--fg);
    --icon-size: 1.2em;
  }

  .card-title {
    font-family: var(--font-monospace);
    font-weight: 500;
    color: var(--fg);
  }

  .card-body {
    color: var(--fg-muted);
    font-size: 0.9rem;
    line-height: 1.5;
  }

  .card-cta {
    margin-top: var(--space-2xs);
    font-family: var(--font-monospace);
    font-size: 0.8125rem;
    color: var(--fg-muted);
    transition: color var(--transition-fast);
  }

  .card:hover .card-cta {
    color: var(--accent);
  }

  .arrow {
    transition: transform var(--transition-fast);
  }

  .card:hover .arrow {
    transform: translateX(2px);
    display: inline-block;
  }
</style>
