<script lang="ts">
    import Card from "#lib/components/card.svelte";
    import PreviewCard from "#lib/components/preview-card.svelte";
    import Archetype from "#lib/components/archetype.svelte";
    import p31 from "#lib/assets/sets/p31.json";

    type CardData = {
      'card-name': string;
      'file-name': string;
      'flip-side'?: string;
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
    const imageUrl = (fileName: string) => `/${encodeURIComponent(fileName).replaceAll("'", '%27')}`;

    let selected = $state.raw<CardData | undefined>(rarities.flatMap((rarity) => rarity.cards)[0]);
    let previewEl = $state<HTMLElement>();

    function selectCard(card: CardData) {
      selected = card;
      // Below lg the preview stacks above the gallery, so bring it into view
      if (previewEl && !window.matchMedia('(min-width: 64rem)').matches) {
        const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
        previewEl.scrollIntoView({ behavior: reduceMotion ? 'auto' : 'smooth', block: 'start' });
      }
    }

    // Number of characters revealed so far
    let shown = $state(0);
    let mouthOpen = $state(false);

    $effect(() => {
      if (!selected) return;
      const { length } = selected['fun-fact'];
      shown = 0;
      mouthOpen = false;
      if (length === 0) return;

      const mouthTimer = setInterval(() => {
        mouthOpen = !mouthOpen;
      }, 180);
      const timer = setInterval(() => {
        shown += 1;
        if (shown >= length) {
          clearInterval(timer);
          clearInterval(mouthTimer);
          mouthOpen = false;
        }
      }, 10);

      return () => {
        clearInterval(timer);
        clearInterval(mouthTimer);
      };
    });

</script>

<div class="old-font-italic text-2xl sm:text-4xl lg:text-5xl mt-10 lg:mt-20 mb-4 px-2 underline w-full text-center break-words">,-*' ^ '~*-.,_,.-*~ Comical Card Collection ~*-.,_,.-*~' ^ '*-,</div>
<div class="old-font flex flex-col items-center lg:flex-row lg:items-start lg:justify-center mb-20 gap-4 px-2">

    <!-- Preview -->
    <div bind:this={previewEl} class="mt-5 w-full max-w-md scroll-mt-4 lg:max-w-none lg:w-[40%] lg:sticky lg:top-35 lg:self-start">
        {#if selected}
            <div class="w-full flex flex-col items-center lg:items-end">
                <div class="old-font-bold text-3xl text-center lg:text-right text-shadow-md text-shadow-white">{selected['card-name']}</div>
                <div class="w-full flex flex-col-reverse gap-2 lg:flex-row lg:items-end">
                    <div class="min-w-0 lg:flex-1 m-2">
                        <div class="text-black shadow-md shadow-gray-400 bg-gray-400 old-font-bold rounded-xl p-4 text-sm">
                            <span class="sr-only">{selected['fun-fact']}</span>
                            <span aria-hidden="true">{selected['fun-fact'].slice(0, shown)}</span>
                        </div>
                        <svg style="margin-left: 100px;" width="50" height="50" viewBox="0 0 212 222" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <path d="M90 0L0 221.5L211.5 0H90Z" fill="#99A1AF"/>
                        </svg>
                        <img class="sway w-40 h-40 object-contain" src={mouthOpen ? '/tenyo2.png' : '/tenyo.png'} alt="" />
                    </div>

                    <div class="min-w-0 lg:flex-2 lg:self-start">
                        <PreviewCard
                            image={imageUrl(selected['file-name'])}
                            flipImage={selected['flip-side'] ? imageUrl(selected['flip-side']) : undefined}
                        ></PreviewCard>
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
    <div class="flex flex-col justify-center w-full lg:w-1/2">
        {#each rarities as { cards, label, headingClass, shadowColor }}
            <div class="text-shadow-md old-font border-b-2 text-2xl my-5 w-full max-w-[850px] {headingClass}">
                {label}</div>
            <div class="flex gap-4 flex-wrap justify-center lg:justify-end">
                {#each cards as card}
                    <Card
                        image={imageUrl(card['file-name'])}
                        name={card['card-name']}
                        {shadowColor}
                        selected={card === selected}
                        onclick={() => selectCard(card)}
                    ></Card>
                {/each}
            </div>
        {/each}
    </div>
</div>
<div>
    <div class="old-font-italic text-3xl mt-20 mb-4 underline w-full text-center">Set Archetypes</div>

    <div class="flex flex-col w-full justify-center gap-8 lg:flex-row lg:gap-4">
        <div class="flex flex-wrap gap-4 justify-center content-start items-center lg:flex-1 lg:justify-end">
            <div class="old-font-italic text-2xl mb-4 w-[90%] underline text-center">Allied Pairs</div>
            <Archetype {...p31.archetype[0]} color="linear-gradient(135deg, rgba(252, 240, 124, 1) 0%, rgba(0, 115, 255, 1) 100%)">
                <i class="text-xl mt-1 ms ms-w ms-cost ml-2"></i> <!-- white -->
                <i class="text-xl mt-1 ms ms-u ms-cost"></i> <!-- blue -->
            </Archetype>
            <Archetype {...p31.archetype[1]} color="linear-gradient(135deg, rgba(0, 115, 255, 1) 0%, rgba(90, 70, 105, 1) 100%)">
                <i class="text-xl mt-1 ms ms-u ms-cost ml-2"></i> <!-- blue -->
                <i class="text-xl mt-1 ms ms-b ms-cost"></i> <!-- black -->
            </Archetype>
            <Archetype {...p31.archetype[2]} color="linear-gradient(135deg, rgba(90, 70, 105, 1) 0%, rgba(230, 50, 40, 1) 100%)">
                <i class="text-xl mt-1 ms ms-b ms-cost ml-2"></i> <!-- black -->
                <i class="text-xl mt-1 ms ms-r ms-cost"></i> <!-- red -->
            </Archetype>
            <Archetype {...p31.archetype[3]} color="linear-gradient(135deg, rgba(230, 50, 40, 1) 0%, rgba(30, 160, 75, 1) 100%)">
                <i class="text-xl mt-1 ms ms-r ms-cost ml-2"></i> <!-- red -->
                <i class="text-xl mt-1 ms ms-g ms-cost"></i> <!-- green -->
            </Archetype>
            <Archetype {...p31.archetype[4]} color="linear-gradient(135deg, rgba(30, 160, 75, 1) 0%, rgba(252, 240, 124, 1) 100%)">
                <i class="text-xl mt-1 ms ms-g ms-cost ml-2"></i> <!-- green -->
                <i class="text-xl mt-1 ms ms-w ms-cost"></i> <!-- white -->
            </Archetype>
        </div>
        <div class="flex flex-wrap gap-4 justify-center content-start items-center lg:flex-1 lg:justify-start">
            <div class="old-font-italic text-2xl mb-4 w-[90%] underline text-center">Enemy Pairs</div>
            <Archetype {...p31.archetype[5]} color="linear-gradient(135deg, rgba(252, 240, 124, 1) 0%, rgba(90, 70, 105, 1) 100%)">
                <i class="text-xl mt-1 ms ms-w ms-cost ml-2"></i> <!-- white -->
                <i class="text-xl mt-1 ms ms-b ms-cost"></i> <!-- black -->
            </Archetype>
            <Archetype {...p31.archetype[6]} color="linear-gradient(135deg, rgba(0, 115, 255, 1) 0%, rgba(230, 50, 40, 1) 100%)">
                <i class="text-xl mt-1 ms ms-u ms-cost ml-2"></i> <!-- blue -->
                <i class="text-xl mt-1 ms ms-r ms-cost"></i> <!-- red -->
            </Archetype>
            <Archetype {...p31.archetype[7]} color="linear-gradient(135deg, rgba(90, 70, 105, 1) 0%, rgba(30, 160, 75, 1) 100%)">
                <i class="text-xl mt-1 ms ms-b ms-cost ml-2"></i> <!-- black -->
                <i class="text-xl mt-1 ms ms-g ms-cost"></i> <!-- green -->
            </Archetype>
            <Archetype {...p31.archetype[8]} color="linear-gradient(135deg, rgba(230, 50, 40, 1) 0%, rgba(252, 240, 124, 1) 100%)">
                <i class="text-xl mt-1 ms ms-r ms-cost ml-2"></i> <!-- red -->
                <i class="text-xl mt-1 ms ms-w ms-cost"></i> <!-- white -->
            </Archetype>
            <Archetype {...p31.archetype[9]} color="linear-gradient(135deg, rgba(30, 160, 75, 1) 0%, rgba(0, 115, 255, 1) 100%)">
                <i class="text-xl mt-1 ms ms-g ms-cost ml-2"></i> <!-- green -->
                <i class="text-xl mt-1 ms ms-u ms-cost"></i> <!-- blue -->
            </Archetype>
        </div>
    </div>
</div>

<style>
    .sway {
        animation: sway 4s ease-in-out infinite alternate;
        transform-origin: center bottom;
    }

    @keyframes sway {
        from {
            transform: rotate(-10deg);
        }

        to {
            transform: rotate(10deg);
        }
    }

    @media (prefers-reduced-motion: reduce) {
        .sway {
            animation: none;
        }
    }
</style>
