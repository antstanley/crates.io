<script lang="ts">
  import { afterNavigate, goto } from '$app/navigation';
  import { resolve } from '$app/paths';

  import Icon from '$lib/components/Icon.svelte';
  import { getSearchFormContext } from '$lib/search-form.svelte';

  interface Props {
    size?: 'big';
    autofocus?: boolean;
  }

  let { size, autofocus = false }: Props = $props();

  let searchFormContext = getSearchFormContext();
  let inputElement: HTMLInputElement | undefined = $state();

  // Focus the input imperatively instead of using the `autofocus` attribute.
  // Svelte only sets the attribute on mount and never removes it, and
  // SvelteKit's `reset_focus()` refocuses any `[autofocus]` element after
  // each client-side navigation, which would steal focus back to the
  // search bar on every nav once the attribute has been set.
  let hasAutoFocused = false;
  afterNavigate(() => {
    if (autofocus && !hasAutoFocused) {
      hasAutoFocused = true;
      inputElement?.focus();
    }
  });

  function search(event: SubmitEvent) {
    event.preventDefault();
    // eslint-disable-next-line svelte/no-navigation-without-resolve -- resolve() doesn't support query params
    goto(`${resolve('/search')}?q=${encodeURIComponent(searchFormContext.value)}`, { keepFocus: true });
  }

  function handleKeydown(event: KeyboardEvent) {
    // Don't trigger if user is typing in an input/textarea or if modifier keys are pressed
    let target = event.target as HTMLElement;
    if (target.tagName === 'INPUT' || target.tagName === 'TEXTAREA' || target.isContentEditable) {
      return;
    }
    if (event.ctrlKey || event.altKey || event.metaKey) {
      return;
    }

    if (event.key === 's' || event.key === 'S' || event.key === '/') {
      event.preventDefault();
      inputElement?.focus();
    }
  }
</script>

<svelte:window onkeydown={handleKeydown} />

<form
  action="/search"
  role="search"
  autocapitalize="off"
  autocomplete="off"
  spellcheck="false"
  data-test-search-form
  class="form"
  class:size-big={size === 'big'}
  onsubmit={search}
>
  <!-- The `/` hint mirrors npmx (and crates.io's `/` focus shortcut). -->
  <span class="search-slash" aria-hidden="true">/</span>

  <!-- Large screen input with keyboard shortcut hint -->
  <input
    bind:this={inputElement}
    type="text"
    inputmode="search"
    class="input-lg"
    name="q"
    placeholder="search crates..."
    autocorrect="off"
    bind:value={searchFormContext.value}
    required
    aria-label="Search"
    data-test-search-input
  />

  <!-- Small screen input with shorter placeholder -->
  <input
    type="text"
    inputmode="search"
    class="input-sm"
    name="q"
    placeholder="search..."
    autocorrect="off"
    bind:value={searchFormContext.value}
    required
    aria-label="Search"
  />

  <button type="submit" class="submit-button button-reset" aria-label="Search">
    <Icon class="i-mdi:magnify" />
    <span class="submit-label" aria-hidden="true">search</span>
  </button>
</form>

<style>
  .form {
    --border-radius: var(--radius-lg);
    --submit-icon-size: 1.5em;
    /* gap between the inset button and the input edges */
    --btn-inset: var(--space-3xs);
    --submit-button-padding-x: var(--space-2xs);
    --input-padding: var(--space-3xs);
    --slash-left: 12px;
    --input-padding-left: 28px;
    /* clear the inset (icon-only) button */
    --input-padding-right: 42px;

    position: relative;
    display: flex;
    align-items: center;
    font-size: calc(var(--space-s) * 0.9);

    &.size-big {
      --border-radius: var(--radius-xl);
      --btn-inset: 6px;
      --submit-button-padding-x: 14px;
      --input-padding: 14px;
      --slash-left: 18px;
      --input-padding-left: 40px;
      /* clear the inset icon + "search" label button */
      --input-padding-right: 120px;

      font-size: var(--space-s);
    }
  }

  .search-slash {
    position: absolute;
    left: var(--slash-left);
    top: 50%;
    transform: translateY(-50%);
    font-family: var(--font-monospace);
    color: var(--fg-subtle);
    pointer-events: none;
    line-height: 1;
  }

  .input-lg,
  .input-sm {
    font-family: var(--font-monospace);
    border: 1px solid var(--border);
    color: var(--fg);
    background: var(--bg-subtle);
    width: 100%;
    padding: var(--input-padding) var(--input-padding-right) var(--input-padding) var(--input-padding-left);
    border-radius: var(--border-radius);
    transition:
      border-color var(--transition-fast),
      box-shadow var(--transition-fast);

    &::placeholder {
      color: var(--fg-subtle);
    }

    &:focus {
      outline: none;
      border-color: var(--accent);
      box-shadow: 0 0 0 1px var(--accent);
    }
  }

  .input-lg {
    @media only screen and (max-width: 820px) {
      display: none;
    }
  }

  .input-sm {
    display: none;

    @media only screen and (max-width: 820px) {
      display: unset;
    }
  }

  /* Inset, fully-rounded button floating inside the input — matches npmx. */
  .submit-button {
    position: absolute;
    right: var(--btn-inset);
    top: var(--btn-inset);
    bottom: var(--btn-inset);
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: var(--space-3xs);
    padding-inline: var(--submit-button-padding-x);
    font-family: var(--font-monospace);
    color: var(--bg);
    background-color: var(--fg);
    border-radius: var(--radius-md);
    cursor: pointer;
    transition:
      background-color var(--transition-fast),
      color var(--transition-fast);

    --icon-size: var(--submit-icon-size);

    &:hover {
      color: var(--bg);
      background-color: var(--accent);
    }
  }

  /* The "search" word only appears on the large hero button. */
  .submit-label {
    display: none;
    font-size: 0.9em;
    padding-right: var(--space-3xs);
  }

  .size-big .submit-label {
    display: inline;
  }
</style>
