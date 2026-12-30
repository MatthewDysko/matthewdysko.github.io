<script lang="ts">
    import type { Snippet } from 'svelte';
    import type { ClassValue } from 'svelte/elements';

    let {
        name = 'Archetype Name',
        desc = 'Archetype Description',
        color = 'var(--color-amber-800)',
        class: className,
        children
    }: {
        name?: string;
        desc?: string;
        /** Any CSS color or gradient, shown at 50% opacity */
        color?: string;
        class?: ClassValue;
        children?: Snippet;
    } = $props();
</script>

<div class={['w-[90%] relative isolate before:absolute before:inset-0 before:-z-10 before:[background:var(--archetype-color)] before:opacity-50 border-double border-gray-400 border-5 old-font', className]} style:--archetype-color={color}>
    <div class="flex w-full justify-center">
        <div class="text-2xl mt-1 text-center text-white text-shadow-sm text-shadow-gray-400">{name}</div>
        {@render children?.()}
    </div>

    <div class="w-full text-center old-font-italic p-2">{desc}</div>


    <!--  -->
</div>
