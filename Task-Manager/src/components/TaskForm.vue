
<script setup>
// Import ref để tạo biến có tính phản ứng (reactive)
import { ref } from 'vue'

// Dữ liệu nhập từ form
const title = ref('')

// Mức độ ưu tiên
const priority = ref('normal')

// Thông báo lỗi
const error = ref('')

// Khai báo sự kiện mà component này có thể gửi lên component cha
const emit = defineEmits(['add-task'])

// Hàm xử lý khi người dùng submit form
function handleSubmit() {
  // Kiểm tra dữ liệu đầu vào
  if (!title.value.trim()) {
    error.value = 'Vui lòng nhập tên công việc'
    return
  }

  // Gửi dữ liệu lên component cha thông qua emit
  emit('add-task', {
    title: title.value.trim(),
    priority: priority.value
  })

  // Reset form sau khi thêm thành công
  title.value = ''
  priority.value = 'normal'
  error.value = ''
}
</script>

<template>
  <form @submit.prevent="handleSubmit">
    <!-- Nhập tên công việc -->
    <div>
      <label>Tên công việc</label>

      <!-- v-model liên kết dữ liệu input với biến title -->
      <input
        v-model="title"
        type="text"
        placeholder="Nhập công việc..."
      />
    </div>

    <!-- Chọn mức độ ưu tiên -->
    <div>
      <label>Mức độ ưu tiên</label>

      <select v-model="priority">
        <option value="low">Thấp</option>
        <option value="normal">Bình thường</option>
        <option value="high">Cao</option>
      </select>
    </div>

    <!-- Hiển thị lỗi nếu có -->
    <p v-if="error">{{ error }}</p>

    <!-- Submit form -->
    <button type="submit">
      Thêm công việc
    </button>
  </form>
</template>

<style scoped>
form {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

input, select {
  padding: 8px;
  width: 100%;
}

button {
  padding: 8px;
  cursor: pointer;
}
</style>