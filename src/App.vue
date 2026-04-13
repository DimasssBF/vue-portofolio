<script setup>
import Navbar from './components/Navbar.vue';
import Hero from './components/Hero.vue';
import About from './components/About.vue';
import Projects from './components/Projects.vue';
import Contact from './components/Contact.vue';
</script>

<template>
  <div class="antialiased selection:bg-primary selection:text-white relative">
    <Navbar />
    
    <main>
      <Hero />
      <About />
      <Projects />
      <Contact />
    </main>

    <footer class="bg-slate-900 text-slate-400 py-8 text-center text-sm">
      <p>&copy; {{ new Date().getFullYear() }} Dimas Ganteng. All rights reserved.</p>
      <p class="mt-2 text-slate-500">Built with Vue.js & Tailwind CSS.</p>
    </footer>
  </div>
</template>

<style>
/* Make ensure html smooth scrolling is applied safely on components level */
html {
  scroll-behavior: smooth;
}
</style>
