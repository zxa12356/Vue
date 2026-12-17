<template>
  <div class="layout">
    <header class="header">
      <div class="container header-inner">
        <span class="logo">Трекер задач</span>
        <span class="stats">
          Активных: {{ activeCount }} | Выполнено: {{ completedCount }}
        </span>
      </div>
    </header>

    <main class="container main">
      <!-- Форма создания новой задачи -->
      <div class="box add-box">
        <h2>Новая задача</h2>
        <form @submit.prevent="addTask" class="task-form">
          <div class="form-row">
            <input
              v-model="newTitle"
              type="text"
              placeholder="Название задачи"
              required
            />
            <select v-model="newCategory">
              <option value="Учёба">Учёба</option>
              <option value="Разработка">Разработка</option>
              <option value="Личное">Личное</option>
            </select>
          </div>
          <input
            v-model="newDescription"
            type="text"
            placeholder="Краткое описание задачи"
            required
          />
          <input
            v-model="newSubtasksRaw"
            type="text"
            placeholder="Подзадачи через запятую (необязательно)"
          />
          <button type="submit" class="btn-primary">Создать задачу</button>
        </form>
      </div>

      <!-- Список карточек задач -->
      <div v-if="sortedTasks.length">
        <TaskCard
          v-for="task in sortedTasks"
          :key="task.id"
          :task="task"
          @toggle-task="handleToggleTask"
        />
      </div>
      <div v-else class="box empty">
        Список задач пуст. Добавьте первую задачу выше.
      </div>
    </main>
  </div>
</template>

<script>
import TaskCard from './components/TaskCard.vue'

export default {
  components: {
    TaskCard
  },
  data() {
    return {
      newTitle: '',
      newCategory: 'Учёба',
      newDescription: '',
      newSubtasksRaw: '',
      tasks: []
    }
  },
  computed: {
    // Сортировка: невыполненные сверху, выполненные в конце
    sortedTasks() {
      return [...this.tasks].sort((a, b) => Number(a.completed) - Number(b.completed))
    },
    activeCount() {
      return this.tasks.filter((t) => !t.completed).length
    },
    completedCount() {
      return this.tasks.filter((t) => t.completed).length
    }
  },
  methods: {
    handleToggleTask(taskId) {
      const target = this.tasks.find((t) => t.id === taskId)
      if (target) {
        target.completed = !target.completed
      }
    },
    addTask() {
      if (!this.newTitle.trim()) return

      const subtasks = this.newSubtasksRaw
        .split(',')
        .map((s) => s.trim())
        .filter(Boolean)
        .map((title) => ({ title, done: false }))

      this.tasks.push({
        id: Date.now(),
        category: this.newCategory,
        title: this.newTitle.trim(),
        description: this.newDescription.trim(),
        completed: false,
        subtasks
      })

      this.newTitle = ''
      this.newDescription = ''
      this.newSubtasksRaw = ''
    }
  }
}
</script>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: Arial, Helvetica, sans-serif;
  background-color: #f2f3f5;
  color: #222222;
  font-size: 15px;
  line-height: 1.5;
}

.container {
  max-width: 960px;
  margin: 0 auto;
  padding: 0 20px;
}

.header {
  background-color: #2b3035;
  color: #ffffff;
  border-bottom: 1px solid #1d2124;
}

.header-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 56px;
}

.logo {
  font-size: 19px;
  font-weight: bold;
}

.stats {
  font-size: 14px;
  color: #cccccc;
}

.main {
  margin-top: 30px;
  margin-bottom: 40px;
}

.box {
  background-color: #ffffff;
  border: 1px solid #dcdcdc;
  border-radius: 4px;
  padding: 20px;
  margin-bottom: 20px;
}

h2 {
  font-size: 18px;
  font-weight: normal;
  margin-bottom: 14px;
}

.task-form {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.form-row {
  display: flex;
  gap: 10px;
}

.form-row input {
  flex: 1;
}

input,
select {
  padding: 8px 10px;
  border: 1px solid #cccccc;
  border-radius: 4px;
  font-size: 14px;
}

input:focus,
select:focus {
  outline: none;
  border-color: #0d6efd;
}

.btn-primary {
  align-self: flex-start;
  background-color: #0d6efd;
  color: #ffffff;
  border: none;
  padding: 9px 18px;
  border-radius: 4px;
  font-size: 14px;
  cursor: pointer;
}

.btn-primary:hover {
  background-color: #0b5ed7;
}

.empty {
  color: #666666;
}
</style>
