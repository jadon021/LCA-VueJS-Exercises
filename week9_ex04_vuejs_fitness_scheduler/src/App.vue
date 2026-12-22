<script>
import AddClassForm from "./components/AddClassForm.vue";
import UpcomingBanner from "./components/UpcomingBanner.vue";
import SessionList from "./components/SessionList.vue";

const STORAGE_KEY = "flexzone_fitness_sessions";

const DEFAULT_SESSIONS = [
  {
    id: 1,
    name: "Sunrise Vinyasa Yoga",
    coach: "Lerato",
    date: "2026-12-23",
    time: "07:00",
    capacity: 18,
  },
  {
    id: 2,
    name: "Power Spinning",
    coach: "Tariq",
    date: "2026-12-23",
    time: "17:30",
    capacity: 24,
  },
  {
    id: 3,
    name: "Core Pilates",
    coach: "Hannah",
    date: "2026-12-24",
    time: "09:00",
    capacity: 14,
  },
];

export default {
  name: "App",
  components: {
    AddClassForm,
    UpcomingBanner,
    SessionList,
  },
  data() {
    return {
      sessions: [],
      searchQuery: "",
    };
  },
  created() {
    const saved = localStorage.getItem(STORAGE_KEY);
    if (saved) {
      try {
        const parsed = JSON.parse(saved);
        this.sessions = Array.isArray(parsed) ? parsed : [...DEFAULT_SESSIONS];
        return;
      } catch {
        // Fall back to defaults if JSON is corrupted
      }
    }
    this.sessions = [...DEFAULT_SESSIONS];
  },
  computed: {
    totalSessionsCount() {
      return this.sessions.length;
    },
    filteredSessions() {
      const q = this.searchQuery.trim().toLowerCase();
      const list = !q
        ? this.sessions
        : this.sessions.filter(
            (s) =>
              s.name.toLowerCase().includes(q) ||
              s.coach.toLowerCase().includes(q),
          );

      return [...list].sort((a, b) =>
        `${a.date}T${a.time}`.localeCompare(`${b.date}T${b.time}`),
      );
    },
    nextUpcomingSession() {
      if (!this.sessions.length) return null;
      const now = new Date();
      const sorted = [...this.sessions].sort((a, b) =>
        `${a.date}T${a.time}`.localeCompare(`${b.date}T${b.time}`),
      );
      return (
        sorted.find((s) => new Date(`${s.date}T${s.time}`) >= now) || sorted[0]
      );
    },
  },
  methods: {
    saveSessions() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(this.sessions));
    },
    addSession(newSession) {
      this.sessions.push(newSession);
      this.saveSessions();
    },
    deleteSession(sessionId) {
      this.sessions = this.sessions.filter((s) => s.id !== sessionId);
      this.saveSessions();
    },
  },
};
</script>

<template>
  <div class="page">
    <header class="topbar">
      <div class="topbar-inner">
        <div>
          <h1>FlexZone Fitness</h1>
          <p>Class Scheduler (Lite)</p>
        </div>
        <div class="total-badge">
          Total Sessions: <strong>{{ totalSessionsCount }}</strong>
        </div>
      </div>
    </header>

    <main class="container">
      <UpcomingBanner :next-session="nextUpcomingSession" />

      <div class="filter-bar">
        <input
          v-model="searchQuery"
          type="search"
          placeholder="Search by class name or coach..."
          aria-label="Search by class name or coach"
        />
      </div>

      <div class="layout">
        <AddClassForm @add-session="addSession" />
        <SessionList
          :sessions="filteredSessions"
          :has-any-sessions="sessions.length > 0"
          @delete-session="deleteSession"
          @clear-filter="searchQuery = ''"
        />
      </div>
    </main>
  </div>
</template>
