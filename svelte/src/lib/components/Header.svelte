<script lang="ts">
  import type { ColorScheme } from '$lib/color-scheme.svelte';

  import { resolve } from '$app/paths';
  import { format } from 'date-fns/format';

  import { getColorScheme } from '$lib/color-scheme.svelte';
  import { getSession } from '$lib/utils/session.svelte';
  import * as Dropdown from './dropdown';
  import Icon from './Icon.svelte';
  import LoadingSpinner from './LoadingSpinner.svelte';
  import SearchForm from './SearchForm.svelte';
  import UserAvatar from './UserAvatar.svelte';
  import Wordmark from './Wordmark.svelte';

  const SUDO_SESSION_DURATION_MS = 6 * 60 * 60 * 1000;

  let colorScheme = getColorScheme();

  const THEMES: { mode: ColorScheme; iconClass: string }[] = [
    { mode: 'light', iconClass: 'i-heroicons:sun' },
    { mode: 'dark', iconClass: 'i-heroicons:moon' },
    { mode: 'system', iconClass: 'i-mdi:circle-half-full' },
  ];

  interface Props {
    hero?: boolean;
  }

  let { hero = false }: Props = $props();

  let session = getSession();

  let currentUser = $derived(session.currentUser);
  let isLoggingIn = $derived(session.state === 'logging-in');
  let isLoggingOut = $derived(session.state === 'logging-out');
  let isSudoEnabled = $derived(session.isSudoEnabled);
  let sudoEnabledUntil = $derived(session.sudoEnabledUntil);

  function enableSudo() {
    session.setSudo(SUDO_SESSION_DURATION_MS);
  }

  function disableSudo() {
    session.setSudo(0);
  }

  // The "jump to…" launcher focuses the page's search input (the hero search on
  // the home page, the header search elsewhere). ⌘K / Ctrl+K does the same.
  function focusSearch() {
    let el = document.querySelector('[data-test-search-input]');
    if (el instanceof HTMLElement) el.focus();
  }

  function handleJumpKey(event: KeyboardEvent) {
    if ((event.metaKey || event.ctrlKey) && (event.key === 'k' || event.key === 'K')) {
      event.preventDefault();
      focusSearch();
    }
  }
</script>

<svelte:window onkeydown={handleJumpKey} />

