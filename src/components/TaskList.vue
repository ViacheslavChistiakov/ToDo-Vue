<script setup lang="ts">
import type { Task } from '../types.ts';

const props = defineProps<{
  tasks: Task[];
}>();
const emit = defineEmits<{
  toogleDone: [id: string];
  removeTask: [id: string];
}>();
</script>

<template>
    <TransitionGroup name="task-list" tag="div" class="task-list">
    <article v-for="task in tasks" :key="task.id" class="task">
      <label>
        <input @input="emit('toogleDone', task.id)" :checked="task.done" type="checkbox" />
        <span :class="{ done: task.done }">
          {{ task.title }}
        </span>
      </label>
      <button class="outline" @click="emit('removeTask', task.id)">Remove</button>
    </article>
    </TransitionGroup>
</template>

<style>
.task-list {
  margin: 1rem 0;
}

.task {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
}

.task label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex: 1 1 200px;
  min-width: 0;
}

.task label span {
  overflow-wrap: anywhere;
}

.task button {
  flex-shrink: 0;
}

.done {
    text-decoration: line-through;
}

.task-list-enter-active,
.task-list-leave-active {
  transition: all 0.5s ease;
}
.task-list-enter-from,
.task-list-leave-to {
  opacity: 0;
  transform: translateX(300px);
}
</style>
