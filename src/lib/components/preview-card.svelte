<script lang="ts">
	let { image = '/spam.png', flipImage }: { image?: string; flipImage?: string } = $props();

	let showingFlip = $state(false);
	let flipPhase = $state<'idle' | 'closing' | 'opening'>('idle');

	$effect(() => {
		if (!image) return;
		showingFlip = false;
		flipPhase = 'idle';
	});

	function startFlip() {
		if (flipImage && flipPhase === 'idle') {
			flipPhase = 'closing';
		}
	}

	function handleTransitionEnd(event: TransitionEvent) {
		if (event.propertyName !== 'transform') return;

		if (flipPhase === 'closing') {
			showingFlip = !showingFlip;
			flipPhase = 'opening';
		} else if (flipPhase === 'opening') {
			flipPhase = 'idle';
		}
	}
</script>

<div
	class="preview-card w-full aspect-[23/32] rounded-2xl bg-contain {flipPhase === 'closing' ? 'folded' : ''}"
	ontransitionend={handleTransitionEnd}
	style="background-image: url('{showingFlip && flipImage ? flipImage : image}');"
></div>
{#if flipImage}
	<button class="flip-button" type="button" onclick={startFlip}>
		{showingFlip ? 'Flip (Again)' : 'Flip'}
	</button>
{/if}

<style>
	.flip-button {
		all: revert;
		display: block;
		margin-inline: auto;
	}

	.preview-card {
		transform-origin: center;
		transition: transform 180ms ease-in-out;
	}

	.preview-card.folded {
		transform: scaleX(0);
	}

	@media (prefers-reduced-motion: reduce) {
		.preview-card {
			transition-duration: 0.01ms;
		}
	}
</style>
