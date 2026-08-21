<script setup lang="ts">
import { computed, ref } from 'vue';
import TaskForm from './components/TaskForm.vue';
import FilterButton from './components/FilterButton.vue';
import type { Task, TaskFilter } from './types.ts';
import TaskList from './components/TaskList.vue';


const message = ref("Tasks App");
const tasks = ref<Task[]>([]);
const totalDone = computed(() => tasks.value.reduce((total, task) => task.done ? total + 1 : total, 0));
const filteredTasks = computed(() => {
  switch (filter.value) {
    case 'all':
      return tasks.value;
    case 'todo':
      return tasks.value.filter(task => !task.done);
    case 'done':
      return tasks.value.filter(task => task.done);
    default:
      return tasks.value;
  }
});
const filter = ref<TaskFilter>('all');
function addTask(newTask: string) {
  tasks.value.push({
    id: crypto.randomUUID(),
    title: newTask,
    done: false
  });
}
function toogleDone(id: string) {
  const task = tasks.value.find(task => task.id === id);
  if (task) {
    task.done = !task.done;
  }
}
function removeTask(id: string) {
  const index = tasks.value.findIndex(task => task.id === id);
  if (index !== -1) {
    tasks.value.splice(index, 1);
  }
}

function setFilter (value: TaskFilter) {
  filter.value = value;
}
</script>

<template>
  <main>
      <h1>{{ message }}</h1>
      <TaskForm @add-task="addTask" />
      <h3 v-if="!tasks.length">Add task to get started</h3>
      <h3 v-else>{{ totalDone }} / {{ tasks.length }} tasks completed</h3>
      <div v-if="tasks.length" class="buttons-group">
        <FilterButton :currentFilter="filter" filter="all" @set-filter="setFilter" />
        <FilterButton :currentFilter="filter" filter="todo" @set-filter="setFilter" />
        <FilterButton :currentFilter="filter" filter="done" @set-filter="setFilter" />
      </div>
      <TaskList :tasks="filteredTasks" @toogle-done="toogleDone" @remove-task="removeTask"/>
  </main>
</template>

<style scoped>
  main {
    max-width: 800px;
    margin: 1rem auto;
    padding-inline: 1rem;
  }

  h1 {
    font-size: clamp(1.5rem, 5vw + 1rem, 2.5rem);
  }

  .buttons-group {
    display: flex;
    flex-wrap: wrap;
    justify-content: flex-end;
    gap: 0.5rem;
    margin: 1rem 0;
  }

  @media (max-width: 480px) {
    main {
      margin: 0.5rem auto;
      padding-inline: 0.75rem;
    }

    .buttons-group {
      justify-content: stretch;
    }

    .buttons-group :deep(button) {
      flex: 1 1 0;
      padding-inline: 0.5rem;
    }
  }
</style>
