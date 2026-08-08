<template>
  <div class="app-container">
    <Header>

    </Header>
    <Inputcontainer
    @Add-Task="addTask"
    @Update-Task="updateTask"
    >
    </Inputcontainer>
    <Outputcontainer
    :taskname="taskname"
    :taskdate="taskdate"
    :type="type"
    :id="id"
    >

    </Outputcontainer>
  </div>
</template>

<script setup>

import Header from './components/header.vue';
import Inputcontainer from './components/input-container.vue';
import Outputcontainer from './components/output-container.vue';

import { ref } from 'vue';
const taskname = ref('')
const taskdate = ref('')
const type = ref('')
const id = ref('')


function addTask (data){
  taskname.value = data.taskname
  taskdate.value = data.taskdate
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
.app-container {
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
.Inputcontainer__input {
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
.Outputcontainer__title {font-size: 24px; height:32px}
.Header__text { font-style: italic; color: #94a3b8; margin-bottom: 10px; min-height: 40px; }

.Inputcontainer__container.container--input { display: flex; flex-direction: column }
.Inputcontainer__container.container--button { display: flex; gap: 5px; margin-top: 10px; }

.Outputcontainer__container {
  display: flex;
  flex-direction: column-reverse;
}

.Outputcontainer__task {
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
.Outputcontainer__container.container--button { display: flex; gap: 5px;   flex-direction: row; justify-content: right;  height:32px}

.Outputcontainer__button {width: 32px; height:32px; padding:8px 8px}
.Outputcontainer__text {height: 24px; font-size:18px}
</style>