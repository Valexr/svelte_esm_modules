<script lang="ts" module>
    import Gh from "$lib/components/Gh.svelte";
    import type { Name, Repository } from "$types";
</script>

<script lang="ts">
    let { name, repository }: { name: Name; repository: Repository } = $props();
</script>

<svelte:head>
    <title>{name}</title>
</svelte:head>

<!-- experimental await syntax -->
{await import("../plugins/tetrix.js")}

<style>
    @import "app.css";
</style>
