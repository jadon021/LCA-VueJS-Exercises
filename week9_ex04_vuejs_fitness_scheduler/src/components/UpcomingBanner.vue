<script>
export default {
  name: "UpcomingBanner",
  props: {
    nextSession: {
      type: Object,
      default: null,
    },
  },
};
</script>

<template>
  <section v-if="nextSession" class="upcoming-banner">
    <span class="badge">Next Upcoming</span>
    <div>
      <strong>{{ nextSession.name }}</strong> with {{ nextSession.coach }}
      <span class="meta">
        — {{ nextSession.date }} at {{ nextSession.time }} ({{
          nextSession.capacity
        }}
        spots)
      </span>
    </div>
  </section>
</template>
