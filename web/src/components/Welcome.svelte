<script lang="ts">
  import { RIDES, safetyFor, type Ride } from "../lib/finder";
  import { app } from "../lib/state.svelte";
  import type { Dataset } from "../lib/types";
  import RideIcon from "./RideIcon.svelte";

  let { dataset }: { dataset: Dataset } = $props();

  /** Safety scores (0–100) of every helmet that fits a ride, lowest first. */
  function scoresFor(ride: Ride) {
    const scores: number[] = [];
    for (const h of dataset.helmets) {
      const safety = safetyFor(h, app.goals.safetySource);
      if (
        safety != null &&
        (!ride.styles || ride.styles.includes(h.style)) &&
        (!ride.requireNta8776 || h.features.nta8776) &&
        (!app.goals.euOnly || app.goals.market === "us" || h.european_market)
      )
        scores.push(safety * 100);
    }
    return scores.sort((a, b) => a - b);
  }

  const rows = $derived(
    RIDES.map((ride) => {
      const scores = scoresFor(ride);
      return { ride, scores, median: scores.length ? scores[Math.floor(scores.length / 2)]! : null };
    }),
  );

  function choose(ride: Ride) {
    app.goals.ride = ride.key;
    if (ride.suggestedPriority) app.goals.priority = ride.suggestedPriority;
    scrollTo({ top: 0 });
  }

  const labs = $derived(dataset.filters.rating_sources.filter((s) => s.key !== "hiper").map((s) => s.label));
</script>

<section class="mx-auto max-w-5xl pt-10 sm:pt-16" aria-labelledby="ride-q">
  <h1 id="ride-q" class="display text-6xl sm:text-8xl">What do you ride?</h1>
  <p class="mt-5 max-w-[58ch] text-lg text-pretty text-ink-2">
    Pick your riding and Helmi ranks {dataset.helmets.length} helmets by how they did in independent crash tests at
    {labs.slice(0, -1).join(", ")} and {labs.at(-1)}, with current shop prices.
  </p>

  <!-- The key to the strips sits over their column, so it reads as the column's heading. -->
  <div class="ride-grid mt-10 items-end pb-2 text-xs text-ink-3 sm:mt-14">
    <p class="col-start-2 max-sm:col-span-2 sm:col-start-3">
      Each line is one helmet's safety score. The tall line is the middle helmet.
      <span class="mt-1 flex justify-between num" aria-hidden="true"><span>0</span><span>50</span><span>100, safest</span></span>
    </p>
  </div>

  <ul class="border-b border-line-strong">
    {#each rows as { ride, scores, median } (ride.key)}
      <li class="border-t border-line-strong">
        <button class="ride-grid group w-full items-center py-4 text-left transition-colors hover:bg-surface-2 sm:py-5" onclick={() => choose(ride)}>
          <RideIcon ride={ride.key} class="size-6 text-ink-3 transition-colors group-hover:text-accent" />
          <span class="min-w-0">
            <span class="display block text-2xl group-hover:text-accent sm:text-3xl">{ride.label}</span>
            <span class="mt-1 block text-sm text-ink-2">{ride.blurb}</span>
          </span>
          <svg
            class="col-span-full h-7 w-full sm:col-span-1 sm:h-9"
            viewBox="0 0 100 10"
            preserveAspectRatio="none"
            role="img"
            aria-label={median == null ? "No tested helmets" : `Middle safety score ${Math.round(median)} of 100`}
          >
            <line x1="0" x2="100" y1="9.5" y2="9.5" stroke="var(--axis)" vector-effect="non-scaling-stroke" />
            <g class="ticks" stroke="var(--accent)" stroke-width="1.5">
              {#each scores as s, i (i)}
                <line x1={s} x2={s} y1="3" y2="9.5" vector-effect="non-scaling-stroke" />
              {/each}
            </g>
            {#if median != null}
              <line x1={median} x2={median} y1="0" y2="9.5" stroke="var(--text)" stroke-width="2.5" vector-effect="non-scaling-stroke" />
            {/if}
          </svg>
          <span class="col-start-3 row-start-1 text-right text-sm text-ink-2 num sm:col-start-4">
            <span class="font-semibold text-ink">{scores.length}</span> helmets
          </span>
        </button>
      </li>
    {/each}
  </ul>

  <p class="mt-6 max-w-[72ch] text-sm text-ink-3">
    Safety scores are lab percentiles: a score of 90 means safer than 90% of tested helmets. All helmets sold in the EU
    pass the basic EN 1078 standard; these labs test much harder, including rotational impacts.
  </p>
</section>

<style>
  /* One grid for the key and every row, so the strips line up as a single chart. */
  .ride-grid {
    display: grid;
    grid-template-columns: 1.5rem minmax(0, 1fr) auto;
    column-gap: 0.875rem;
    row-gap: 0.625rem;
    padding-inline: 0.5rem;
  }
  @media (width >= 40rem) {
    .ride-grid {
      grid-template-columns: 1.5rem minmax(0, 17rem) minmax(0, 1fr) 6.5rem;
      column-gap: 1.25rem;
    }
  }
  .ticks {
    opacity: 0.4;
    transition: opacity 150ms;
  }
  button:hover .ticks,
  button:focus-visible .ticks {
    opacity: 0.85;
  }
</style>
