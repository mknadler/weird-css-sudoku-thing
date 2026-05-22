<script>
	import Cell from './Cell.svelte';
	import { gameState } from '$lib/state/gameState.svelte';

	gameState.initialGrid = [
		['', '7', '', '5', '8', '3', '', '2', ''],
		['', '5', '9', '2', '', '', '3', '', ''],
		['3', '4', '', '', '', '6', '5', '', '7'],
		['7', '9', '5', '', '', '', '6', '3', '2'],
		['', '', '3', '6', '9', '7', '1', '', ''],
		['6', '8', '', '', '', '2', '7', '', ''],
		['9', '1', '4', '8', '3', '5', '', '7', '6'],
		['', '3', '', '7', '', '1', '4', '9', '5'],
		['5', '6', '7', '4', '2', '9', '', '1', '3']
	]

	// non-reactive clone
	gameState.grid = $state.snapshot(gameState.initialGrid)

	const calculatePattern = (cellX, cellY) => {
		let available = ['1', '2', '3', '4', '5', '6', '7', '8', '9'];

		// or same square
		gameState.grid.forEach((row, rowIndex) => {
			row.forEach((gridCell, colIndex) => {
				if (rowIndex == cellY && colIndex == cellX) {
					// Prevent entries in a cell from counting against its own available options
					return;
				}
				// Remove numbers from the list of available ones if they are in the same row as this cell
				if (rowIndex == cellY) {
					if (available.indexOf(gridCell) >= 0) {
						available.splice(available.indexOf(gridCell), 1);
					}
				}
				// ... or if they're in the same column
				if (colIndex == cellX) {
					if (available.indexOf(gridCell) >= 0) {
						available.splice(available.indexOf(gridCell), 1);
					}
				}
				// .. or if they're in the same square
				/// for a 3+ sized grid i believe just change (or variabilize) the denominator
				if (Math.floor(rowIndex/3) == Math.floor(cellY/3) && Math.floor(colIndex/3) == Math.floor(cellX/3)) {
					if (available.indexOf(gridCell) >= 0) {
						available.splice(available.indexOf(gridCell), 1);
					}
				}
			})
		})

		return `[${available.join()}]`
	}
</script>

<section>
	<div class="board">
		{#each {length: 9}, y}
			{#each {length: 9}, x}
				<Cell cellX={x} cellY={y} pattern={calculatePattern(x, y)} />
			{/each}
		{/each}
	</div>
</section>

<span class="message">Solved!</span>

<style>
	.board {
		width: 600px;
		height: 600px;
		border: 1px solid black;
		background: #ededed;
		display: grid;
		grid-template-columns: repeat(9, 1fr);
		grid-template-rows: repeat(9, 1fr);
	}
	.message {
		font-size: 24px;
		font-style: italic;
		display: none;
		margin: 1rem;
	}
	:global(.board:has(.cell:invalid)) {
		border: 2px solid red;
	}
	/* Is this unholy? yes. does it validate a succesful sudoku solve with only css? also yes
		 imo: worth the comedy */
	:global(.board:not(:has(.cell:invalid)):not(:has(.cell:placeholder-shown))) {
		border: 2px solid green;
		.message {
			display: block;
		}
	}
</style>