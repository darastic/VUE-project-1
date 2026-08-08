  <template>
      <div class="Outputcontainer__container">
          <div 
            class="Outputcontainer__task"
            v-for="task in taskscontainer"
            :key="task.id"
          >
            <div class="Outputcontainer__container container--button"> 
              <button 
                class="Outputcontainer__button button--edit"
                @click="Edit(task.id)"
                v-if="task.buttonboolean === false"
              >
                ⚙️
              </button>
              <button
                @click="Update(task.id)"
                class="Outputcontainer__button button--save"
                v-else
              >
                💾
              </button>
              <button 
                class="Outputcontainer__button button--danger" 
                @click="Destroy(task.id)"
              >
                ✖
              </button>
            </div>
            <div v-if="task.textboolean === false" class="Outputcontainer__container container--text">
              <h1 class="Outputcontainer__title">
                {{ task.taskname }}
              </h1>

              <p class="Outputcontainer__text">
                {{ task.taskdate }}
              </p>
            </div>
            <div v-else class="Outputcontainer__container container--input">
              <input class="Outputcontainer__input input--primary"
              type="text"
              placeholder="Name:"
              v-model="name"
              >
              </input>

              <input class="Outputcontainer__input input--secondary"
              type="text"
              placeholder="Date:"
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
    taskname: String,
    taskdate: String,
    type: String,
    id: Number

  })

  const taskscontainer = ref([])
  const textboolean = ref([])
  const buttonboolean = ref([])
  const name = ref('')
  const date = ref('')

  watch(
    () => [props.type, props.id, props.taskname, props.taskdate],
    ([newType, newId, newName, newDate]) => {
      if (newType === 'add' && newId !== 0 && newName !== '' && newDate !== '') {
        SummonTask()
      }
    }
  )

  function SummonTask() {
    taskscontainer.value.push({
      id: props.id,
      taskname: props.taskname,
      taskdate: props.taskdate,
      textboolean: false,
      buttonboolean: false
    })
  }
  function Destroy(id) {
    taskscontainer.value = taskscontainer.value.filter(task => task.id !== id)
  }
  function Edit(id) {
    taskscontainer.value = taskscontainer.value.map(task => {
      if (task.id === id) {
        return { ...task, textboolean: true, buttonboolean: true }
      }
      return task
    })
  }
  function Update(id) {
    taskscontainer.value = taskscontainer.value.map(task => {
      if (task.id === id && name.value !== '' && date.value !== '') {
        return { taskname: name.value, taskdate: date.value, textboolean: false, buttonboolean: false }
      }
      return task
    })
  }
  
  </script>