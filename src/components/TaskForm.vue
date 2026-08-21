<script setup lang="ts">
import { ref } from 'vue';

const emit = defineEmits<{
  addTask: [newTask: string];
}>();
const newTask = ref('');
const error = ref('');
function formSubmited() {
  if (newTask.value.trim()) {
    emit('addTask', newTask.value.trim());
    newTask.value = '';
  } else {
    error.value = 'Please provide a valid value!';
  }
}
</script>

<template>
  <form @submit.prevent="formSubmited">
    <label>
      New Task
      <input
        v-model="newTask"
        name="newTask"
        :aria-invalid="!!error || undefined"
        @input="error = ''"
      />
      <small id="invalid-helper" v-if="error">{{ error }}</small>
    </label>
    <div class="button-container">
      <button>Add</button>
    </div>
  </form>
</template>

<style scoped>
.button-container {
  display: flex;
  justify-content: flex-end;
}
</style>
