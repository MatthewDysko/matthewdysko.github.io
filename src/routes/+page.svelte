<script>
    import Card from "#lib/components/card.svelte";
    import PreviewCard from "#lib/components/preview-card.svelte";

    const mythics = [
      '/spam.png',
      '/spam.png',
      '/spam.png',
      '/spam.png',
      '/spam.png'
    ];

    const rares = [
      '/spam.png',
      '/spam.png',
      '/spam.png',
      '/spam.png',
      '/spam.png'
    ];

    const uncommons = [
      '/spam.png',
      '/spam.png',
      '/spam.png',
      '/spam.png',
      '/spam.png'
    ];

    const commons = [
      '/spam.png',
      '/spam.png',
      '/spam.png',
      '/spam.png',
      '/spam.png'
    ];

    const description = 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Etiam ultrices massa eget aliquet viverra. Curabitur et tortor lectus. Lorem ipsum dolor sit amet, consectetur adipiscing elit. Etiam ultrices massa eget aliquet viverra. Curabitur et tortor lectus.Lorem ipsum dolor sit amet, consectetur adipiscing elit. Etiam ultrices massa eget aliquet viverra. Curabitur et tortor lectus.';

    // Number of characters revealed so far
    let shown = $state(0);

    $effect(() => {
      const timer = setInterval(() => {
        shown += 1;
        if (shown >= description.length) clearInterval(timer);
      }, 10);
      return () => clearInterval(timer);
    });

</script>

<div class="old-font-italic text-5xl mt-20 mb-4 underline w-full text-center">Comical Card Collection</div>
<div class="old-font flex flex-wrap justify-center mb-20 gap-4">

    <!-- Preview -->
    <div class="sticky mt-5 top-10 self-start" style="width: 40%;">
        <div class="w-full flex flex-col items-end">
            <div class="old-font-bold text-3xl">Makoto Tenyo, Tinkering Student</div>
            <div class="w-full flex flex-col-reverse gap-2 lg:flex-row lg:items-end">
                <div class="min-w-0 lg:flex-1">
                    <div class="text-black bg-gray-400 old-font-bold p-4 m-2 text-sm">
                        <span class="sr-only">{description}</span>
                        <span aria-hidden="true">{description.slice(0, shown)}</span>
                    </div>
                    <div class="w-35 h-35 mt-10 bg-red-900">
                        Tenyo
                    </div>
                </div>
                <div class="min-w-0 lg:flex-2 lg:self-start">
                    <PreviewCard></PreviewCard>
                    <div class="mt-4">
                        <div class="w-full text-center"> Art by Mati </div>
                        <div class="w-full text-center"> Design by Mati & Janek </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Gallery -->
    <div class="flex flex-col justify-center" style="width: 50%;">
        <!-- MYTHICS -->
        <div class="text-shadow-md text-shadow-orange-400 old-font text-orange-400 border-b-2 text-2xl" style="margin: 20px; width: 100%; max-width: 850px;">
            Mythics ✦✦✦✦✦</div>
        <div class="flex gap-4 flex-wrap justify-end">
            {#each mythics as image}
                <Card {image} shadowColor="orange"></Card>
            {/each}
        </div>

        <!-- RARES -->
        <div class="text-shadow-md text-shadow-yellow-500 old-font text-yellow-500 border-b-2 text-2xl" style="margin: 20px; width: 100%; max-width: 850px;">
            Rares ✦✦✦✦</div>
        <div class="flex gap-4 flex-wrap justify-end">
            {#each rares as image}
                <Card {image} shadowColor="gold"></Card>
            {/each}
        </div>

        <!-- UNCOMMONS -->
        <div class="text-shadow-md text-shadow-gray-500 old-font text-gray-500 border-b-2 text-2xl" style="margin: 20px; width: 100%; max-width: 850px;">
            Uncommons ✦✦✦ </div>
        <div class="flex gap-4 flex-wrap justify-end">
            {#each uncommons as image}
                <Card {image} shadowColor="silver"></Card>
            {/each}
        </div>

        <!-- COMMONS -->
        <div class="text-shadow-md text-shadow-white old-font white border-b-2 text-2xl" style="margin: 20px; width: 100%; max-width: 850px;">
            Commons ✦✦</div>
        <div class="flex gap-4 flex-wrap justify-end">
            {#each commons as image}
                <Card {image} shadowColor="white"></Card>
            {/each}
        </div>
    </div>
</div>
