<template>
  <div class="outputContainerContainer">
    <div 
      class="outputContainerTask"
      v-for="task in tasksContainer"
      :key="task.id"
    >
      <div class="outputContainerContainer containerButton"> 
        <button 
          class="outputContainerButton buttonEdit"
          @click="edit(task.id)"
          v-if="task.buttonBoolean === false"
        >
          ⚙️
        </button>
        <button
          @click="update(task.id)"
          class="outputContainerButton buttonSave"
          v-else
        >
          💾
        </button>
        <button 
          class="outputContainerButton buttonDanger" 
          @click="destroy(task.id)"
        >
          ✖
        </button>
      </div>
      <div v-if="task.textBoolean === false" class="outputContainerContainer containerText">
        <h1 class="outputContainerTitle">
          {{ task.taskName }}
        </h1>

        <p class="outputContainerText">
          {{ task.taskDate }}
        </p>
      </div>
      <div v-else class="outputContainerContainer containerInput">
        <input class="outputContainerInput inputPrimary"
        type="text"
        placeholder="name:"
        v-model="name"
        >
        </input>

        <input class="outputContainerInput inputSecondary"
        type="text"
        placeholder="date:"
        v-model="date"
        >
        </input>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
  taskName: String,
  taskDate: String,
  type: String,
  id: Number

})

const tasksContainer = ref([])
const textBoolean = ref([])
const buttonBoolean = ref([])
const name = ref('')
const date = ref('')

watch(
  () => [props.type, props.id, props.taskName, props.taskDate],
  ([newType, newId, newName, newDate]) => {
    if (newType === 'add' && newId !== 0 && newName !== '' && newDate !== '') {
      summonTask()
    }
  }
)

function summonTask() {
  tasksContainer.value.push({
    id: props.id,
    taskName: props.taskName,
    taskDate: props.taskDate,
    textBoolean: false,
    buttonBoolean: false
  })
}
function destroy(id) {
  tasksContainer.value = tasksContainer.value.filter(task => task.id !== id)
}
function edit(id) {
  tasksContainer.value = tasksContainer.value.map(task => {
    if (task.id === id) {
      return { ...task, textBoolean: true, buttonBoolean: true }
    }
    return task
  })
}
function update(id) {
  tasksContainer.value = tasksContainer.value.map(task => {
    if (task.id === id && name.value !== '' && date.value !== '') {
      return { ...task, taskName: name.value, taskDate: date.value, textBoolean: false, buttonBoolean: false }
    }
    return { ...task, textBoolean: false, buttonBoolean: false }
  })
  name.value = ''
  date.value = ''
}

</script>