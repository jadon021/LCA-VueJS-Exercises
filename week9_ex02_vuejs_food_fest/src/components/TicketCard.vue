<script setup>
defineProps({
  ticket: {
    type: Object,
    required: true,
  },
});

const emit = defineEmits(["toggle-favourite"]);

function formatZar(amount) {
  return `R${amount.toLocaleString("en-ZA")}`;
}
</script>

<template>
  <article class="ticket-card" :class="{ 'is-featured': ticket.featured }">
    <div class="card-top">
      <span v-if="ticket.featured" class="featured-badge">Featured Tier</span>
      <span v-else class="tier-label">Ticket Option</span>

      <button
        type="button"
        class="fav-btn"
        :class="{ 'is-favourited': ticket.favourited }"
        :aria-pressed="ticket.favourited"
        :aria-label="
          ticket.favourited
            ? `Remove ${ticket.name} from favourites`
            : `Favourite ${ticket.name}`
        "
        @click="emit('toggle-favourite', ticket.id)"
      >
        <span class="heart" aria-hidden="true">{{ ticket.favourited ? "♥" : "♡" }}</span>
        <span>{{ ticket.favourited ? "Favourited" : "Favourite" }}</span>
      </button>
    </div>

    <h2 class="tier-name">{{ ticket.name }}</h2>
    <p class="tier-tagline">{{ ticket.tagline }}</p>

    <div class="price-row">
      <span class="price">{{ formatZar(ticket.price) }}</span>
      <span class="price-note">/ weekend pass</span>
    </div>

    <p class="tier-description">{{ ticket.description }}</p>

    <ul class="benefits-list">
      <li v-for="(benefit, index) in ticket.benefits" :key="index">
        {{ benefit }}
      </li>
    </ul>

    <div class="card-actions">
      <slot name="cta" :ticket="ticket">
        <button
          type="button"
          class="cta-btn"
          :class="{ 'cta-featured': ticket.featured }"
          @click="emit('toggle-favourite', ticket.id)"
        >
          {{ ticket.favourited ? "Saved in Favourites" : "Select & Favourite" }}
        </button>
      </slot>
    </div>
  </article>
</template>
