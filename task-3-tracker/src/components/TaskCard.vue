<template>
  <div class="task-card" :class="{ 'task-done': task.completed }">
    <div class="task-top">
      <span class="category">{{ task.category }}</span>

      <label class="checkbox-wrap">
        <input
          type="checkbox"
          :checked="task.completed"
          @change="onToggle"
        />
        <span>{{ task.completed ? 'Выполнено' : 'В работе' }}</span>
      </label>
    </div>

    <h3 class="task-title">{{ task.title }}</h3>
    <p class="task-desc">{{ task.description }}</p>

    <div v-if="task.subtasks && task.subtasks.length" class="subtasks-block">
      <div class="subtasks-label">Подзадачи:</div>
      <ul class="subtasks-list">
        <li v-for="(sub, index) in task.subtasks" :key="index">
          <label class="sub-item">
            <input type="checkbox" v-model="sub.done" />
            <span :class="{ 'sub-done': sub.done }">{{ sub.title }}</span>
          </label>
        </li>
      </ul>
    </div>
  </div>
</template>

<script>
export default {
  name: 'TaskCard',
  props: {
    task: {
      type: Object,
      required: true
    }
  },
  emits: ['toggle-task'],
  methods: {
    onToggle() {
      this.$emit('toggle-task', this.task.id)
    }
  }
}
</script>

<style scoped>
.task-card {
  background-color: #ffffff;
  border: 1px solid #dcdcdc;
  border-left: 4px solid #0d6efd;
  border-radius: 4px;
  padding: 18px 20px;
  margin-bottom: 15px;
}

.task-done {
  background-color: #f8f9fa;
  border-left-color: #adb5bd;
}

.task-done .task-title {
  text-decoration: line-through;
  color: #777777;
}

.task-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.category {
  background-color: #e9ecef;
  color: #333333;
  font-size: 12px;
  padding: 3px 8px;
  border-radius: 3px;
  font-weight: bold;
}

.checkbox-wrap {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 14px;
  color: #333333;
  cursor: pointer;
}

.task-title {
  font-size: 18px;
  font-weight: bold;
  color: #222222;
  margin-bottom: 6px;
}

.task-desc {
  color: #555555;
  font-size: 14px;
  margin-bottom: 12px;
}

.subtasks-block {
  border-top: 1px solid #eeeeee;
  padding-top: 10px;
}

.subtasks-label {
  font-size: 13px;
  font-weight: bold;
  color: #444444;
  margin-bottom: 6px;
}

.subtasks-list {
  list-style: none;
  padding-left: 4px;
}

.subtasks-list li {
  margin-bottom: 4px;
}

.sub-item {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  color: #333333;
  cursor: pointer;
}

.sub-done {
  text-decoration: line-through;
  color: #888888;
}
</style>
