<script lang="ts">
  import { resolve } from '$app/paths';

  import Icon from '$lib/components/Icon.svelte';
  import Wordmark from '$lib/components/Wordmark.svelte';
</script>

<footer class="footer">
  <div class="content width-limit">
    <div class="brand">
      <a href={resolve('/')} class="brand-mark">
        <span class="prefix" aria-hidden="true">./</span>
        <Wordmark size="1.25rem" />
      </a>

      <p class="brand-tagline">The Rust community&rsquo;s crate registry</p>

      <ul class="socials" role="list">
        <li>
          <a href="https://github.com/rust-lang/crates.io/" aria-label="GitHub">
            <Icon class="i-simple-icons:github" />
          </a>
        </li>
        <li>
          <a href="https://rust-lang.zulipchat.com/#streams/318791/t-crates-io" aria-label="Zulip">
            <Icon class="i-simple-icons:zulip" />
          </a>
        </li>
        <li>
          <a href="https://twitter.com/cratesiostatus" aria-label="X">
            <Icon class="i-simple-icons:x" />
          </a>
        </li>
      </ul>
    </div>

    <div class="col">
      <h2>Rust</h2>
      <ul role="list">
        <li><a href="https://www.rust-lang.org/">rust-lang.org</a></li>
        <li><a href="https://foundation.rust-lang.org/">Rust Foundation</a></li>
        <li><a href="https://www.rust-lang.org/governance/teams/dev-tools#team-crates-io">The crates.io team</a></li>
      </ul>
    </div>

    <div class="col">
      <h2>Get Help</h2>
      <ul role="list">
        <li><a href="https://doc.rust-lang.org/cargo/">The Cargo Book</a></li>
        <li><a href={resolve('/support')} data-test-support-link>Support</a></li>
        <li><a href="https://status.crates.io/">System Status</a></li>
        <li><a href="https://github.com/rust-lang/crates.io/issues/new/choose">Report a bug</a></li>
      </ul>
    </div>

    <div class="col">
      <h2>Policies</h2>
      <ul role="list">
        <li><a href={resolve('/policies')}>Usage Policy</a></li>
        <li><a href={resolve('/policies/security')}>Security</a></li>
        <li><a href="https://foundation.rust-lang.org/policies/privacy-policy/">Privacy Policy</a></li>
        <li><a href="https://www.rust-lang.org/policies/code-of-conduct">Code of Conduct</a></li>
        <li><a href={resolve('/data-access')}>Data Access</a></li>
        <li><a href={resolve('/docs/rate-limits')}>Rate Limits</a></li>
      </ul>
    </div>
  </div>
</footer>

<style>
  :root,
  :global([data-theme='classic']) {
    --footer-bg-color: var(--bg);
    --footer-header-color: var(--fg-subtle);
    --footer-link-color: var(--fg-muted);
    --footer-link-hover-color: var(--fg);
  }

  .footer {
    display: grid;
    justify-items: center;
    background: var(--footer-bg-color);
    border-top: 1px solid var(--border);
  }

  .content {
    display: grid;
    gap: var(--space-l) var(--space-m);
    padding: var(--space-xl) var(--space-m);

    @media only screen and (min-width: 551px) {
      grid-template-columns: repeat(2, 1fr);
    }

    @media only screen and (min-width: 751px) {
      grid-template-columns: 1.6fr 1fr 1fr 1fr;
    }

    & h2 {
      margin: 0 0 var(--space-s);
      font-size: 12px;
      font-weight: 500;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--footer-header-color);
    }

    & ul {
      list-style: none;
      margin: 0;
      padding: 0;
    }

    .col ul > * + * {
      margin-top: var(--space-xs);
    }

    & a {
      color: var(--footer-link-color);
      font-size: 0.9rem;
      line-height: 1.2em;
      white-space: nowrap;
      transition: color var(--transition-medium);

      &:hover {
        color: var(--footer-link-hover-color);
        /* apply color fade only on mouse-out */
        transition: var(--transition-instant);
      }
    }
  }

  /* Brand block (left) */
  .brand-mark {
    display: inline-flex;
    align-items: baseline;
    gap: var(--space-3xs);
  }

  .brand-mark .prefix {
    font-family: var(--font-monospace);
    font-size: 1.25rem;
    font-weight: 500;
    color: var(--fg-subtle);
  }

  .brand-tagline {
    margin: var(--space-s) 0 var(--space-m);
    max-width: 22ch;
    color: var(--fg-muted);
    font-size: 0.9rem;
    line-height: 1.5;
  }

  .socials {
    display: flex;
    gap: var(--space-xs);
    --icon-size: 1.3em;

    & a {
      display: inline-flex;
      padding: var(--space-3xs);
      color: var(--fg-muted);

      &:hover {
        color: var(--fg);
      }
    }
  }
</style>
