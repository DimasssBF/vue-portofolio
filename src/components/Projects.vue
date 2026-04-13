<script setup>
import { portfolioData } from '../data/data';
</script>

<template>
  <section id="projects" class="py-24 bg-slate-50">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Proyek Saya</h2>
        <div class="w-16 h-1 bg-primary mx-auto rounded-full mb-6"></div>
        <p class="text-slate-600 max-w-2xl mx-auto">Beberapa hasil karya terbaik yang pernah saya buat dengan dedikasi tinggi terhadap desain dan fungsionalitas.</p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div v-for="project in portfolioData.projects" :key="project.id" class="bg-white rounded-2xl overflow-hidden shadow-sm hover:shadow-xl border border-slate-100 transition-all duration-300 transform hover:-translate-y-2 flex flex-col h-full group">
          <div class="relative overflow-hidden h-56">
            <img :src="project.image" :alt="project.title" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500" />
            <div class="absolute inset-0 bg-gradient-to-t from-slate-900/80 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex items-end p-6">
               <span class="text-white font-medium">Lihat Detail &rarr;</span>
            </div>
          </div>
          <div class="p-6 flex-grow flex flex-col">
            <h3 class="text-xl font-bold text-slate-900 mb-2">{{ project.title }}</h3>
            <p class="text-slate-600 mb-6 flex-grow text-sm leading-relaxed">{{ project.description }}</p>
            <div class="flex flex-wrap gap-2 mt-auto">
              <span v-for="tag in project.tags" :key="tag" class="px-3 py-1 bg-indigo-50 text-primary text-xs font-semibold rounded-full border border-indigo-100">
                {{ tag }}
              </span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
