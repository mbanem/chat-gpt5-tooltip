<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<a href="/" aria-label="Go to homepage" class="sr-only focus:not-sr-only"> Home </a>

<a href="/tooltip" aria-label="Go to tooltip" class="sr-only focus:not-sr-only"> Tooltip </a>
<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

{@render children?.()}
