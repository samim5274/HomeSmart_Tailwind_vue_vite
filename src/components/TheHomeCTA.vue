<template>
  <section aria-labelledby="home" class="relative overflow-hidden">
    <div class="flex flex-wrap-reverse gap-8 justify-center">
      <!-- Text Content -->
      <div class="flex flex-col items-start lg:justify-center gap-6">
        
        <div class="flex flex-col items-start gap-2">
          <h2 id="home" class="text-4xl font-bold">Relax, You're home!</h2>
          <p class="max-w-md text-base">
            All ipsum dolor sit, amet consectetur adipisicing elit. Accusantium hic odit et quo quasi error.
          </p>
        </div>

        <!-- Button -->
        <a href="#"
           class="py-2 px-6 dark:text-neutral-900 bg-amber-400 shadow-xl 
                  hover:shadow-none transition-shadow focus:outline-none 
                  focus-visible:ring-4 rounded-md ring-offset-4 
                  ring-offset-white dark:ring-amber-400 
                  dark:ring-offset-neutral-800 flex gap-2">
          Download the App
        </a>
      </div>

      <!-- Image -->
      <img src="/img/table.png" alt="Table" />
    </div>

    <!-- Decoration Circle -->
    <div class="absolute -bottom-6 -right-32 -z-10 aspect-square 
                border-8 border-amber-400 rounded-full 
                md:w-64 lg:w-96 xl:w-[32rem]"></div>

    <!-- Decoration Background Block -->
    <div class="bg-teal-900 h-24 lg:h-48 -mx-8 mt-12 
            lg:mt-0 lg:absolute lg:w-screen -bottom-8 -z-10"></div>

  </section>
</template>

<script setup>

</script>

<style scoped>

</style>
