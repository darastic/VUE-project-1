<template>
  <div class="inputContainerContainer containerInput">
    <div class="inputContainerInput inputPrimary">
      <input
        type="text"
        placeholder="name:"
        v-model="name"
      >
    </div>
    <div class="inputContainerInput inputSecondary">
      <input
        type="text"
        placeholder="date:"
        v-model="date"
      >
    </div>
  </div>
  <div class="inputContainerContainer containerButton">
    <button @click="addValue" class="inputContainerButton buttonSuccess">add</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const name = ref('')
const date = ref('')

const emit = defineEmits([
  'addTask',
])

function addValue() {
  emit('addTask', {
    taskName: name.value,
    taskDate: date.value
  })
}
</script>