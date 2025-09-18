<script setup lang="ts">
import { ref } from 'vue'
import TodoItem from './TodoItem.vue'
import type { TodoItemProps } from '@/types/TodoItem.type'

const todos = ref<TodoItemProps[]>([])
const newTodo = ref('')

const addTodo = () => {
  if (newTodo.value.trim()) {
    todos.value.push({
      id: Date.now(),
      text: newTodo.value,
      completed: false,
    })
    newTodo.value = ''
  }
}

const removeTodo = (id: number) => {
  todos.value = todos.value.filter((todo) => todo.id !== id)
}

const toggleTodo = (id: number) => {
  const todo = todos.value.find((todo) => todo.id === id)
  if (todo) {
    todo.completed = !todo.completed
  }
}
</script>

<template>
  <h1>Todo List</h1>
  <input v-model="newTodo" @keyup.enter="addTodo" placeholder="Add a new todo..." />

  <ul>
    <li v-for="todo in todos" :key="todo.id">
      <TodoItem :todo="todo" @remove="removeTodo(todo.id)" @toggle="toggleTodo(todo.id)" />
    </li>
  </ul>
</template>
