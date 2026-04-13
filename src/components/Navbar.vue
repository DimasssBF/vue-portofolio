<script setup>
import { portfolioData } from '../data/data';
</script>

<template>
  <header class="fixed top-0 left-0 right-0 z-50 glass">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16">
        <div class="flex-shrink-0">
          <a href="#hero" class="font-bold text-xl text-primary tracking-tight">{{ portfolioData.name.split(' ')[0] }}<span class="text-slate-900">.</span></a>
        </div>
        <div class="hidden md:block">
          <div class="ml-10 flex items-baseline space-x-8">
            <a href="#about" class="hover:text-primary transition-colors text-sm font-medium">About</a>
            <a href="#projects" class="hover:text-primary transition-colors text-sm font-medium">Projects</a>
            <a href="#contact" class="hover:text-primary transition-colors text-sm font-medium">Contact</a>
          </div>
        </div>
      </div>
    </div>
  </header>
</template>
