<template>
    <section aria-labelledby="contact" class="container mx-auto px-8 overflow-hidden">
        <div class="flex flex-wrap justify-center gap-12 md:gap-6 lg:gap-20">
            
            <div class="md:flax-1 md:max-w-sm relative">
                <img src="/img/lamp.png" alt="lamp" class="mx-auto">

                <a href="#" class="
                py-2 
                px-6 
                dark:text-neutral-900 
                bg-amber-400 
                shadow-xl 
                hover:shadow-none 
                transistion-shadow 
                focus:outline-none 
                focus-visible:ring-4 
                rounded-md 
                ring-offset-4 
                ring-offset-white
                dark:ring-amber-400 
                dark:ring-offset-neutral-800
                w-max
                mx-auto 
                mt-12
                md:mb-12
                flex 
                gap-2">
                    <i class="fa-solid fa-download"></i><span>Download the App</span>
                </a>

                <img src="/img/app.svg" alt="App" width="240" class="hidden md:block drop-shadow-xl absolute left-1/2 -translate-x-1/2 max-w-16">
            </div>

            <form action="" 
                class="relative border-8 border-neutral-900 p-6 rounded-lg grid gap-8 
                        md:flex-1 md:max-w-lg my-4 md:my-12 lg:my-16 bg-white dark:bg-neutral-800 w-full">

                <h2 id="contact" class="text-3xl font-bold">Let's Connect</h2>

                <div class="relative">
                    <input type="text" id="name"
                        class="peer form-input w-full border-4 border-amber-400 rounded-md 
                                dark:focus:ring-2 focus:ring-amber-400 focus:ring-offset-2 
                                focus:outline-none dark:bg-amber-400 dark:text-neutral-900 
                                placeholder-transparent"
                        placeholder="Your name">
                    <label for="name"
                        class="text-neutral-500 text-sm font-bold uppercase absolute 
                                -translate-y-1/2 transition-all
                                peer-placeholder-shown:left-4 peer-placeholder-shown:top-1/2 
                                peer-placeholder-shown:text-neutral-900 
                                peer-focus:-top-4 peer-focus:left-2 
                                peer-focus:text-neutral-600 dark:peer-focus:text-neutral-300">
                        Your Name
                    </label>
                </div>

                <div class="relative">
                    <input type="email" id="email"
                        class="peer form-input w-full border-4 border-amber-400 rounded-md 
                                dark:focus:ring-2 focus:ring-amber-400 focus:ring-offset-2 
                                focus:outline-none dark:bg-amber-400 dark:text-neutral-900 
                                placeholder-transparent"
                        placeholder="Your email">
                    <label for="email"
                        class="text-neutral-500 text-sm font-bold uppercase absolute 
                                -translate-y-1/2 transition-all
                                peer-placeholder-shown:left-4 peer-placeholder-shown:top-1/2 
                                peer-placeholder-shown:text-neutral-900 
                                peer-focus:-top-4 peer-focus:left-2 
                                peer-focus:text-neutral-600 dark:peer-focus:text-neutral-300">
                        Your Email
                    </label>
                </div>

                <div class="relative">
                    <textarea name="content" id="content" cols="20" rows="5"
                            class="peer form-textarea resize-none w-full border-4 border-amber-400 
                                    rounded-md dark:focus:ring-2 focus:ring-amber-400 focus:ring-offset-2 
                                    focus:outline-none dark:bg-amber-400 dark:text-neutral-900 
                                    placeholder-transparent"
                            placeholder="How can we help?"></textarea>
                    <label for="content"
                        class="text-neutral-500 text-sm font-bold uppercase absolute 
                                -translate-y-1/2 transition-all
                                peer-placeholder-shown:left-4 peer-placeholder-shown:top-6 
                                peer-placeholder-shown:text-neutral-900 
                                peer-focus:-top-4 peer-focus:left-2 
                                peer-focus:text-neutral-600 dark:peer-focus:text-neutral-300">
                        How can we help?
                    </label>
                </div>
            </form>

        </div>
    </section>
</template>

<script>

</script>

<style>

</style>