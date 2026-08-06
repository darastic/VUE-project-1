<template>
    <div class="Inputcontainer__container container--input">
        <div class="Inputcontainer__input input--primary">
            <input
            type="text"
            placeholder="Name:"
            v-model="name"
            >
        </div>
        <div class="Inputcontainer__input input--secondary">
            <input
            type="text"
            placeholder="Date:"
            v-model="date"
            >
        </div>
    </div>
    <div class="Inputcontainer__container container--button">
        <button @click="AddValue" class="Inputcontainer__button button--success">ADD</button>
    </div>
</template>

<script setup>
import { ref } from 'vue'

const name = ref('')
const date = ref('')

const emit = defineEmits([
  'Add-Task',
  'Remove-Task',
  'Update-Task'
])

function AddValue() {
  emit('Add-Task', {
    taskname: name.value,
    taskdate: date.value
  })
}
function UpdateValue() {
  emit('Update-Task', {
    taskname: name.value,
    taskdate: date.value
  })
}
</script>