<script setup>
import { ref } from "vue";
import { useRouter } from "vue-router";

import { useTaskStore } from "@/stores/store";
import TaskListing from "./TaskListing.vue";

const router = useRouter();
const fetchstore = useTaskStore();
const tasks = ref(JSON.parse(localStorage.getItem("tasks")) || []);

const showCreateForm = ref(false);
const searchData = ref("");
const searchValue = ref(false);
const filteredTasks = ref([]);
const statusValue = ref("");
const filteredStatusTasks = ref([]);
const filterValue = ref(false);
const filteredDateTasks = ref([]);
const filterDateValue = ref("");
const dateValue = ref(false);

const goToTaskCreation = () => {
  showCreateForm.value = !showCreateForm.value;
  fetchstore.tasksStore = "";
  router.push("/create/:id");
};

const searchByTitle = () => {
  const lowerSearchData = searchData.value.toLowerCase();
  const tempFilteredTasks = [];
  for (const task of tasks.value) {
    if (task.title.toLowerCase().includes(lowerSearchData)) {
      tempFilteredTasks.push(task);
      searchValue.value = true;
    }
  }
  filteredTasks.value = tempFilteredTasks;
};

const filterByStatus = () => {
  const lowerFilterData = statusValue.value.toLowerCase();
  const filteredByStatusTasks = [];
  for (const task of tasks.value) {
    if (task.status.toLowerCase().includes(lowerFilterData)) {
      filteredByStatusTasks.push(task);
      filterValue.value = true;
    }
  }
  filteredStatusTasks.value = filteredByStatusTasks;
};

const filterByDate = () => {
  const filteredByTasks = [];
  dateValue.value = true;
  for (const task of tasks.value) {
    if (task.deadline <= filterDateValue.value) {
      filteredByTasks.push(task);
    }
  }
  filteredDateTasks.value = filteredByTasks;
};

const editTask = (index) => {
  showCreateForm.value = !showCreateForm.value;
  fetchstore.tasksStore = tasks.value.pop(index);
  const editedTask = fetchstore.tasksStore;
  router.push(`/create/${editedTask.id}`);
  tasks.value.splice(index, 1);
  localStorage.setItem("tasks", JSON.stringify(tasks.value));
};
</script>

