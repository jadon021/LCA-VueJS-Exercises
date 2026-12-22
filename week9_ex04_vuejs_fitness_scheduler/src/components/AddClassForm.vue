<script>
export default {
  name: "AddClassForm",
  emits: ["add-session"],
  data() {
    return {
      form: {
        name: "",
        coach: "",
        date: "",
        time: "",
        capacity: 15,
      },
      errors: {},
      submittedOnce: false,
    };
  },
  methods: {
    validate() {
      const errors = {};

      if (!this.form.name.trim()) {
        errors.name = "Class name is required.";
      }
      if (!this.form.coach.trim()) {
        errors.coach = "Coach name is required.";
      }
      if (!this.form.date) {
        errors.date = "Please choose a date.";
      }
      if (!this.form.time) {
        errors.time = "Please choose a start time.";
      }
      const cap = Number(this.form.capacity);
      if (!Number.isFinite(cap) || cap < 1 || cap > 100) {
        errors.capacity = "Capacity must be between 1 and 100.";
      }

      this.errors = errors;
      return Object.keys(errors).length === 0;
    },
    handleSubmit() {
      this.submittedOnce = true;
      if (!this.validate()) return;

      this.$emit("add-session", {
        id: Date.now(),
        name: this.form.name.trim(),
        coach: this.form.coach.trim(),
        date: this.form.date,
        time: this.form.time,
        capacity: Number(this.form.capacity),
      });

      this.form = {
        name: "",
        coach: "",
        date: "",
        time: "",
        capacity: 15,
      };
      this.errors = {};
      this.submittedOnce = false;
    },
  },
};
</script>

<template>
  <form class="card form-card" @submit.prevent="handleSubmit" novalidate>
    <h2>Add Fitness Class</h2>

    <div class="field">
      <label for="class-name">Class Name</label>
      <input
        id="class-name"
        v-model="form.name"
        type="text"
        placeholder="e.g., Morning Yoga, HIIT, Spinning"
        @input="submittedOnce && validate()"
      />
      <small v-if="errors.name" class="error-text">{{ errors.name }}</small>
    </div>

    <div class="field">
      <label for="coach-name">Coach</label>
      <input
        id="coach-name"
        v-model="form.coach"
        type="text"
        placeholder="e.g., Lerato, Tariq"
        @input="submittedOnce && validate()"
      />
      <small v-if="errors.coach" class="error-text">{{ errors.coach }}</small>
    </div>

    <div class="field-row">
      <div class="field">
        <label for="class-date">Date</label>
        <input
          id="class-date"
          v-model="form.date"
          type="date"
          @change="submittedOnce && validate()"
        />
        <small v-if="errors.date" class="error-text">{{ errors.date }}</small>
      </div>

      <div class="field">
        <label for="class-time">Time</label>
        <input
          id="class-time"
          v-model="form.time"
          type="time"
          @change="submittedOnce && validate()"
        />
        <small v-if="errors.time" class="error-text">{{ errors.time }}</small>
      </div>
    </div>

    <div class="field">
      <label for="class-capacity">Capacity</label>
      <input
        id="class-capacity"
        v-model.number="form.capacity"
        type="number"
        min="1"
        max="100"
        @input="submittedOnce && validate()"
      />
      <small v-if="errors.capacity" class="error-text">{{
        errors.capacity
      }}</small>
    </div>

    <button type="submit" class="btn-primary">Add Session</button>
  </form>
</template>
