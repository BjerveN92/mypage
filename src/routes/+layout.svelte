<script lang="ts">
  import type { LayoutProps } from "./$types";
  import "../global-styling.css";
  let { children }: LayoutProps = $props();
</script>

{@render children()}
