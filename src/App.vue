<script setup>
import { ref } from "vue";
import Ceas from "./Ceas.vue";

const CREDENTIALS = {
  email: "sidonia.bacter@emanuel.ro",
  password: "123456",
};

const title = "Task List";

const isAuthenticate = ref(false);
const email = ref("");
const password = ref("");

// function login() {
//     alert("Login clicked!")
// }
function login(event) {
  event.preventDefault();
  if (!validation()) return;

  if (
    email.value === CREDENTIALS.email &&
    password.value === CREDENTIALS.password
  ) {
    isAuthenticate.value = true;
  } else {
    error.value = "E-mail sau parolă incorecte.";
    isAuthenticate.value = false;
  }
}

function writeEmail(event) {
  email.value = event.target.value;
}

const showPassword = ref(false);

const error = ref("");

function validation() {
  if (email.value === "" || password.value === "") {
    error.value = "E-mail și parolă sunt obligatorii.";
    return false;
  }
  if (!email.value.includes("@")) {
    error.value = "E-mail invalid.";
    return false;
  }
  error.value = "";
  return true;
}
</script>

<template>
  <main class="flex min-h-screen items-center justify-center bg-slate-100 p-4">
    <!-- <form @submit="login" class="w-full max-w-sm space-y-4 rounded-2xl bg-white p-8 shadow"> -->
    <form
      v-if="!isAuthenticate"
      class="w-full max-w-sm space-y-4 rounded-2xl bg-white p-8 shadow"
    >
      <h1 class="text-2xl font-bold text-brand">
        <i class="bi bi-check2-square"></i> {{ title }} <br />
        <!-- <span class="text-sm font-normal text-slate-500">{{ message }}</span> -->
      </h1>
      <label class="block">
        E-mail
        <!-- <input type="email" @input="email = $event.target.value" class="mt-1 w-full rounded-lg border px-3 py-2" /> -->
        <!-- <input type="email" @input="writeEmail($event)" class="mt-1 w-full rounded-lg border px-3 py-2" /> -->
        <input
          type="email"
          v-model.trim="email"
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
            class="absolute inset-y-0 right-0 flex items-center px-3 text-slate-400"
            @click="showPassword = !showPassword"
          >
            <i :class="showPassword ? 'bi bi-eye' : 'bi bi-eye-slash'"></i>
          </button>
        </div>
      </label>
      <!-- <button type="submit" class="w-full rounded-lg bg-brand py-2 font-semibold text-white"> -->
      <p v-if="error" class="text-sm text-red-500">{{ error }}</p>
      <button
        @click="login"
        :class="{ 'opacity-50': email === '' }"
        class="w-full rounded-lg bg-brand py-2 font-semibold text-white"
      >
        Intră
      </button>
    </form>
    <div v-else>
      <Ceas />
      <br />
      <button
        @click="isAuthenticate = false"
        class="w-full rounded-lg bg-brand py-2 font-semibold text-white"
      >
        Iesire
      </button>
    </div>
  </main>
</template>

<style scoped></style>
