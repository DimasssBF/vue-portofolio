<script setup>
import { portfolioData } from '../data/data';
</script>

<template>
  <section id="hero" class="min-h-screen flex items-center pt-16 overflow-hidden relative">
    <!-- Background Elements -->
    <div class="absolute top-0 left-0 w-full h-full bg-slate-50 -z-10"></div>
    <div class="absolute top-[-10%] right-[-5%] w-[500px] h-[500px] rounded-full bg-primary/20 blur-3xl -z-10"></div>
    <div class="absolute bottom-[-10%] left-[-10%] w-[600px] h-[600px] rounded-full bg-secondary/10 blur-3xl -z-10"></div>

    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 w-full py-12 md:py-0">
      <div class="flex flex-col-reverse md:flex-row items-center justify-between gap-12 lg:gap-20">
        <div class="flex-1 text-center md:text-left z-10">
          <div class="inline-block px-4 py-1.5 rounded-full bg-white shadow-sm border border-slate-100 text-sm text-slate-600 font-medium mb-6">
            ✨ Selamat Datang
          </div>
          <h1 class="text-5xl lg:text-7xl font-extrabold text-slate-900 tracking-tight mb-4 leading-tight">
            Halo, saya <br />
            <span class="text-transparent bg-clip-text bg-gradient-to-r from-primary to-secondary">
              {{ portfolioData.name }}
            </span>
          </h1>
          <h2 class="text-xl md:text-2xl text-slate-600 font-medium mb-8">
            {{ portfolioData.role }}
          </h2>
          <div class="flex flex-col sm:flex-row gap-4 justify-center md:justify-start">
            <a href="#projects" class="bg-primary hover:bg-slate-800 text-white px-8 py-3.5 rounded-full font-medium transition-all duration-300 shadow-xl shadow-primary/30 transform hover:-translate-y-1">Lihat Proyek</a>
            <a href="#contact" class="bg-white hover:bg-slate-50 text-slate-900 border border-slate-200 px-8 py-3.5 rounded-full font-medium transition-all duration-300 shadow-sm hover:shadow-md transform hover:-translate-y-1">Hubungi Saya</a>
          </div>
        </div>
        <div class="flex-1 flex justify-center md:justify-end z-10">
          <div class="relative w-64 h-64 md:w-80 md:h-80 lg:w-96 lg:h-96">
            <!-- Decorative circle -->
            <div class="absolute inset-0 bg-gradient-to-tr from-primary to-secondary rounded-full animate-spin-slow" style="animation-duration: 20s;"></div>
            <!-- Profile Image Container -->
            <div class="absolute inset-1 bg-white rounded-full overflow-hidden p-2">
              <img src="../assets/profile.jpg" alt="Foto Profil" class="w-full h-full object-cover rounded-full" 
                 onerror="this.onerror=null; this.src='https://ui-avatars.com/api/?name=Dimas+Ganteng&size=512&background=4f46e5&color=fff';" />
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
