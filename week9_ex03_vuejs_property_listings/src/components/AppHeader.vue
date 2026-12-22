<script>
export default {
  name: "AppHeader",
  props: {
    totalCount: {
      type: Number,
      required: true,
    },
    availableCount: {
      type: Number,
      required: true,
    },
    favouritesCount: {
      type: Number,
      required: true,
    },
  },
};
</script>

<template>
  <header class="site-header">
    <div class="header-inner">
      <div>
        <h1>Homes &amp; Beyond</h1>
        <p class="tagline">Short-term property rentals across Cape Town</p>
      </div>
      <div class="stats">
        <span class="stat-pill"
          >Total: <strong>{{ totalCount }}</strong></span
        >
        <span class="stat-pill"
          >Available: <strong>{{ availableCount }}</strong></span
        >
        <span class="stat-pill fav-pill"
          >Favourites: <strong>{{ favouritesCount }}</strong></span
        >
      </div>
    </div>
  </header>
</template>
