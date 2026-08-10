<template>
  <div class="appContainer">
    <headerContainer>

    </headerContainer>
    <inputContainer
      @addTask="addTask"
      @updateTask="updateTask"
    >
    </inputContainer>
    <outputContainer
      :taskName="taskName"
      :taskDate="taskDate"
      :type="type"
      :id="id"
    >

    </outputContainer>
  </div>
</template>

<script setup>

import headerContainer from './components/Header.vue';
import inputContainer from './components/input-container.vue'; 
import outputContainer from './components/output-container.vue';
import { ref } from 'vue';
const taskName = ref('')
const taskDate = ref('')
const type = ref('')
const id = ref('')


function addTask (data){
  taskName.value = data.taskName
  taskDate.value = data.taskDate
  id.value = Date.now()
  type.value = 'add'
}

</script>
<style>
:root {
  --primary: #00ff88;
  --bg: #1a1a2e;
  --card: #16213e;
}
body {
  background: var(--bg);
  color: white;
  display: flex;
  justify-content: center;
  padding: 40px 20px;
}
.appContainer {
  background: var(--card);
  padding: 2rem;
  border-radius: 20px;
  width: 100%;
  max-width: 450px;
  box-shadow: 0 20px 50px rgba(0,0,0,0.5);
  border: 1px solid rgba(255,255,255,0.1);
}

input {
  margin: 8px 16px;
  flex-grow: 1;
  width: 80%;
  background: #0f172a;
  color: white;
  border-width: 0;
}
.inputContainerInput {
  max-width: 450px;
  margin: 8px 0;
  border-radius: 10px;
  border: 1px solid #334155;
  background: #0f172a;
}

button {
  background: var(--primary);
  color: #000;
  font-weight: bold;
  border: none;
  padding: 12px;
  margin-bottom: 32px;
  margin-right: 16px;
  border-radius: 10px;
  width: 128px;
  cursor: pointer;
}
button:active {
  transform: scale(0.95);
}

h1 { margin-bottom: 5px; color: var(--primary)}
.outputContainerTitle {font-size: 24px; height:32px}
.headerText { font-style: italic; color: #94a3b8; margin-bottom: 10px; min-height: 40px; }

.inputContainerContainer.containerInput { display: flex; flex-direction: column }
.inputContainerContainer.containerButton { display: flex; gap: 5px; margin-top: 10px; }

.outputContainerContainer {
  display: flex;
  flex-direction: column;
}

.outputContainerTask {
  max-width: 450px;
  height: auto;
  background-color: #1f2833;
  border-radius: 10px;
  border-left: 4px solid var(--primary);
  padding: 8px 10px;
  position: relative;
  display: flex;
  flex-direction: column;
}
.outputContainerContainer.containerButton { display: flex; gap: 5px;   flex-direction: row; justify-content: right;  height:32px}

.outputContainerButton {width: 32px; height:32px; padding:8px 8px}
.outputContainerText {height: 24px; font-size:18px}
</style>