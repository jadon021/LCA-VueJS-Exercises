# LCA-VueJS-Exercises

# FlexZone Fitness – Class Scheduler (Lite)

A lightweight Vue 3 single-page application that lets gym staff add, search, view, and remove fitness class sessions (such as yoga, pilates, strength training, and spinning) directly in the browser.

## Features

- Add new class sessions with **name, coach, date, time, and capacity**
- Built-in reactive form validation (no external validation libraries)
- Real-time session list with **Delete** button for cancelled classes
- Empty-state message when no sessions are scheduled
- Dynamic total session count in the header
- Search/filter sessions by class name or coach
- Next upcoming session highlight banner
- Local persistence using `localStorage`
- Smooth add/delete transitions with Vue `<TransitionGroup>`

## Installation & Run Instructions

1. Clone the repository and switch to the exercise branch:
   ```bash
   git clone [https://github.com/your-username/LCA-VueJS-Exercises.git](https://github.com/jadon021/LCA-VueJS-Exercises.git)
   cd LCA-VueJS-Exercises
   git checkout week9-vuejs-ex-04
   cd week9_ex04_vuejs_fitness_scheduler
   ```
