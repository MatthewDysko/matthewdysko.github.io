<script lang="ts">
	let { image = '/spam.png' }: { image?: string } = $props();
</script>

<div class="w-full aspect-[23/32] rounded-2xl bg-contain" style="background-image: url('{image}');">
</div>
