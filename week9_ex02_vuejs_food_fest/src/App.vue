<script setup>
import { computed, ref } from "vue";
import TicketCard from "./components/TicketCard.vue";
import { ticketTiers } from "./data/tickets.js";

const tickets = ref(ticketTiers);
const selectedFilter = ref("all");
const sortOrder = ref("default");

const favouriteCount = computed(
  () => tickets.value.filter((tier) => tier.favourited).length
);

const favouriteNames = computed(() =>
  tickets.value.filter((tier) => tier.favourited).map((tier) => tier.name)
);

const displayedTickets = computed(() => {
  let list = [...tickets.value];

  if (selectedFilter.value === "featured") {
    list = list.filter((tier) => tier.featured);
  } else if (selectedFilter.value === "favourites") {
    list = list.filter((tier) => tier.favourited);
  }

  if (sortOrder.value === "price-asc") {
    list.sort((a, b) => a.price - b.price);
  } else if (sortOrder.value === "price-desc") {
    list.sort((a, b) => b.price - a.price);
  }

  return list;
});

function handleToggleFavourite(tierId) {
  const target = tickets.value.find((tier) => tier.id === tierId);
  if (!target) return;
  target.favourited = !target.favourited;
}
</script>

<template>
  <div class="festival-page">
    <header class="hero">
      <div class="hero-inner">
        <div class="hero-copy">
          <p class="eyebrow">Cape Town • Annual Outdoor Culinary &amp; Music Weekend</p>
          <h1>Cape Town Food Fest</h1>
          <p class="hero-subtitle">
            Discover bold flavours from local chefs, vibrant street food vendors, and live
            Cape Town sounds. Preview our weekend ticket tiers and save your favourites
            ahead of ticket release.
          </p>
          <div class="event-meta">
            <span>📍 Green Point &amp; Waterfront Lawn</span>
            <span>🗓️ Weekend Pass Preview</span>
            <span>🎟️ Ticketing Launching Soon</span>
          </div>
        </div>

        <aside class="fav-summary" aria-live="polite">
          <span class="fav-label">Favourited Tiers</span>
          <strong class="fav-count">{{ favouriteCount }}</strong>
          <p v-if="favouriteNames.length" class="fav-list-text">
            {{ favouriteNames.join(", ") }}
          </p>
          <p v-else class="fav-list-text">Tap “Favourite” on any pass to compare options.</p>
        </aside>
      </div>
    </header>

    <main class="main-wrap">
      <section class="controls-bar" aria-label="Filter and sort tickets">
        <div class="filter-pills" role="group" aria-label="Filter ticket tiers">
          <button
            type="button"
            class="pill-btn"
            :class="{ active: selectedFilter === 'all' }"
            @click="selectedFilter = 'all'"
          >
            All Tiers ({{ tickets.length }})
          </button>
          <button
            type="button"
            class="pill-btn"
            :class="{ active: selectedFilter === 'featured' }"
            @click="selectedFilter = 'featured'"
          >
            Featured
          </button>
          <button
            type="button"
            class="pill-btn"
            :class="{ active: selectedFilter === 'favourites' }"
            @click="selectedFilter = 'favourites'"
          >
            Favourites ({{ favouriteCount }})
          </button>
        </div>

        <label class="sort-control">
          <span>Sort by:</span>
          <select v-model="sortOrder">
            <option value="default">Recommended</option>
            <option value="price-asc">Price: Low to High</option>
            <option value="price-desc">Price: High to Low</option>
          </select>
        </label>
      </section>

      <section v-if="displayedTickets.length" class="tiers-grid" aria-label="Ticket Tiers">
        <TicketCard
          v-for="tier in displayedTickets"
          :key="tier.id"
          :ticket="tier"
          @toggle-favourite="handleToggleFavourite"
        />
      </section>

      <div v-else class="empty-state">
        <p>No ticket tiers match this filter yet.</p>
        <button type="button" class="pill-btn active" @click="selectedFilter = 'all'">
          Show All Tiers
        </button>
      </div>
    </main>

    <footer class="site-footer">
      <p>Cape Town Food Fest Landing Preview • Built with Vue 3 &amp; Vite</p>
    </footer>
  </div>
</template>