{#snippet themeOptions()}
  <div class="theme-row" role="group" aria-label="Theme">
    {#each THEMES as t (t.mode)}
      <button
        type="button"
        class="theme-option button-reset"
        class:selected={colorScheme.scheme === t.mode}
        aria-pressed={colorScheme.scheme === t.mode}
        data-test-color-scheme={t.mode}
        onclick={() => colorScheme.setScheme(t.mode)}
      >
        <Icon class={t.iconClass} />
        <span>{t.mode}</span>
      </button>
    {/each}
  </div>
{/snippet}

<header class="header" class:hero>
  <div class="header-inner">
    {#if hero}
      <!-- Home: a command launcher sits where the logo/search would be, mirroring npmx. -->
      <button type="button" class="jump-to" onclick={focusSearch} data-test-jump-to>
        jump to ... <kbd>⌘K</kbd>
      </button>
    {:else}
      <a href={resolve('/')} class="index-link">
        <Wordmark />
      </a>

      <div class="search-form">
        <SearchForm />
      </div>
    {/if}

    <nav class="nav">
      <!-- Visual parity with npmx; `compare` has no crates.io equivalent yet. -->
      <button type="button" class="nav-action" data-test-compare>
        compare <kbd>c</kbd>
      </button>

      <Dropdown.Root data-test-settings-menu>
        <Dropdown.Trigger class="nav-action" hideArrow data-test-settings-toggle>
          settings <kbd>,</kbd>
        </Dropdown.Trigger>

        <Dropdown.Content class="settings-card">
          <div class="settings-panel">
            <div class="settings-label">theme</div>
            {@render themeOptions()}
            <a href={resolve('/settings')} class="settings-account" data-test-settings-link>Account settings</a>
          </div>
        </Dropdown.Content>
      </Dropdown.Root>

      {#if currentUser}
        <Dropdown.Root data-test-user-menu>
          <Dropdown.Trigger class="nav-action user-trigger" data-test-toggle>
            {#if isSudoEnabled}
              <span class="sr-only">Admin mode active</span>
              <div class="wizard-hat" aria-hidden="true" data-test-wizard-hat>🧙</div>
            {/if}

            <UserAvatar
              user={{ ...currentUser, kind: 'user' }}
              size="small"
              style="margin-right: var(--space-2xs);"
              aria-hidden="true"
              data-test-avatar
            />

            {currentUser.name}
          </Dropdown.Trigger>

          <Dropdown.Menu class="current-user-links">
            <Dropdown.Item>
              <a href={resolve('/users/[user_id]', { user_id: currentUser.login })}>Profile</a>
            </Dropdown.Item>
            <Dropdown.Item><a href={resolve('/dashboard')}>Dashboard</a></Dropdown.Item>
            <Dropdown.Item><a href={resolve('/settings')} data-test-settings>Account Settings</a></Dropdown.Item>
            <Dropdown.Item><a href={resolve('/me/pending-invites')}>Owner Invites</a></Dropdown.Item>
            {#if currentUser?.is_admin}
              <Dropdown.Item class="sudo">
                {#if isSudoEnabled}
                  <button
                    type="button"
                    class="sudo-menu-item button-reset"
                    data-test-disable-admin-actions
                    onclick={disableSudo}
                  >
                    Disable admin actions
                    <div class="expires-in">expires at {sudoEnabledUntil ? format(sudoEnabledUntil, 'HH:mm') : ''}</div>
                  </button>
                {:else}
                  <button
                    type="button"
                    class="sudo-menu-item button-reset"
                    data-test-enable-admin-actions
                    onclick={enableSudo}
                  >
                    Enable admin actions
                  </button>
                {/if}
              </Dropdown.Item>
            {/if}
            <Dropdown.Item style="border-top: 1px solid var(--gray-border)">
              <button
                type="button"
                class="logout-menu-item button-reset"
                disabled={isLoggingOut}
                data-test-logout-button
                onclick={() => session.logout()}
              >
                {#if isLoggingOut}
                  <LoadingSpinner class="spinner" />
                {/if}
                Sign Out
              </button>
            </Dropdown.Item>
          </Dropdown.Menu>
        </Dropdown.Root>
      {:else}
        <Dropdown.Root data-test-connect-menu>
          <Dropdown.Trigger class="nav-action" data-test-connect-toggle>connect</Dropdown.Trigger>

          <Dropdown.Content class="connect-card">
            <ul class="connect-list" role="menu" aria-label="Connect">
              <li role="none">
                <button
                  type="button"
                  role="menuitem"
                  class="connect-item button-reset"
                  disabled={isLoggingIn}
                  data-test-login-button
                  onclick={() => session.login()}
                >
                  <span class="connect-icon">
                    {#if isLoggingIn}
                      <LoadingSpinner class="spinner" />
                    {:else}
                      <Icon class="i-simple-icons:github" />
                    {/if}
                  </span>
                  <span class="connect-text">
                    <span class="connect-title">Connect with Github</span>
                    <span class="connect-sub">Manage crates &amp; owners</span>
                  </span>
                </button>
              </li>

              <!-- Placeholder: intentionally not wired up. -->
              <li role="none">
                <button type="button" role="menuitem" class="connect-item button-reset" data-test-atmosphere>
                  <span class="connect-icon connect-icon--at" aria-hidden="true">@</span>
                  <span class="connect-text">
                    <span class="connect-title">Connect to Atmosphere</span>
                    <span class="connect-sub">Social features &amp; identity</span>
                  </span>
                </button>
              </li>
            </ul>
          </Dropdown.Content>
        </Dropdown.Root>
      {/if}
    </nav>

    <div class="menu">
      <Dropdown.Root>
        <Dropdown.Trigger class="button-reset">Menu</Dropdown.Trigger>
        <Dropdown.Menu class="current-user-links">
          {#if currentUser}
            <Dropdown.Item>
              <a href={resolve('/users/[user_id]', { user_id: currentUser.login })}>Profile</a>
            </Dropdown.Item>
            <Dropdown.Item><a href={resolve('/dashboard')}>Dashboard</a></Dropdown.Item>
            <Dropdown.Item><a href={resolve('/settings')} data-test-me-link>Account Settings</a></Dropdown.Item>
            <Dropdown.Item><a href={resolve('/me/pending-invites')}>Owner Invites</a></Dropdown.Item>
            <Dropdown.Item style="border-top: 1px solid var(--gray-border)">
              <button
                type="button"
                class="logout-menu-item button-reset"
                disabled={isLoggingOut}
                onclick={() => session.logout()}
              >
                {#if isLoggingOut}
                  <LoadingSpinner class="spinner" />
                {/if}
                Sign Out
              </button>
            </Dropdown.Item>
          {:else}
            <Dropdown.Item>
              <button
                type="button"
                class="login-menu-item button-reset"
                disabled={isLoggingIn}
                onclick={() => session.login()}
              >
                {#if isLoggingIn}
                  <LoadingSpinner class="spinner" />
                {/if}
                Log in with GitHub
              </button>
            </Dropdown.Item>
          {/if}

          <Dropdown.Item class="theme-menu-item" style="border-top: 1px solid var(--gray-border)">
            <div class="theme-block">
              <div class="settings-label">theme</div>
              {@render themeOptions()}
            </div>
          </Dropdown.Item>
        </Dropdown.Menu>
      </Dropdown.Root>
    </div>
  </div>
</header>

<style>
  .header {
    display: flex;
    justify-content: center;
    width: 100%;
    /* Sticky, translucent npmx chrome — depth from a 1px border, not a shadow. */
    position: sticky;
    top: 0;
    z-index: 50;
    background: color-mix(in oklch, var(--bg) 80%, transparent);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--border);
  }

  .header-inner {
    display: grid;
    grid-template:
      'logo search nav' auto /
      1fr minmax(0, 600px) 1fr;
    align-items: center;
    column-gap: var(--space-m);
    width: 100%;
    /* Align nav contents with the page's content column (the header's flex
       parent centres it), instead of spanning the full viewport width. */
    max-width: 960px;
    padding: var(--space-xs) var(--space-m);
    color: var(--fg);

    & a {
      color: var(--fg);
      text-decoration: none;

      &:hover {
        color: var(--fg);
      }
    }

    @media only screen and (max-width: 900px) {
      grid-template:
        'logo search menu' auto /
        1fr minmax(0, 600px) 1fr;
    }

    @media only screen and (max-width: 820px) {
      grid-template:
        'logo menu' auto
        'search search' auto /
        auto 1fr;
    }

    /* Home: command launcher (left) + nav actions (right), like npmx. */
    .hero & {
      grid-template: 'jump nav' auto / auto 1fr;

      @media only screen and (max-width: 900px) {
        grid-template: 'menu' auto / 1fr;
      }
    }
  }

  .index-link {
    grid-area: logo;
    display: flex;
    align-items: center;
  }

  .search-form {
    grid-area: search;
    width: 100%;
    max-width: 600px;
    /* cap the width and center within the full-width header */
    margin: 0 auto;

    @media only screen and (max-width: 820px) {
      margin: var(--space-s) auto;
    }
  }

  /* "jump to…" launcher — the one bordered button, npmx-style. */
  .jump-to {
    grid-area: jump;
    justify-self: start;
    display: inline-flex;
    align-items: center;
    gap: var(--space-2xs);
    font-family: var(--font-monospace);
    font-size: 0.8125rem;
    color: var(--fg-muted);
    background: transparent;
    border: 1px solid var(--border);
    border-radius: var(--radius-md);
    padding: var(--space-2xs) var(--space-s);
    cursor: pointer;
    transition:
      color var(--transition-fast),
      border-color var(--transition-fast);

    &:hover {
      color: var(--fg);
      border-color: var(--border-hover);
    }

    @media only screen and (max-width: 900px) {
      display: none;
    }
  }

  .nav {
    grid-area: nav;
    display: flex;
    align-items: center;
    gap: var(--space-s);
    justify-self: end;

    @media only screen and (max-width: 900px) {
      display: none;
    }
  }

  /* Borderless mono text actions with kbd hint chips (compare / settings / connect / user). */
  .header :global(.nav-action) {
    display: inline-flex;
    align-items: center;
    gap: var(--space-2xs);
    font-family: var(--font-monospace);
    font-size: 0.8125rem;
    color: var(--fg-muted);
    background: none;
    border: none;
    padding: var(--space-3xs) 0;
    cursor: pointer;
    white-space: nowrap;
    transition: color var(--transition-fast);
  }

  .header :global(.nav-action:hover),
  .header :global(.nav-action.active) {
    color: var(--fg);
  }

  kbd {
    font-family: var(--font-monospace);
    font-size: 0.6875rem;
    line-height: 1;
    background: var(--bg-muted);
    border: 1px solid var(--border);
    border-radius: 4px;
    padding: 2px 5px;
    color: var(--fg-subtle);
  }

  /* connect dropdown card */
  .header :global(.connect-card) {
    width: 280px;
    right: 0;
    left: auto;
  }

  .connect-list {
    margin: 0;
    padding: var(--space-3xs);
    list-style: none;
    background: var(--bg-elevated);
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    /* Popovers may use a faint shadow even though the system avoids them. */
    box-shadow: 0 10px 30px -12px rgb(0 0 0 / 0.5);
  }

  .connect-item {
    display: flex;
    align-items: center;
    gap: var(--space-s);
    width: 100%;
    text-align: start;
    padding: var(--space-2xs);
    border-radius: var(--radius-md);
    cursor: pointer;
    transition: background-color var(--transition-fast);

    &:hover,
    &:focus-visible {
      background: var(--bg-muted);
      outline: none;
    }

    &:disabled {
      cursor: wait;
      opacity: 0.7;
    }
  }

  .connect-icon {
    display: grid;
    place-items: center;
    flex-shrink: 0;
    width: 34px;
    height: 34px;
    border: 1px solid var(--border);
    border-radius: var(--radius-md);
    color: var(--fg-muted);
    font-family: var(--font-monospace);
    font-size: 1rem;
    --icon-size: 1.05em;
  }

  .connect-text {
    display: flex;
    flex-direction: column;
    gap: 1px;
    min-width: 0;
  }

  .connect-title {
    font-family: var(--font-monospace);
    font-size: 0.8125rem;
    font-weight: 500;
    color: var(--fg);
  }

  .connect-sub {
    font-size: 0.75rem;
    color: var(--fg-subtle);
  }

  .menu {
    grid-area: menu;
    justify-self: end;
    display: none;

    @media only screen and (max-width: 900px) {
      display: flex;
      align-items: center;
    }
  }

  /* settings dropdown — theme switcher + account link */
  .header :global(.settings-card) {
    width: 220px;
    right: 0;
    left: auto;
  }

  .settings-panel {
    padding: var(--space-2xs);
    background: var(--bg-elevated);
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    box-shadow: 0 10px 30px -12px rgb(0 0 0 / 0.5);
  }

  .settings-label {
    padding: var(--space-3xs) var(--space-3xs) var(--space-2xs);
    font-family: var(--font-monospace);
    font-size: 0.6875rem;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    color: var(--fg-subtle);
  }

  .theme-row {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: var(--space-3xs);
  }

  .theme-option {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: var(--space-3xs);
    padding: var(--space-2xs) var(--space-3xs);
    border: 1px solid transparent;
    border-radius: var(--radius-md);
    font-family: var(--font-monospace);
    font-size: 0.6875rem;
    text-transform: capitalize;
    color: var(--fg-muted);
    cursor: pointer;
    --icon-size: 1.2em;
    transition:
      background-color var(--transition-fast),
      border-color var(--transition-fast),
      color var(--transition-fast);
  }

  .theme-option:hover {
    background: var(--bg-muted);
    color: var(--fg);
  }

  .theme-option.selected {
    background: var(--bg-muted);
    border-color: var(--border-hover);
    color: var(--fg);
  }

  .settings-panel .settings-account {
    display: block;
    margin-top: var(--space-3xs);
    padding: var(--space-2xs) var(--space-3xs) var(--space-3xs);
    border-top: 1px solid var(--border);
    font-family: var(--font-monospace);
    font-size: 0.8125rem;
    color: var(--fg-muted);
  }

  .settings-panel .settings-account:hover {
    color: var(--fg);
  }

  /* theme block inside the mobile menu */
  .theme-block {
    padding: var(--space-2xs) var(--space-xs);
  }

  .wizard-hat {
    margin-right: var(--space-3xs);
  }

  .menu,
  .nav {
    & :global(.current-user-links) {
      left: auto;
      right: 0;
      min-width: 200px;
    }
  }

  .login-menu-item,
  .logout-menu-item,
  .sudo-menu-item {
    cursor: pointer;

    &:disabled {
      cursor: wait;
    }

    & :global(.spinner) {
      margin-right: var(--space-2xs);
    }
  }

  .sudo-menu-item {
    flex-direction: column;

    > .expires-in {
      font-size: 80%;
      font-style: italic;
      padding-top: var(--space-3xs);
    }
  }
</style>
