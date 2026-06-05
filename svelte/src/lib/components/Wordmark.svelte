<script lang="ts">
  interface Props {
    /** Any CSS font-size value, e.g. `var(--space-m)` or `clamp(2.75rem, 9vw, 4.5rem)`. */
    size?: string;
  }

  let { size = 'var(--space-m)' }: Props = $props();
</script>

<!--
  npmx-style wordmark: Geist Mono medium, with the single accent splash on the
  `.io` TLD (echoing npmx's sky slash glyph). Used both small in the header and
  large in the home hero.
-->
<span class="wordmark" style="font-size: {size}">crates<span class="tld">.io</span></span>

<style>
  .wordmark {
    font-family: var(--font-monospace);
    font-weight: 500;
    letter-spacing: -0.01em;
    line-height: 1;
    color: var(--fg);
  }

  .tld {
    color: var(--accent);
  }
</style>
