<script>
export default {
  name: "PropertyCard",
  props: {
    property: {
      type: Object,
      required: true,
    },
    isBookmarked: {
      type: Boolean,
      default: false,
    },
  },
  emits: ["toggle-bookmark"],
};
</script>

<template>
  <article class="property-card" :class="{ unavailable: !property.available }">
    <div class="image-wrapper">
      <img :src="property.image" :alt="property.title" />
      <span v-if="!property.available" class="badge-unavailable">
        Not Available
      </span>
      <button
        type="button"
        class="bookmark-btn"
        :class="{ saved: isBookmarked }"
        :aria-label="isBookmarked ? 'Remove bookmark' : 'Bookmark property'"
        @click="$emit('toggle-bookmark', property.id)"
      >
        {{ isBookmarked ? "★ Saved" : "☆ Save" }}
      </button>
    </div>

    <div class="card-body">
      <div class="card-top">
        <span class="property-type">{{ property.type }}</span>
        <span class="bedrooms">{{ property.bedrooms }} Bed</span>
      </div>
      <h2 class="property-title">{{ property.title }}</h2>
      <p class="property-location">{{ property.location }}</p>
      <div class="card-footer">
        <p class="property-price">
          R{{ property.price.toLocaleString() }}<span> / night</span>
        </p>
        <span
          class="status-dot"
          :class="property.available ? 'open' : 'closed'"
        >
          {{ property.available ? "Available" : "Booked" }}
        </span>
      </div>
    </div>
  </article>
</template>
