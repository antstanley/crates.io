<script lang="ts">
  import type { HTMLAttributes } from 'svelte/elements';

  import Icon from '$lib/components/Icon.svelte';
  import Tooltip from '$lib/components/Tooltip.svelte';
  import { formatShortNum } from '$lib/utils/format-short-num';

  interface Props extends HTMLAttributes<HTMLAnchorElement> {
    title: string;
    subtitle?: string;
    href: string;
    /** Version number shown on the trailing edge. */
    version?: string;
    /** Download count shown on the trailing edge in compact form. */
    downloads?: number;
  }

  let { title, subtitle, href, version, downloads, class: className, ...restProps }: Props = $props();

  // The accessible name is restricted to the crate name via `aria-labelledby`
  // so the screen reader links list stays scannable; the subtitle and trailing
  // value are exposed as a supplementary `aria-describedby` description that is
  // announced after the name instead of being concatenated into it.
  const uid = $props.id();
  const titleId = `${uid}-title`;
  const subtitleId = `${uid}-subtitle`;
  const trailingId = `${uid}-trailing`;

  let hasTrailing = $derived(Boolean(version) || downloads != null);
  let describedBy = $derived.by(() => {
    let describedByIds = [];

    if (subtitle) {
      describedByIds.push(subtitleId);
    }
    if (hasTrailing) {
      describedByIds.push(trailingId);
    }

    if (describedByIds.length !== 0) {
      return describedByIds.join(' ');
    }
  });
</script>

<!-- eslint-disable-next-line svelte/no-navigation-without-resolve -->
<a {href} class={['box', className]} aria-labelledby={titleId} aria-describedby={describedBy} {...restProps}>
  <div class="left">
    <div class="title" id={titleId} data-test-title>{title}</div>
    {#if subtitle}
      <div class="subtitle" id={subtitleId} data-test-subtitle>
        {subtitle}
        <Tooltip text={subtitle} onlyWhenTruncated delay={350} side="bottom" />
      </div>
    {/if}
  </div>
  {#if version}
    <div class="version" id={trailingId}>
      <span class="sr-only">version </span><span data-test-version>{version}</span>
      <Tooltip text={version} onlyWhenTruncated delay={350} side="bottom" />
    </div>
  {:else if downloads != null}
    <div class="downloads" id={trailingId} data-test-downloads>
      <Icon class="i-mdi:download download-icon" />
      {formatShortNum(downloads)}
      <span class="sr-only">downloads</span>
    </div>
  {:else}
    <Icon class="i-mdi:chevron-right right" />
  {/if}
</a>

<style>
  .box {
    display: flex;
    align-items: center;
    width: 100%;
    height: var(--space-2xl);
    padding: 0 var(--space-s);
    background-color: var(--bg-subtle);
    color: var(--fg);
    text-decoration: none;
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    transition:
      background-color var(--transition-fast),
      border-color var(--transition-fast);

    &:focus-visible {
      outline: 2px solid var(--accent);
      outline-offset: 2px;
    }

    &:hover,
    &:focus-visible {
      color: var(--fg);
      background-color: var(--bg-muted);
      border-color: var(--border-hover);
      transition: background-color var(--transition-instant);
    }
  }

  .left {
    flex-grow: 1;
    width: 0;
  }

  .title,
  .subtitle {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .title {
    font-family: var(--font-monospace);
    font-weight: 500;
    font-size: 15px;
  }

  .subtitle {
    margin-top: var(--space-3xs);
    font-size: 13px;
    color: var(--fg-muted);
  }

  .box :global(.right) {
    height: var(--space-m);
    width: var(--space-m);
    margin-right: calc(-0.8 * var(--space-2xs));
    color: var(--fg-subtle);
  }

  .version,
  .downloads {
    flex-shrink: 0;
    margin-left: var(--space-2xs);
    font-family: var(--font-monospace);
    font-size: 13px;
    color: var(--fg-muted);
  }

  .version {
    max-width: 5em;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .downloads {
    display: flex;
    align-items: center;
    gap: var(--space-4xs);
    white-space: nowrap;
  }

  .downloads :global(.download-icon) {
    width: 1.1em;
    height: 1.1em;
  }
</style>
