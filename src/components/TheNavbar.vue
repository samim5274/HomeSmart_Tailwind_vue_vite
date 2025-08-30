<template>
  <div class="max-w-screen mx-auto text-neutral-900 dark:text-neutral-200 bg-white dark:bg-neutral-800">
    <nav class="p-4 bg-amber-400">
      <div class="container mx-auto flex items-center justify-between">
        <!-- Logo -->
        <a
          href="/"
          aria-label="Go to home page"
          class="focus:outline-none focus-visible:ring-4 ring-neutral-900 rounded-sm ring-offset-4 ring-offset-amber-400 lg:absolute lg:left-1/2 lg:-translate-x-1/2 lg:top-9 hover:opacity-75 transition-opacity">
          <img src="/img/logo/logo.svg" width="200" alt="Smart Logo" class="w-48 md:w-64">
        </a>

        <!-- Menu button -->
        <button
          id="menu"
          ref="menuBtn"
          class="lg:hidden focus:outline-none focus-visible:ring-4 ring-neutral-900 rounded-sm ring-offset-4 ring-offset-amber-400 text-neutral-900 hover:text-neutral-600 transition-colors"
          :aria-expanded="isOpen.toString()"
          aria-label="Open Menu"
          @click="toggleMenu">
          <i class="fa-solid fa-bars text-2xl"></i>
        </button>

        <!-- Menu items -->
        <div
          ref="menuBar"
          role="menubar"
          class="absolute right-0 left-0 top-16 bg-amber-400 shadow-xl text-center p-6 text-lg text-neutral-900 flex-col gap-4 items-center z-40
                 lg:flex lg:flex-row lg:static lg:shadow-none lg:justify-between lg:w-full"
          :class="{ 'hidden': !isOpen, 'flex': isOpen }"
        >
          <a role="menuitem" class="focus:outline-none focus-visible:ring-4 ring-neutral-900 rounded-sm ring-offset-4 ring-offset-amber-400 text-neutral-900 hover:text-neutral-600 transition-colors py-1 px-6 dark:text-neutral-900" href="/">Home</a>

          <a role="menuitem" class="focus:outline-none focus-visible:ring-4 ring-neutral-900 rounded-sm ring-offset-4 ring-offset-amber-400 text-neutral-900 hover:text-neutral-600 transition-colors py-1 px-6 dark:text-neutral-900 lg:mr-auto" href="/">About</a>

          <a role="menuitem" class="focus:outline-none focus-visible:ring-4 ring-neutral-900 rounded-sm ring-offset-4 ring-offset-amber-400 text-neutral-900 hover:text-neutral-600 transition-colors py-1 px-6 dark:text-neutral-900" href="/">Profile</a>

          <a role="menuitem" class="focus:outline-none focus-visible:ring-4 ring-neutral-900 rounded-sm ring-offset-4 ring-offset-amber-400 text-neutral-900 hover:text-neutral-600 transition-colors py-1 px-6 dark:text-neutral-900" href="/">Contact</a>

          <a role="menuitem"
             class="focus:outline-none focus-visible:ring-4 ring-neutral-900 rounded-md shadow-xl hover:shadow-none transition-shadow duration-300 ring-offset-4 ring-offset-amber-400 py-2 px-6 text-white bg-teal-900"
             href="/">Sign Up</a>
        </div>
      </div>
    </nav>
  </div>
</template>

<script setup>
import { ref } from "vue";

const isOpen = ref(false);

function toggleMenu() {
  isOpen.value = !isOpen.value;
}
</script>
