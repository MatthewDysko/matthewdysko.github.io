<script lang="ts">
    import Card from "#lib/components/card.svelte";
    import PreviewCard from "#lib/components/preview-card.svelte";
    import p31 from "#lib/assets/sets/p31.json";

    type CardData = {
      'card-name': string;
      'file-name': string;
      'fun-fact': string;
      credits: string[];
    };

    const set: Record<'mythic' | 'rare' | 'uncommon' | 'common', CardData[]> = p31;

    // Gallery sections, highest rarity first
    const rarities = [
      { cards: set.mythic, label: 'Mythics ✦✦✦✦✦', headingClass: 'text-shadow-orange-400 text-orange-400', shadowColor: 'orange' },
      { cards: set.rare, label: 'Rares ✦✦✦✦', headingClass: 'text-shadow-yellow-500 text-yellow-500', shadowColor: 'gold' },
      { cards: set.uncommon, label: 'Uncommons ✦✦✦', headingClass: 'text-shadow-gray-500 text-gray-500', shadowColor: 'silver' },
      { cards: set.common, label: 'Commons ✦✦', headingClass: 'text-shadow-white white', shadowColor: 'white' }
    ];

    // Static files are served from the root
    const imageUrl = (card: CardData) => `/${encodeURIComponent(card['file-name']).replaceAll("'", '%27')}`;

    let selected = $state.raw<CardData | undefined>(rarities.flatMap((rarity) => rarity.cards)[0]);

    // Number of characters revealed so far
    let shown = $state(0);

    $effect(() => {
      if (!selected) return;
      const { length } = selected['fun-fact'];
      shown = 0;
      const timer = setInterval(() => {
        shown += 1;
        if (shown >= length) clearInterval(timer);
      }, 10);
      return () => clearInterval(timer);
    });

</script>

<div class="old-font-italic text-5xl mt-20 mb-4 underline w-full text-center">Comical Card Collection</div>
<div class="old-font flex flex-wrap justify-center mb-20 gap-4">

    <!-- Preview -->
    <div class="sticky mt-5 top-10 self-start" style="width: 40%;">
        {#if selected}
            <div class="w-full flex flex-col items-end">
                <div class="old-font-bold text-3xl">{selected['card-name']}</div>
                <div class="w-full flex flex-col-reverse gap-2 lg:flex-row lg:items-end">
                    <div class="min-w-0 lg:flex-1">
                        <div class="text-black bg-gray-400 old-font-bold p-4 m-2 text-sm">
                            <span class="sr-only">{selected['fun-fact']}</span>
                            <span aria-hidden="true">{selected['fun-fact'].slice(0, shown)}</span>
                        </div>
                        <div class="w-35 h-35 mt-10 bg-red-900">
                            Tenyo
                        </div>
                    </div>
                    <div class="min-w-0 lg:flex-2 lg:self-start">
                        <PreviewCard image={imageUrl(selected)}></PreviewCard>
                        <div class="mt-4">
                            {#each selected.credits as credit}
                                <div class="w-full text-center">{credit}</div>
                            {/each}
                        </div>
                    </div>
                </div>
            </div>
        {/if}
    </div>

    <!-- Gallery -->
    <div class="flex flex-col justify-center" style="width: 50%;">
        {#each rarities as { cards, label, headingClass, shadowColor }}
            <div class="text-shadow-md old-font border-b-2 text-2xl {headingClass}" style="margin: 20px; width: 100%; max-width: 850px;">
                {label}</div>
            <div class="flex gap-4 flex-wrap justify-end">
                {#each cards as card}
                    <Card
                        image={imageUrl(card)}
                        name={card['card-name']}
                        {shadowColor}
                        selected={card === selected}
                        onclick={() => (selected = card)}
                    ></Card>
                {/each}
            </div>
        {/each}
    </div>
</div>
