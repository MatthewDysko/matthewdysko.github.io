<script lang="ts">
	let { image = '/spam.png', shadowColor = 'var(--color-orange-400)' }: { image?: string; shadowColor?: string } = $props();
</script>

<div class="rounded-2xl shadow shadow-(color:--card-shadow)" style="--card-shadow: {shadowColor}; min-height: 178px; min-width: 128px; background-size: contain; background-image: url('{image}');">
</div>
