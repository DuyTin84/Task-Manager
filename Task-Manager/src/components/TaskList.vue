
<script setup>
// Nhận dữ liệu từ component cha thông qua props
const props = defineProps({
  tasks: {
    type: Array,
    required: true
  }
})

// Khai báo các sự kiện mà component có thể gửi lên cha
const emit = defineEmits([
  'toggle-task',
  'delete-task'
])

// Đánh dấu công việc hoàn thành hoặc chưa hoàn thành
function toggleTask(id) {
  emit('toggle-task', id)
}

// Xóa công việc
function deleteTask(id) {
  emit('delete-task', id)
}
</script>

<template>
  <div>
    <h3>Danh sách công việc</h3>

    <!-- Nếu danh sách rỗng -->
    <p v-if="props.tasks.length === 0">
      Chưa có công việc nào!
    </p>

    <!-- Hiển thị danh sách -->
    <div
      v-for="task in props.tasks"
      :key="task.id"
      class="task-item"
    >
      <!-- Checkbox đánh dấu hoàn thành -->
      <input
        type="checkbox"
        :checked="task.completed"
        @change="toggleTask(task.id)"
      />

      <!-- Tên công việc -->
      <span :class="{ completed: task.completed }">
        {{ task.title }}
      </span>

      <!-- Mức độ ưu tiên -->
      <span>
        {{ task.priority }}
      </span>

      <!-- Nút xóa -->
      <button @click="deleteTask(task.id)">
        Xóa
      </button>
    </div>
  </div>
</template>

<style scoped>
.task-item {
  display: flex;
  align-items: center;
  gap: 10px;
  margin: 10px 0;
}

.completed {
  text-decoration: line-through;
  color: gray;
}
</style>