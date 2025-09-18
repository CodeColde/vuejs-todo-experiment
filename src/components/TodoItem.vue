<script setup lang="ts">
import { defineProps } from 'vue'

defineProps<{
  todo: {
    id: number
    text: string
    completed: boolean
  }
}>()
</script>

<template>
  <div>
    <input type="checkbox" :checked="todo.completed" @change="$emit('toggle', todo.id)" />
    <p>{{ todo.text }}</p>
    <button @click="$emit('remove', todo.id)">Delete</button>
  </div>
</template>
