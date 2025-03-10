<script setup>
import { Link } from '@inertiajs/vue3'
import Header from "./Header.vue"
</script>

<template>
  <main>
    <header>
     <Header />
    </header>
    <article>
      <slot />
    </article>
    <footer>
        <h1>This is Footer Sectin</h1>
    </footer>
  </main>
</template>
