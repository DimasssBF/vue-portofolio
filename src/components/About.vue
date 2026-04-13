<script setup>
import { portfolioData } from '../data/data';
</script>

<template>
  <section id="about" class="py-24 bg-white relative">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Tentang Saya</h2>
        <div class="w-16 h-1 bg-primary mx-auto rounded-full"></div>
      </div>
      <div class="bg-slate-50 rounded-3xl p-8 md:p-12 shadow-sm border border-slate-100 flex flex-col md:flex-row items-center gap-10">
        <div class="md:w-1/3 flex justify-center">
           <div class="relative">
             <div class="w-32 h-32 md:w-48 md:h-48 bg-white rounded-2xl flex items-center justify-center shadow-xl text-primary rotate-3 transition-transform hover:rotate-6">
                <svg class="w-16 h-16 md:w-24 md:h-24" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"></path></svg>
             </div>
             <div class="w-32 h-32 md:w-48 md:h-48 bg-slate-200 rounded-2xl absolute inset-0 -z-10 -rotate-6"></div>
           </div>
        </div>
        <div class="md:w-2/3 text-center md:text-left">
          <p class="text-lg text-slate-600 leading-relaxed font-light">
            {{ portfolioData.bio }}
          </p>
        </div>
      </div>
    </div>
  </section>
</template>
