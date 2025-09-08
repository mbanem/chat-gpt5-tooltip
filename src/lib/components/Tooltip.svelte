<script lang="ts">
	import { type Snippet } from 'svelte';

	type TProps = {
		panel?: () => Snippet;
		panelArgs?: any[];
		caption?: string;
		captionCSS?: string;
		children?: Snippet;
		preferredPositions: string;
	};
	const {
		panel,
		panelArgs,
		caption,
		captionCSS,
		children,
		preferredPositions = 'top,left,right,bottom'
	}: TProps = $props();

	let show = $state(false);
	let hoveringEl: HTMLElement | null = null;
	let panelEl = $state<HTMLElement | null>(null);
	let style = $state<{ top: number; left: number }>({ top: 0, left: 0 });

	function updatePosition() {
		// console.log('hoveringEl', hoveringEl, 'panelEl', panelEl, preferredPositions);
		if (!hoveringEl || !panelEl) return;
		const h = hoveringEl.getBoundingClientRect();
		const p = panelEl.getBoundingClientRect();

		for (const pos of preferredPositions) {
			let top = 0,
				left = 0;
			if (pos === 'top' && h.top - window.scrollY >= p.height) {
				top = h.top - p.height;
				left = h.left;
				style = { top, left };
				return;
			}
			if (pos === 'bottom' && window.innerHeight - h.bottom >= p.height) {
				top = h.bottom;
				left = h.left;
				style = { top, left };
				return;
			}
			if (pos === 'left' && h.left >= p.width) {
				top = h.top;
				left = h.left - p.width;
				style = { top, left };
				return;
			}
			if (pos === 'right' && window.innerWidth - h.right >= p.width) {
				top = h.top;
				left = h.right;
				style = { top, left };
				return;
			}
		}
	}

	$effect(() => {
		if (show) updatePosition();
	});
</script>

{#snippet captionPanel(style?: string)}
	{#if captionCSS && captionCSS.includes(':')}
		<div bind:this={panelEl} class="caption-default" style={captionCSS ?? ''}>
			{@html caption} Style
		</div>
	{:else}
		<div bind:this={panelEl} class="caption-default {captionCSS}">
			{@html caption}
		</div>
	{/if}
{/snippet}

<div
	bind:this={hoveringEl}
	onmouseenter={() => {
		// console.log('mouseenter');
		show = true;
		updatePosition();
	}}
	onmouseleave={() => (show = false)}
	style="display:inline-block"
	aria-hidden={true}
	role="presentation"
>
	{@render children?.()}
</div>

{#if show}
	<div
		bind:this={panelEl}
		class="tooltip"
		style="position:fixed; top:{style.top}px; left:{style.left}px;"
	>
		{@render panel?.()}
		{#if caption}
			{@render captionPanel()}
		{/if}
	</div>
{/if}

<style>
	.caption-default {
		border: 6px solid skyblue;
		border-radius: 5px;
		color: yellow;
		background-color: navy;
		width: max-content;
		padding: 3px 1rem;
		margin: 0;
		text-align: center;
		font-size: 14px;
		font-family: Arial, Helvetica, sans-serif;
		z-index: 10;
	}
</style>
