<script>
export default {
  name: "CourseCatalogue",
  props: {
    courses: {
      type: Array,
      required: true,
    },
  },
  emits: ["add-to-cart"],
};
</script>

<template>
  <section class="catalogue-section">
    <h2>Course Catalogue</h2>
    <div class="course-grid">
      <article
        v-for="course in courses"
        :key="course.id"
        class="course-card"
        :class="{ 'is-sold-out': course.soldOut }"
      >
        <div class="image-box">
          <img :src="course.image" :alt="course.title" />
          <span v-if="course.soldOut" class="sold-out-badge">Sold Out</span>
        </div>

        <div class="course-body">
          <div class="meta-row">
            <span>{{ course.level }}</span>
            <span>{{ course.duration }}</span>
          </div>
          <h3>{{ course.title }}</h3>
          <p class="chef">with {{ course.chef }}</p>

          <div class="course-footer">
            <strong class="price">R{{ course.price.toLocaleString() }}</strong>
            <button
              type="button"
              class="btn-add"
              :disabled="course.soldOut"
              @click="$emit('add-to-cart', course)"
            >
              {{ course.soldOut ? "Sold Out" : "Add to Cart" }}
            </button>
          </div>
        </div>
      </article>
    </div>
  </section>
</template>
