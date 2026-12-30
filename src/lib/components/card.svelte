<script lang="ts">
	let {
		image,
		name,
		shadowColor = 'var(--color-orange-400)',
		selected = false,
		onclick
	}: {
		image: string;
		name: string;
		shadowColor?: string;
		selected?: boolean;
		onclick: () => void;
	} = $props();
</script>

<button type="button" aria-label={name} aria-pressed={selected} {onclick} class="cursor-pointer rounded-2xl shadow shadow-(color:--card-shadow)" style="--card-shadow: {shadowColor}; min-height: 178px; min-width: 128px; background-size: contain; background-image: url('{image}');">
</button>
