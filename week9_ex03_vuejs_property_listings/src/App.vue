<script>
import { properties } from "./data/properties.js";
import AppHeader from "./components/AppHeader.vue";
import SearchControls from "./components/SearchControls.vue";
import PropertyCard from "./components/PropertyCard.vue";

const STORAGE_KEY = "homes_beyond_bookmarks";

export default {
  name: "App",
  components: {
    AppHeader,
    SearchControls,
    PropertyCard,
  },
  data() {
    return {
      properties,
      searchQuery: "",
      sortOrder: "default",
      maxPrice: 6000,
      priceLimit: 6000,
      showFavouritesOnly: false,
      bookmarks: [],
    };
  },
  created() {
    const saved = localStorage.getItem(STORAGE_KEY);
    if (saved) {
      try {
        this.bookmarks = JSON.parse(saved);
      } catch {
        this.bookmarks = [];
      }
    }
  },
  computed: {
    availableCount() {
      return this.filteredProperties.filter((p) => p.available).length;
    },
    filteredProperties() {
      const query = this.searchQuery.trim().toLowerCase();

      let results = this.properties.filter((property) => {
        const matchesQuery =
          property.title.toLowerCase().includes(query) ||
          property.location.toLowerCase().includes(query);
        const matchesPrice = property.price <= this.maxPrice;
        const matchesFavourite = this.showFavouritesOnly
          ? this.bookmarks.includes(property.id)
          : true;

        return matchesQuery && matchesPrice && matchesFavourite;
      });

      if (this.sortOrder === "low-high") {
        results = [...results].sort((a, b) => a.price - b.price);
      } else if (this.sortOrder === "high-low") {
        results = [...results].sort((a, b) => b.price - a.price);
      }

      return results;
    },
  },
  methods: {
    toggleBookmark(propertyId) {
      if (this.bookmarks.includes(propertyId)) {
        this.bookmarks = this.bookmarks.filter((id) => id !== propertyId);
      } else {
        this.bookmarks.push(propertyId);
      }
      localStorage.setItem(STORAGE_KEY, JSON.stringify(this.bookmarks));
    },
    resetFilters() {
      this.searchQuery = "";
      this.sortOrder = "default";
      this.maxPrice = this.priceLimit;
      this.showFavouritesOnly = false;
    },
  },
};
</script>

<template>
  <div class="app-shell">
    <AppHeader
      :total-count="filteredProperties.length"
      :available-count="availableCount"
      :favourites-count="bookmarks.length"
    />

    <main class="container">
      <SearchControls
        v-model:search-query="searchQuery"
        v-model:sort-order="sortOrder"
        v-model:max-price="maxPrice"
        v-model:show-favourites-only="showFavouritesOnly"
        :price-limit="priceLimit"
      />

      <TransitionGroup
        v-if="filteredProperties.length"
        name="card"
        tag="section"
        class="property-grid"
      >
        <PropertyCard
          v-for="property in filteredProperties"
          :key="property.id"
          :property="property"
          :is-bookmarked="bookmarks.includes(property.id)"
          @toggle-bookmark="toggleBookmark"
        />
      </TransitionGroup>

      <div v-else class="empty-state">
        <p>No properties match your current filters.</p>
        <button type="button" @click="resetFilters">Reset Filters</button>
      </div>
    </main>
  </div>
</template>
