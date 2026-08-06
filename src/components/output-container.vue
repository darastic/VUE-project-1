<template>
    <div class="Outputcontainer__container">
        <div 
          class="Outputcontainer__task"
          v-for="task in taskscontainer"
          :key="task.id"
        >
            <button 
              class="Outputcontainer__button button--danger" 
              @click="Destroy(task.id)"
            >
              X
            </button>

            <h1 class="Outputcontainer__title">
              {{ task.taskname }}
            </h1>

            <p class="Outputcontainer__text">
              {{ task.taskdate }}
            </p>
        </div>
    </div>
</template>

<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
  taskname: String,
  taskdate: String,
  type: String,
  id: Number
})

const taskscontainer = ref([])

watch(
  () => [props.type, props.id],
  ([newType, newId]) => {
    if (newType === 'add' && newId !== 0) {
      TaskSummoner()
    }
  }
)

function TaskSummoner() {
  taskscontainer.value.push({
    id: props.id,
    taskname: props.taskname,
    taskdate: props.taskdate
  })
}

function Destroy(id) {
  taskscontainer.value = taskscontainer.value.filter(task => task.id !== id)
}
</script>