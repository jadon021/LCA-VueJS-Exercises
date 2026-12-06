<!-- src/components/CourseCard.vue -->
<script setup>
defineProps({
  course: {
    type: Object,
    required: true,
  },
});

const emit = defineEmits(["toggle-wishlist"]);

function formatPrice(amount) {
  return `R${amount.toLocaleString("en-ZA")}`;
}
</script>

<template>
  <article class="course-card" :class="{ 'is-sold-out': course.soldOut }">
    <div class="card-top">
      <span class="level-pill">{{ course.level }}</span>
      <span
        class="status-badge"
        :class="course.soldOut ? 'status-sold-out' : 'status-available'"
      >
        {{ course.soldOut ? "Sold Out" : "Available" }}
      </span>
    </div>

    <p class="course-tag">{{ course.tag }}</p>
    <h2 class="course-title">{{ course.title }}</h2>
    <p class="course-chef">
      Hosted by <strong>{{ course.chef }}</strong>
    </p>

    <div class="card-footer">
      <span class="course-price">{{ formatPrice(course.price) }}</span>

      <button
        type="button"
        class="wishlist-btn"
        :class="{ saved: course.saved }"
        :disabled="course.soldOut"
        @click="emit('toggle-wishlist', course.id)"
      >
        <span v-if="course.soldOut">Sold Out</span>
        <span v-else>{{
          course.saved ? "Saved in Wishlist" : "Save to Wishlist"
        }}</span>
      </button>
    </div>
  </article>
</template>
