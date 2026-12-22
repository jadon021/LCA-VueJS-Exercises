<script>
export default {
  name: "SessionList",
  props: {
    sessions: {
      type: Array,
      required: true,
    },
    hasAnySessions: {
      type: Boolean,
      required: true,
    },
  },
  emits: ["delete-session", "clear-filter"],
};
</script>

<template>
  <section class="card list-card">
    <div class="list-header">
      <h2>Scheduled Sessions</h2>
      <span class="count-tag">{{ sessions.length }} shown</span>
    </div>

    <TransitionGroup
      v-if="sessions.length"
      name="session"
      tag="ul"
      class="session-list"
    >
      <li v-for="session in sessions" :key="session.id" class="session-item">
        <div class="session-info">
          <h3>{{ session.name }}</h3>
          <p class="coach">
            Coach: <strong>{{ session.coach }}</strong>
          </p>
          <p class="schedule">
            {{ session.date }} · {{ session.time }} · Capacity:
            {{ session.capacity }}
          </p>
        </div>
        <button
          type="button"
          class="btn-danger"
          @click="$emit('delete-session', session.id)"
        >
          Delete
        </button>
      </li>
    </TransitionGroup>

    <div v-else-if="!hasAnySessions" class="empty-state">
      <p>No sessions scheduled</p>
      <span
        >Use the form to add a yoga, pilates, strength, or spinning class.</span
      >
    </div>

    <div v-else class="empty-state">
      <p>No sessions match your search filter.</p>
      <button
        type="button"
        class="btn-secondary"
        @click="$emit('clear-filter')"
      >
        Clear Filter
      </button>
    </div>
  </section>
</template>
