
<template>
  <div class="wrapper">
    <h1>Todo App</h1>
<!-- Add Task Input -->
    <div class="input-row">
      <input type="text" placeholder="add task here" v-model="newTask">
      <button class="add-task" @click="addTask">Add Task</button>
    </div>
<!-- Search Input -->
    <input type="text" placeholder="Search tasks..." v-model="search" class="input-search">
<!-- Filters -->
    <div class="filters">
      <button v-for="f in filters" :key="f" :class="{ active: activeFilter === f }" @click="activeFilter = f">
        {{ f }}
      </button>
    </div>
<!-- Task List -->
    <ul class="task-list">
      <li v-for="task in filteredTasks" :key="task.id" :class="{ done: task.completed, editing: editingTaskId === task.id }">
        <template v-if="editingTaskId === task.id">
          <!-- <input type="text" v-model="editBuffer" @keyup.enter="finishEditing(task)" @blur="finishEditing(task)" > -->
          <input type="text" v-model="editBuffer" class="input-edit"
           @keyup.enter = "finishEditing(task)"
           @keydown.esc="cancelEditing"
            @blur="finishEditing(task)"
           :ref="(el) => el && el.focus()" >
        </template>
        <template v-else>
          <button class="delete" @click="removeTask(task.id)">X</button>
          <button class="fav" @click="toggleFav(task)">
            {{ task.favorite ? '★' : "☆" }}
          </button>
        <input type="checkbox" v-model="task.completed" >
        <span @click="startEditing(task)" >{{ task.text }}</span>
        </template>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { computed, onMounted, ref, watch } from 'vue';

  const newTask = ref('');
  const tasks = ref([]);

function addTask() {
    if(newTask.value.trim() !== '') {
      tasks.value.push({
        id: Date.now(),
        text: newTask.value.trim(),
        completed: false,
        favorite: false,
      });
      newTask.value = '';

      console.log(tasks);

    }
}

function removeTask(id) {
  // filter => creates a new array with all elements that pass the test implemented by the provided function
  tasks.value = tasks.value.filter(task => task.id !== id);
}

// ********   Edit Task ************

const editingTaskId = ref(null);  // stores the id of the task currently being edited, or null if no task is being edited
const editBuffer = ref('');

function startEditing(task) {
  editingTaskId.value = task.id;
  editBuffer.value= task.text;
}

function cancelEditing() {
  editingTaskId.value = null;
  editBuffer.value = '';
}

function finishEditing(task) {
  if (editingTaskId.value !== task.id) return;

  const trimmed = editBuffer.value.trim();
  if (!trimmed) {
    removeTask(task.id);
  } else {
    task.text = trimmed;
  }

  cancelEditing();
}

// ************* Toggle Favorite ***************
function toggleFav(task) {
  task.favorite = !task.favorite;
}

// ************* search **************

const search = ref('');
const activeFilter = ref('All');
const filters = ['All', 'Completed','InComplete', 'Favorite'];

const filteredTasks = computed(() => {
  return tasks.value.
  filter(t => t.text.toLowerCase().includes(search.value.toLowerCase())).
  filter(t => {
    if (activeFilter.value === 'All') return true;
    if (activeFilter.value === 'Completed') return t.completed;
    if (activeFilter.value === 'InComplete') return !t.completed;
    if (activeFilter.value === 'Favorite') return t.favorite;
  })
})

// ***********  Add TO Local Storage ***************

watch(
  tasks,
() => {
  localStorage.setItem('tasks', JSON.stringify(tasks.value));
},
{ deep: true }
)

onMounted(
  () => {
    const saved = localStorage.getItem('tasks');
    if(saved) {
      tasks.value = JSON.parse(saved);
    }
  }
 )


</script>


<style>
  .wrapper {
    max-width: 500px;
    margin: 2rem auto;
    font-family: sans-serif;
    text-align: center;
  }

  .input-row {
    display: flex;
    gap: 0.5rem;
    margin-bottom: 1rem;
  }

  input[type="text"] {
   flex-grow: 1;
   padding: 0.5rem;
   border-radius: 6px;
   border: 1px solid #ccc;
   font-size: 14px;
  }
.add-task {
  padding: 0.5rem 1rem;
  cursor: pointer;
  border-radius: 6px;
  border: none;
  background-color: #4f46e5;
  color: white;
  font-size: 14px;
  transition: background-color 0.3s ease, transform 0.2s ease;
}

.add-task:hover {
  background-color: #4338ca;
  transform: scale(1.05);
}

.task-list {
  list-style: none;
  padding: 0;
}

.task-list li {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem;
  border-bottom: 1px solid #eee;
}
.task-list li.done span {
  text-decoration: line-through;
  color: #888;
}

.delete {
  background: #e53e3e;
  cursor: pointer;
  color: white;
  padding: .2rem .5rem;
  border-radius: 4px;
  border: none;
}

.delete:hover {
  background: #c53030;
}

.editing .input-edit {
  flex-grow: 1;
  padding: 0.5rem;
  border-radius: 6px;
  border: 1px solid #333;
  font-size: 1rem;
}

.fav {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 1.2rem;
  color: #f6c90e;
}

.fav:hover {
  transform: scale(1.2);
}

.input-search {
  width: 100%;
  padding: 0.5rem;
  margin-bottom: 1rem;
  border-radius: 6px;
  border: 1px solid #ccc;
}

.filters button {
  padding: 0.5rem 1rem;
  margin: 0 0.25rem;
  border-radius: 6px;
  border: none;
  background-color: #eee;
  cursor: pointer;
}
.filters button.active {
  background-color: #4f46e5;
  color: white;
}

</style>
