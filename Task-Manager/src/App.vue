
<script setup>
// Import các hàm cần thiết từ Vue
import { ref, computed } from 'vue'

// Import hai component con
import TaskForm from './components/TaskForm.vue'
import TaskList from './components/TaskList.vue'

// Dữ liệu công việc ban đầu
const tasks = ref([
  {
    id: 1,
    title: 'Học Vue 3 cơ bản',
    priority: 'high',
    completed: false
  },
  {
    id: 2,
    title: 'Thực hành Props và Emit',
    priority: 'normal',
    completed: true
  },
  {
    id: 3,
    title: 'Tìm hiểu Computed',
    priority: 'low',
    completed: false
  }
])

// Computed: tự động tính tổng số công việc
const totalTasks = computed(() => {
  return tasks.value.length
})

// Computed: đếm số công việc đã hoàn thành
const completedTasks = computed(() => {
  return tasks.value.filter(task => task.completed).length
})

// Computed: đếm số công việc chưa hoàn thành
const pendingTasks = computed(() => {
  return totalTasks.value - completedTasks.value
})

// Nhận dữ liệu từ TaskForm và thêm vào danh sách
function addTask(taskData) {
  const newTask = {
    id: Date.now(),
    title: taskData.title,
    priority: taskData.priority,
    completed: false
  }

  tasks.value.push(newTask)
}

// Nhận ID từ TaskList và thay đổi trạng thái công việc
function toggleTask(id) {
  const task = tasks.value.find(task => task.id === id)

  if (task) {
    task.completed = !task.completed
  }
}

// Nhận ID từ TaskList và xóa công việc
function deleteTask(id) {
  tasks.value = tasks.value.filter(task => task.id !== id)
}

// Xóa tất cả công việc đã hoàn thành
function clearCompleted() {
  tasks.value = tasks.value.filter(task => !task.completed)
}
</script>

<template>
  <div class="container">
    <h1>Quản lý công việc</h1>

    <!-- Component nhập công việc -->
    <!-- Lắng nghe sự kiện add-task từ TaskForm -->
    <TaskForm @add-task="addTask" />

    <hr />

    <!-- Thống kê công việc -->
    <div class="statistics">
      <p>Tổng: {{ totalTasks }}</p>
      <p>Hoàn thành: {{ completedTasks }}</p>
      <p>Chưa hoàn thành: {{ pendingTasks }}</p>
    </div>

    <hr />

    <!-- Component hiển thị danh sách -->
    <!-- Truyền tasks từ cha xuống con bằng props -->
    <!-- Lắng nghe các sự kiện từ TaskList -->
    <TaskList
      :tasks="tasks"
      @toggle-task="toggleTask"
      @delete-task="deleteTask"
    />

    <hr />

    <!-- Xóa các công việc đã hoàn thành -->
    <button
      @click="clearCompleted"
      :disabled="completedTasks === 0"
    >
      Xóa công việc đã hoàn thành
    </button>
  </div>
</template>

<style scoped>
.container {
  max-width: 600px;
  margin: 30px auto;
  padding: 20px;
}

.statistics {
  display: flex;
  justify-content: space-between;
}
</style>