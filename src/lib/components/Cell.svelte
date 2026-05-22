<script>
	let { cellX, cellY, pattern} = $props();
	import { gameState } from '$lib/state/gameState.svelte';
</script>

<input 
	type="text" 
	class="cell"
	bind:value={gameState.grid[cellY][cellX]}
	disabled={gameState.initialGrid[cellY][cellX] !== ''}
	pattern="{pattern}"
	data-X={cellX}
	data-Y={cellY}
	placeholder=""
/>
 
<style>
	.cell {
		appearance: none;
		display: block;
		width: 100%;
		text-align: center;
		border: none;
		border-right: 1px solid #ccc;
		border-bottom: 1px solid #ccc;
	}
	.cell:disabled {
		background: #eee;
		font-weight: bold;
	}
	.cell:invalid {
		color: red;
	}
	:global(.cell[data-X="2"]),
	:global(.cell[data-X="5"]) {
		border-right: 2px solid black;
	}
	:global(.cell[data-Y="2"]),
	:global(.cell[data-Y="5"]) {
		border-bottom: 2px solid black;
	}
</style>