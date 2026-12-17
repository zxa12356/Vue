<template>
  <div class="layout">
    <header class="header">
      <div class="container header-inner">
        <span class="logo">Журнал записей</span>
        <span class="counter">Всего записей: {{ notes.length }}</span>
      </div>
    </header>

    <main class="container main">
      <div class="box">
        <h1>Список записей</h1>
        <hr class="divider" />

        <!-- Форма добавления новой записи -->
        <form @submit.prevent="addNote" class="add-form">
          <input
            v-model="newNoteText"
            type="text"
            placeholder="Введите текст новой записи..."
            required
          />
          <button type="submit" class="btn-add">Добавить</button>
        </form>

        <!-- Таблица записей (отсортирована по новизне) -->
        <table v-if="sortedNotes.length" class="notes-table">
          <thead>
            <tr>
              <th>Текст записи</th>
              <th class="time-col">Время добавления</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="note in sortedNotes" :key="note.id">
              <td>{{ note.text }}</td>
              <td class="time-col">{{ note.formattedTime }}</td>
            </tr>
          </tbody>
        </table>

        <p v-else class="empty">Записей пока нет.</p>
      </div>
    </main>
  </div>
</template>

<script>
export default {
  data() {
    return {
      newNoteText: '',
      notes: []
    }
  },
  computed: {
    // Сортировка записей в порядке новизны (новые сверху)
    sortedNotes() {
      return [...this.notes].sort((a, b) => b.timestamp - a.timestamp)
    }
  },
  methods: {
    // Форматирование времени в ЧЧ:ММ:СС
    formatTime(date) {
      const pad = (num) => String(num).padStart(2, '0')
      const hours = pad(date.getHours())
      const minutes = pad(date.getMinutes())
      const seconds = pad(date.getSeconds())
      return `${hours}:${minutes}:${seconds}`
    },
    // Добавление новой записи
    addNote() {
      const text = this.newNoteText.trim()
      if (!text) return

      const now = new Date()
      this.notes.push({
        id: Date.now(),
        text: text,
        timestamp: now.getTime(),
        formattedTime: this.formatTime(now)
      })

      this.newNoteText = ''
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

.counter {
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
  padding: 25px;
}

h1 {
  font-size: 24px;
  font-weight: normal;
  color: #222222;
}

.divider {
  border: none;
  border-top: 1px solid #eeeeee;
  margin: 15px 0 20px;
}

.add-form {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

input {
  flex: 1;
  padding: 9px 12px;
  border: 1px solid #cccccc;
  border-radius: 4px;
  font-size: 15px;
}

input:focus {
  outline: none;
  border-color: #0d6efd;
}

.btn-add {
  background-color: #0d6efd;
  color: #ffffff;
  border: none;
  padding: 9px 18px;
  border-radius: 4px;
  font-size: 15px;
  cursor: pointer;
}

.btn-add:hover {
  background-color: #0b5ed7;
}

.notes-table {
  width: 100%;
  border-collapse: collapse;
}

.notes-table th,
.notes-table td {
  padding: 10px 12px;
  border: 1px solid #e0e0e0;
  text-align: left;
}

.notes-table th {
  background-color: #f8f9fa;
  font-weight: bold;
  color: #333333;
}

.notes-table tr:hover {
  background-color: #fafafa;
}

.time-col {
  width: 180px;
  color: #555555;
  font-family: monospace;
  font-size: 14px;
}

.empty {
  color: #666666;
}
</style>
