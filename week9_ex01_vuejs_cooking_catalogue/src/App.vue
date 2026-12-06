<!-- src/App.vue -->
<script setup>
import { computed, ref } from "vue";
import CourseCard from "./components/CourseCard.vue";
import { initialCourses } from "./data/courses.js";

const courses = ref(initialCourses);
const showAvailableOnly = ref(false);

const wishlistCount = computed(
  () => courses.value.filter((course) => course.saved).length,
);

const visibleCourses = computed(() => {
  if (!showAvailableOnly.value) {
    return courses.value;
  }
  return courses.value.filter((course) => !course.soldOut);
});

function handleToggleWishlist(courseId) {
  const target = courses.value.find((course) => course.id === courseId);
  if (!target || target.soldOut) return;
  target.saved = !target.saved;
}
</script>

<template>
  <div class="page-shell">
    <header class="site-header">
      <div class="header-inner">
        <div>
          <p class="brand-kicker">Cooking Masterclass</p>
          <h1>Chef Workshops &amp; Catalogue</h1>
          <p class="subtitle">
            Explore hands-on culinary sessions and save your favourites to your
            wishlist.
          </p>
        </div>

        <div class="wishlist-counter" aria-live="polite">
          <span class="counter-label">Wishlist</span>
          <strong class="counter-value">{{ wishlistCount }}</strong>
        </div>
      </div>
    </header>

    <main class="main-content">
      <div class="toolbar">
        <p class="results-text">
          Showing <strong>{{ visibleCourses.length }}</strong> of
          {{ courses.length }} workshops
        </p>

        <label class="filter-toggle">
          <input type="checkbox" v-model="showAvailableOnly" />
          <span>Available classes only</span>
        </label>
      </div>

      <section class="course-grid" aria-label="Cooking Courses">
        <CourseCard
          v-for="course in visibleCourses"
          :key="course.id"
          :course="course"
          @toggle-wishlist="handleToggleWishlist"
        />
      </section>
    </main>
  </div>
</template>