<template>
  <div
    class="inset-0 overflow-auto bg-gradient-to-r from-teal-100 to-pink-100"
    style="width: 100vw; height: 100vh"
  >
    <div class="flex flex-col md:flex-row">
      <input
        type="search"
        name="search"
        id="search"
        placeholder="Search by Title"
        v-model="searchData"
        class="border-4 bg-transparent px-1 py-1 lg:ml-96 sm:ml-10 mt-6 text-gray-900 border-teal-900 outline-none focus:outline-none rounded-lg min-w-96 h-12"
        @keyup.enter="searchByTitle()"
      />
      <button
        class="mt-7 ml-2 rounded bg-teal-800 px-1 py-1 text-white w-20 h-10"
      >
        <i
          class="fa-solid fa-magnifying-glass"
          style="color: #eff0f0"
          @click="searchByTitle()"
        ></i
        >Search
      </button>
    </div>
    <div class="flex flex-col md:flex-row items-center w-full">
      <button
        class="middle none center rounded-lg m-4 bg-pink-500 py-1 px-1 font-sans text-xs font-bold uppercase text-white shadow-md shadow-pink-500/20 transition-all hover:shadow-lg hover:shadow-pink-500/40 focus:opacity-[0.85] focus:shadow-none active:opacity-[0.85] active:shadow-none disabled:pointer-events-none disabled:opacity-50 disabled:shadow-none min-w-5 h-10"
        data-ripple-light="true"
        @click.prevent="goToTaskCreation"
      >
        <i class="fa-solid fa-plus" style="color: #e8eaee"></i> Create Task
      </button>

      <div class="flex flex-col md:flex-row-reverse md:ml-auto md:mr-4">
        <div
          class="m-4 rounded bg-teal-800 px-1 py-1 h-16 text-white mb-0 md:mb-0 md:mr-4 md:last:mr-0"
        >
          <i class="fa-solid fa-filter fa-lg" style="color: #f5f5f5"></i>
          Filter (by Deadline)

          <label for="deadline" class="block mb-1"></label>
          <input
            type="date"
            id="deadline"
            v-model.trim="filterDateValue"
            @change="filterByDate()"
            class="border border-gray-300 rounded-md px-4 py-2 text-black h-2"
          />
        </div>

        <div class="m-4 rounded bg-teal-800 px-1 py-1 text-white h-16">
          <i class="fa-solid fa-filter fa-lg" style="color: #f5f5f5"></i>
          Filter (by Status)
          <div>
            <select
              class="p-0 mt-1 m-1 mb-1 w-30 text-center rounded-2xl text-black"
              v-model="statusValue"
              @change="filterByStatus()"
            >
              <option disabled value="">Please Select one</option>
              <option>Completed</option>
              <option>Ongoing</option>
            </select>
          </div>
        </div>
      </div>
    </div>

    <div v-if="!searchValue && !filterValue && !dateValue">
      <TaskListing />
    </div>
    <div v-if="searchValue">
      <div class="grid grid-cols-2">
        <div
          v-for="(task, index) in filteredTasks"
          :key="index"
          class="box-border-double border-teal-700 border-4 rounded-lg min-w-20 min-h-20 p-2 m-10 shadow-lg shadow-teal-800/40"
        >
          <div v-if="task && task.status !== ''">
            <div
              v-if="task.status == 'Completed'"
              class="bg-green-500 p-0 m-1 mb-5 w-24 text-center rounded-2xl"
            >
              {{ task.status }}
            </div>
            <div
              v-if="task.status == 'Ongoing'"
              class="bg-red-500 p-0 m-1 w-24 text-center rounded-2xl"
            >
              {{ task.status }}
            </div>
          </div>
          <div v-if="task && task.title !== ''">
            <h1 class="font-mono text-2xl font-bold">{{ task.title }}</h1>
          </div>
          <div v-if="task && task.description !== ''">
            <p class="font-sans">{{ task.description }}</p>
          </div>
          <hr class="border-teal-600 mt-2.5 pt-2.5" />
          <div
            class="flex sm:justify-between lg:justify-between md:justify-between"
          >
            <div
              v-if="task && task.deadline !== ''"
              class="flex lg:w-[90rem] sm:w-48 md:w-[45rem]"
            >
              <h1>{{ task.deadline }}</h1>
            </div>
            <div>
              <button class="p-2" @click="editTask(index)">
                <i class="fa-solid fa-pen"></i>
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div v-if="filterValue == true">
      <div class="grid grid-cols-2">
        <div
          v-for="(task, index) in filteredStatusTasks"
          :key="index"
          class="box-border-double border-teal-700 border-4 rounded-lg min-w-20 min-h-20 p-2 m-10 shadow-lg shadow-teal-800/40"
        >
          <div v-if="task && task.status !== ''">
            <div
              v-if="task.status == 'Completed'"
              class="bg-green-500 p-0 m-1 mb-5 w-24 text-center rounded-2xl"
            >
              {{ task.status }}
            </div>
            <div
              v-if="task.status == 'Ongoing'"
              class="bg-red-500 p-0 m-1 w-24 text-center rounded-2xl"
            >
              {{ task.status }}
            </div>
          </div>
          <div v-if="task && task.title !== ''">
            <h1 class="font-mono text-2xl font-bold">{{ task.title }}</h1>
          </div>
          <div v-if="task && task.description !== ''">
            <p class="font-sans">{{ task.description }}</p>
          </div>
          <hr class="border-teal-600 mt-2.5 pt-2.5" />
          <div
            class="flex sm:justify-between lg:justify-between md:justify-between"
          >
            <div
              v-if="task && task.deadline !== ''"
              class="flex lg:w-[90rem] sm:w-48 md:w-[45rem]"
            >
              <h1>{{ task.deadline }}</h1>
            </div>
            <div>
              <button class="p-2" @click="editTask(index)">
                <i class="fa-solid fa-pen"></i>
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div v-if="dateValue == true">
      <div class="grid grid-cols-2">
        <div
          v-for="(task, index) in filteredDateTasks"
          :key="index"
          class="box-border-double border-teal-700 border-4 rounded-lg min-w-20 min-h-20 p-2 m-10 shadow-lg shadow-teal-800/40"
        >
          <div v-if="task && task.status !== ''">
            <div
              v-if="task.status == 'Completed'"
              class="bg-green-500 p-0 m-1 mb-5 w-24 text-center rounded-2xl"
            >
              {{ task.status }}
            </div>
            <div
              v-if="task.status == 'Ongoing'"
              class="bg-red-500 p-0 m-1 w-24 text-center rounded-2xl"
            >
              {{ task.status }}
            </div>
          </div>
          <div v-if="task && task.title !== ''">
            <h1 class="font-mono text-2xl font-bold">{{ task.title }}</h1>
          </div>
          <div v-if="task && task.description !== ''">
            <p class="font-sans">{{ task.description }}</p>
          </div>
          <hr class="border-teal-600 mt-2.5 pt-2.5" />
          <div
            class="flex sm:justify-between lg:justify-between md:justify-between"
          >
            <div
              v-if="task && task.deadline !== ''"
              class="flex lg:w-[90rem] sm:w-48 md:w-[45rem]"
            >
              <h1>{{ task.deadline }}</h1>
            </div>
            <div>
              <button class="p-2" @click="editTask(index)">
                <i class="fa-solid fa-pen"></i>
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
