<script>
export default {
  name: "SearchControls",
  props: {
    searchQuery: { type: String, required: true },
    sortOrder: { type: String, required: true },
    maxPrice: { type: Number, required: true },
    priceLimit: { type: Number, required: true },
    showFavouritesOnly: { type: Boolean, required: true },
  },
  emits: [
    "update:searchQuery",
    "update:sortOrder",
    "update:maxPrice",
    "update:showFavouritesOnly",
  ],
};
</script>

<template>
  <section class="controls">
    <input
      type="text"
      class="search-input"
      placeholder="Search by title or location..."
      :value="searchQuery"
      @input="$emit('update:searchQuery', $event.target.value)"
    />

    <select
      class="sort-select"
      :value="sortOrder"
      @change="$emit('update:sortOrder', $event.target.value)"
    >
      <option value="default">Sort: Featured</option>
      <option value="low-high">Price: Low to High</option>
      <option value="high-low">Price: High to Low</option>
    </select>

    <label class="slider-group">
      <span
        >Max Price: <strong>R{{ maxPrice.toLocaleString() }}</strong> /
        night</span
      >
      <input
        type="range"
        min="1000"
        :max="priceLimit"
        step="100"
        :value="maxPrice"
        @input="$emit('update:maxPrice', Number($event.target.value))"
      />
    </label>

    <button
      type="button"
      class="fav-filter-btn"
      :class="{ active: showFavouritesOnly }"
      @click="$emit('update:showFavouritesOnly', !showFavouritesOnly)"
    >
      {{ showFavouritesOnly ? "Showing Favourites ★" : "Favourites Only ☆" }}
    </button>
  </section>
</template>
