<script setup>
import { ref } from "vue";
import Ceas from "./Ceas.vue";
const title = "Task List";
// function login(event) {
//   alert("Login button clicked!");
// }
const isAuthentificated = ref(false);

const email = ref("");
const password = ref("");
const CREDENTIALS = {
  email: "sidonia.bacter@gmail.com",
  password: "1234",
};

function login(event) {
  event.preventDefault(); // Prevent the default form submission behavior
  // message.value = "Welcome! You have successfully logged in.";
  if (
    email.value === CREDENTIALS.email &&
    password.value === CREDENTIALS.password
  ) {
    isAuthentificated.value = true;
  } else {
    isAuthentificated.value = false;
  }
}

function writeEmail(event) {
  email.value = event.target.value;
}

const showPassword = ref(false);
</script>

<template>
  <main class="flex min-h-screen items-center justify-center bg-slate-100 p-4">
    <!-- <form
       @submit="login" 
      class="w-full max-w-sm space-y-4 rounded-2xl bg-white p-8 shadow"
    > -->
    <form
      v-if="!isAuthentificated"
      class="w-full max-w-sm space-y-4 rounded-2xl bg-white p-8 shadow"
    >
      <h1 class="text-2xl font-bold text-brand">
        <i class="bi bi-check2-square"></i> {{ title }} <br />
        <!-- <span class="text-sm font-normal text-slate-500">
          {{ message }}
        </span> -->
      </h1>
      <label class="block">
        E-mail
        <!-- <input
          type="email"
          @input="email = $event.target.value"
          class="mt-1 w-full rounded-lg border px-3 py-2"
        /> -->
        <!-- <input
          type="email"
          @input="writeEmail ($event)"
          class="mt-1 w-full rounded-lg border px-3 py-2"
        /> -->
        <input
          type="email"
          v-model="email"
          class="mt-1 w-full rounded-lg border px-3 py-2"
        />
      </label>
      <label class="block">
        Parolă
        <div class="relative mt-1">
          <input
            :type="showPassword ? 'text' : 'password'"
            v-model="password"
            class="w-full rounded-lg border px-3 py-2 pr-10"
          />
          <button
            type="button"
            :aria-label="showPassword ? 'Ascunde parola' : 'Afișează parola'"
            :aria-pressed="showPassword"
            class="absolute inset-y-0 right-0 flex items-center px-3 text-slate-500 hover:text-slate-700"
            @click="showPassword = !showPassword"
          >
            <i
              aria-hidden="true"
              class="bi"
              :class="showPassword ? 'bi-eye-slash' : 'bi-eye'"
            ></i>
          </button>
        </div>
      </label>
      <!-- <button
        type="submit"
        class="w-full rounded-lg bg-brand py-2 font-semibold text-white"
      > -->
      <button
        @click="login"
        class="w-full rounded-lg bg-brand py-2 font-semibold text-white"
      >
        Intră
      </button>
    </form>
    <div v-else>
      <Ceas />

      <br />
      <button
        @click="isAuthentificated = false"
        class="w-full rounded-lg bg-brand py-2 font-semibold text-white"
      >
        Iesire
      </button>
    </div>
  </main>
</template>

<style scoped></style>
