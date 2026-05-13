<template>
  <button @click="displayForm = true">Show Form</button>

  <div v-show="displayForm">
    <form @submit.prevent="createTodo">
      <label for="todo-description"> Description </label>

      <input
        v-model="data.todoDescription"
        type="text"
        id="todo-description"
        placeholder="Enter Todo"
        @keydown.ctrl.enter="createTodo"
      />

      <input v-model="data.todoColor" type="color" />

      <input type="submit" value="Create" />
    </form>

    <!-- Dynamic Uppercase -->
    <p v-if="data.todoDescription">
      Uppercase Version:
      <strong>
        {{ data.todoDescription.toUpperCase() }}
      </strong>
    </p>

    <ol>
      <li v-for="(todo, index) in data.todos">
        <div
          style="
            display: flex;
            justify-content: space-between;
            align-items: center;
            width: 550px;
            margin-bottom: 10px;
          "
        >
          <div style="display: flex; align-items: center; gap: 10px">
            <div
              :style="{
                backgroundColor: todo.color,
                width: '20px',
                height: '20px'
              }"
            ></div>

            <del v-if="todo.isCompleted">
              {{ todo.description }}
            </del>

            <span v-else>
              {{ todo.description }}
            </span>
          </div>

          <div style="display: flex; gap: 10px">
            <button @click="editTodo(index)">Edit</button>

            <button @click="deleteTodo(index)">Delete</button>

            <button v-if="!todo.isCompleted" @click="markAsComplete(index)">
              Complete
            </button>

            <button v-else @click="markAsIncomplete(index)">Undo</button>
          </div>
        </div>
      </li>
    </ol>
  </div>
</template>

<script setup>
import { reactive, ref } from "vue";

const displayForm = ref(false);

const data = reactive({
  todos: [],
  todoDescription: "",
  todoColor: "#000000"
});

function createTodo() {
  if (!data.todoDescription.trim()) return;

  data.todos.push({
    description: data.todoDescription,
    isCompleted: false,
    color: data.todoColor
  });

  data.todoDescription = "";
  data.todoColor = "#000000";
}

function deleteTodo(index) {
  data.todos.splice(index, 1);
}

function markAsComplete(index) {
  data.todos[index].isCompleted = true;
}

function markAsIncomplete(index) {
  data.todos[index].isCompleted = false;
}

function editTodo(index) {
  const updatedTodo = prompt("Edit Todo", data.todos[index].description);

  if (updatedTodo !== null) {
    data.todos[index].description = updatedTodo;
  }
}
</script>
