<script setup>
import { ref, computed, watch } from 'vue';

/*
Todo object structure:
{
  id: number,
  title: string,
  completed: boolean,
  createdAt: Date
}
*/

const todos = ref([]);
const newTodo = ref('');
const filter = ref('all');

todos.value = [
  {
    id: 1,
    title: 'Learn Vue reactivity properly',
    completed: false,
    createdAt: new Date(),
  },
];

const addTodo = () => {
  const title = newTodo.value.trim();
  if (!title) return;
  todos.value.push({
    id: Math.ceil(Math.random() * 1000),
    title,
    completed: false,
    createdAt: new Date(),
  });
  newTodo.value = '';
};
const toggleTodo = (id) => {
  const todo = todos.value.find((t) => t.id === id);
  if (!todo) return;
  todo.completed = !todo.completed;
};
const deleteTodo = (id) => {
  todos.value = todos.value.filter((t) => t.id !== id);
};

const remainingCount = computed(
  () => todos.value.filter((t) => !t.completed).length
);
const filterTodos = computed(() => {
  switch (filter.value) {
    case 'all':
      return todos.value;
    case 'completed':
      return todos.value.filter((t) => t.completed == true);
    case 'active':
      return todos.value.filter((t) => t.completed == false);
    default:
      return todos.value;
  }
});
watch(
  todos,
  (newTodos) => {
    localStorage.setItem('todos', JSON.stringify(newTodos));
  },
  { deep: true }
);
</script>

<template>
  <main class="app">
    <h1>Vue Todo</h1>

    <form @submit.prevent="addTodo" class="todo-form">
      <input
        v-model="newTodo"
        type="text"
        placeholder="What needs to be done?"
      />
      <button>Add</button>
    </form>
    <ul class="todo-list">
      <li v-for="todo in filterTodos" :key="todo.id" class="todo-item">
        <input
          type="checkbox"
          :checked="todo.completed"
          @change="toggleTodo(todo.id)"
        />
        <span :class="{ done: todo.completed }">{{ todo.title }}</span>
        <button class="delete" @click="deleteTodo(todo.id)">✕</button>
      </li>
    </ul>
    <footer class="status">
      <span>{{ remainingCount }} tasks remaining</span>

      <div class="filters">
        <button @click="filter = 'all'">All</button>
        <button @click="filter = 'active'">Active</button>
        <button @click="filter = 'completed'">Completed</button>
      </div>
    </footer>
  </main>
</template>

<style scoped>
.app {
  max-width: 600px;
  margin: 40px auto;
  font-family: system-ui, sans-serif;
}
.todo-form {
  display: flex;
  gap: 8px;
  margin-bottom: 20px;
}

.todo-form input {
  flex: 1;
  padding: 8px;
  font-size: 16px;
}

.todo-form button {
  padding: 8px 16px;
  cursor: pointer;
}
.todo-list {
  list-style: none;
  padding: 0;
}

.todo-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 0;
}

.todo-item span {
  flex: 1;
}

.todo-item .delete {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 16px;
}
.done {
  text-decoration: line-through;
  opacity: 0.6;
}
.status {
  display: flex;
  justify-content: space-between;
  margin-top: 20px;
}

.filters button {
  margin-left: 6px;
  cursor: pointer;
}
</style>
