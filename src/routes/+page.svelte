<script lang="ts">
	import '../app.css';
	import Tooltip from '$lib/components/Tooltip.svelte';

	// State: CSV string for preferred positions
	let preferPosCsv = $state('top,right,bottom,left,');

	// Derived: convert CSV string to array of valid positions
	const preferredPositions = $derived(
		preferPosCsv
			.split(',')
			.map((s) => s.trim())
			.filter(Boolean)
			.filter((s): s is 'top' | 'right' | 'bottom' | 'left' =>
				['top', 'right', 'bottom', 'left'].includes(s)
			)
	);

	// Bundle props for Tooltip
	const props = $derived({
		preferredPositions
	});
</script>

<!-- <svelte:head>
	<link rel="stylesheet" href="/app.css" />
</svelte:head> -->

{#snippet panel()}
	<div class="tooltip-sample-panel">
		<p>Filip Isakovic</p>
		<p>Top‑Left Tooltip</p>
		<div style="font-size:13px; color: var(--muted); margin-top:4px;">
			Renders on first available side.
		</div>
	</div>
{/snippet}

<div>
	<div>
		<h2>Svelte 5 Tooltip (demo)</h2>
		<label>
			Preferred positions CSV:
			<input bind:value={preferPosCsv} style="flex:0; margin-top:6px;" />
		</label>
		<p style="font-size:14px; color: var(--muted);">
			Current array: [{preferredPositions.join(', ')}]
		</p>
	</div>

	<!-- Example: tooltip near top-left -->
	<div style="margin-top: 48px;">
		<Tooltip {...props} {panel}>
			<button class="button">Hover over me</button>
		</Tooltip>
	</div>

	<!-- Example: tooltip in center -->
	<div
		style="margin-top: 48px; display:flex; justify-content:center; align-items:center; height:200px;"
	>
		<div style="display:flex;flex-direction:column;gap:3rem;">
			<Tooltip {...props} {panel}>
				<button class="button">Hover me (left)</button>
			</Tooltip>

			<Tooltip {...props} caption="Filip Isakovic" captionCSS="caption-class">
				<button class="button">Hover me (left)</button>
			</Tooltip>
		</div>
	</div>

	<!-- Spacer to demonstrate scrolling -->
	<div style="height: 120vh;"></div>
</div>

<style>
	.tooltip-sample-panel {
		width: max-content;
		padding: 0.6rem 1.5rem;
		border: 3px solid lightgreen;
		border-radius: 8px;
		color: yellow;
		background-color: navy;
		text-align: center;
		p {
			margin: 0;
			padding: 2px 0;
		}
		p:first-child {
			color: lightgreen;
			font-size: 24px;
		}
	}
	:global(.caption-class) {
		width: max-content !important;
		text-wrap: nowrap;
		padding: 3px 1rem;
		color: yellow;
		background-color: navy;
		border: 1px solid yellow;
		border-radius: 5px;
	}
	/* .tooltip-sample-panel p{
		font-size:24px;
		color:lightgreen'

	} */
	.button {
		border: 4px solid lightgreen;
		border-radius: 10px;
		padding: 6px 1.5rem;
		color: yellow;
		background-color: navy;
	}
</style>
