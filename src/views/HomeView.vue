<template>
  <div class="min-h-screen bg-[#0f172a] text-white p-4 md:p-8 flex items-center justify-center font-sans overflow-hidden selection:bg-indigo-500/30 selection:text-indigo-200">
    
    <!-- Main Grid Layout -->
    <div class="max-w-6xl w-full grid grid-cols-1 md:grid-cols-4 md:grid-rows-3 gap-4 h-auto md:h-[650px]">
      
      <!-- Hero Section -->
      <div class="group relative bg-slate-800/50 hover:bg-slate-800 transition-all duration-300 rounded-3xl p-8 border border-slate-700/50 md:col-span-2 md:row-span-2 flex flex-col justify-between overflow-hidden shadow-2xl shadow-black/20">
        <div class="z-10">
          <div class="inline-flex items-center gap-2 px-3 py-1 bg-emerald-500/10 text-emerald-400 rounded-full text-xs font-semibold mb-6 border border-emerald-500/20 backdrop-blur-md">
            <span class="relative flex h-2 w-2">
              <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
              <span class="relative inline-flex rounded-full h-2 w-2 bg-emerald-500"></span>
            </span>
            Open to Work
          </div>
          <h1 class="text-4xl md:text-5xl font-bold mb-4 leading-tight tracking-tight">
            Olá, sou <span class="text-transparent bg-clip-text bg-gradient-to-r from-indigo-400 to-cyan-400">Carlos</span>.
          </h1>
          <p class="text-slate-400 text-lg leading-relaxed max-w-md font-light">
            Engenheiro de Software Full Stack. Especialista em construir arquiteturas robustas com <strong class="text-slate-100 font-medium">Java & .NET</strong> e interfaces modernas com <strong class="text-slate-100 font-medium">Vue.js</strong>.
          </p>
        </div>
        
        <div class="flex flex-wrap gap-4 mt-6 z-10">
           <a href="https://github.com/carlosebw?tab=repositories" target="_blank" rel="noopener" class="px-6 py-3 bg-indigo-600 hover:bg-indigo-500 text-white rounded-xl font-medium transition-all hover:shadow-lg hover:shadow-indigo-500/25 hover:-translate-y-0.5 flex items-center gap-2 group/btn cursor-pointer">
            Ver Projetos 
            <ArrowRight class="w-4 h-4 group-hover/btn:translate-x-1 transition-transform" />
          </a>
          <button class="px-6 py-3 bg-slate-700/30 hover:bg-slate-700/50 text-slate-200 hover:text-white rounded-xl font-medium transition-all border border-slate-600/50 hover:border-slate-500 flex items-center gap-2 cursor-not-allowed opacity-70" title="Em breve">
            <Download class="w-4 h-4" />
            Baixar CV
          </button>
        </div>

        <!-- Ambient Background Effect -->
        <div class="absolute -bottom-24 -right-20 w-80 h-80 bg-indigo-600/20 rounded-full blur-[100px] group-hover:bg-indigo-600/30 transition-all duration-500"></div>
      </div>

      <!-- Tech Stack Marquee -->
      <div class="bg-slate-900/50 hover:bg-slate-900 transition-all duration-300 rounded-3xl p-6 border border-slate-800 flex flex-col items-center justify-center relative overflow-hidden group md:col-span-1 md:row-span-2">
        <div class="absolute top-0 left-0 right-0 h-24 bg-gradient-to-b from-slate-900 via-slate-900/90 to-transparent z-10 pointer-events-none"></div>
        <div class="absolute bottom-0 left-0 right-0 h-24 bg-gradient-to-t from-slate-900 via-slate-900/90 to-transparent z-10 pointer-events-none"></div>

        <h3 class="absolute top-6 z-20 text-xs font-bold text-slate-500 uppercase tracking-widest bg-slate-800/80 px-3 py-1 rounded-full backdrop-blur-sm border border-slate-700/50">
          Tech Stack
        </h3>
        
        <div class="flex flex-col gap-3 w-full animate-infinite-scroll py-4">
           <!-- Stack Items -->
           <TechItem name="Java" icon="coffee" color="text-orange-400" border="border-orange-500/20" bg="bg-orange-500/5" />
           <TechItem name="Spring Boot" icon="leaf" color="text-green-400" border="border-green-500/20" bg="bg-green-500/5" />
           <TechItem name=".NET Core" icon="box" color="text-purple-400" border="border-purple-500/20" bg="bg-purple-500/5" />
           <TechItem name="AWS" icon="cloud" color="text-yellow-400" border="border-yellow-500/20" bg="bg-yellow-500/5" />
           <TechItem name="PostgreSQL" icon="database" color="text-blue-300" border="border-blue-400/20" bg="bg-blue-400/5" />
           <TechItem name="Vue.js" icon="layout" color="text-emerald-400" border="border-emerald-500/20" bg="bg-emerald-500/5" />
           <TechItem name="TypeScript" icon="code" color="text-blue-400" border="border-blue-500/20" bg="bg-blue-500/5" />
           <TechItem name="Docker" icon="container" color="text-sky-400" border="border-sky-500/20" bg="bg-sky-500/5" />
           
           <!-- Loop Duplicates -->
           <TechItem name="Java" icon="coffee" color="text-orange-400" border="border-orange-500/20" bg="bg-orange-500/5" />
           <TechItem name="Spring Boot" icon="leaf" color="text-green-400" border="border-green-500/20" bg="bg-green-500/5" />
           <TechItem name=".NET Core" icon="box" color="text-purple-400" border="border-purple-500/20" bg="bg-purple-500/5" />
        </div>
      </div>

      <!-- Cloud/DevOps Highlight -->
      <div class="bg-slate-800/30 hover:bg-slate-800 transition-all duration-300 rounded-3xl p-6 border border-slate-700/30 flex flex-col justify-center items-center group relative overflow-hidden cursor-default">
        <div class="absolute inset-0 bg-[url('https://grainy-gradients.vercel.app/noise.svg')] opacity-20"></div>
        <div class="z-10 text-center flex flex-col items-center gap-3">
          <div class="p-4 rounded-2xl bg-slate-700/30 group-hover:bg-sky-500/20 transition-colors duration-500">
            <CloudCog class="w-8 h-8 text-sky-300 group-hover:text-sky-200 transition-colors" />
          </div>
          <div>
            <span class="text-slate-200 font-semibold block">Cloud & DevOps</span>
            <p class="text-[10px] text-slate-500 uppercase tracking-wider mt-1 font-medium">AWS • Docker • CI/CD</p>
          </div>
        </div>
      </div>

      <!-- LinkedIn Link -->
      <a href="https://www.linkedin.com/in/carlosebwz/" target="_blank" rel="noopener" class="bg-blue-600/5 hover:bg-blue-600/10 transition-all duration-300 rounded-3xl p-6 border border-blue-500/10 hover:border-blue-500/30 flex flex-col justify-center items-center cursor-pointer group text-decoration-none">
        <div class="p-4 rounded-2xl bg-blue-500/10 group-hover:scale-110 transition-transform duration-300 mb-3 group-hover:bg-blue-500/20">
          <Linkedin class="w-8 h-8 text-blue-400 group-hover:text-blue-300" />
        </div>
        <span class="text-blue-200/80 font-medium text-sm group-hover:text-blue-200">Conectar</span>
      </a>

      <!-- Location Info -->
      <div class="bg-slate-800/30 hover:bg-slate-800/50 transition-all duration-300 rounded-3xl p-6 border border-slate-700/30 md:col-span-2 flex items-center justify-between group cursor-default">
         <div class="flex items-center gap-4">
           <div class="h-12 w-12 rounded-2xl bg-slate-700/30 flex items-center justify-center text-slate-300 group-hover:text-emerald-400 transition-colors border border-slate-600/30">
             <MapPin class="w-6 h-6" />
           </div>
           <div>
             <p class="text-slate-500 text-xs uppercase tracking-wider font-bold mb-0.5">Baseado em</p>
             <p class="text-lg font-semibold text-slate-200">Brasil, RS</p>
           </div>
         </div>
         <div class="text-right hidden sm:block">
           <p class="text-xs text-slate-500 uppercase tracking-wider font-bold mb-0.5">Disponibilidade</p>
           <div class="flex items-center justify-end gap-2 text-emerald-400 font-medium text-sm">
             <span class="relative flex h-1.5 w-1.5">
               <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
               <span class="relative inline-flex rounded-full h-1.5 w-1.5 bg-emerald-500"></span>
             </span>
             Remoto / Híbrido <span class="text-slate-500 text-xs font-normal">(Região)</span>
           </div>
         </div>
      </div>

      <!-- GitHub Link -->
      <a href="https://github.com/carlosebw" target="_blank" rel="noopener" class="bg-gradient-to-br from-violet-600/90 to-indigo-600/90 hover:from-violet-500 hover:to-indigo-500 transition-all duration-300 rounded-3xl p-6 md:col-span-2 flex items-center justify-between cursor-pointer group shadow-lg shadow-indigo-500/20 relative overflow-hidden text-decoration-none">
        <div class="absolute right-0 top-0 p-32 bg-white/5 rounded-full blur-3xl -mr-16 -mt-16 pointer-events-none"></div>
        
        <div class="relative z-10">
           <h3 class="text-2xl font-bold text-white flex items-center gap-2">
             <Github class="w-6 h-6" /> GitHub
           </h3>
           <p class="text-indigo-100 text-sm mt-1 font-medium opacity-90">@carlosebw</p>
        </div>
        
        <div class="relative z-10 bg-white/10 p-3 rounded-full group-hover:rotate-45 transition-transform duration-300 backdrop-blur-md border border-white/10">
          <ArrowUpRight class="w-6 h-6 text-white" />
        </div>
      </a>

    </div>
  </div>
</template>

<script setup lang="ts">
import { h } from 'vue'
import { 
  ArrowRight, 
  Download, 
  Linkedin, 
  MapPin, 
  Github, 
  ArrowUpRight, 
  CloudCog, 
  Coffee, 
  Leaf, 
  Box, 
  Cloud, 
  Database, 
  Layout, 
  Code, 
  Container 
} from 'lucide-vue-next'

const icons = {
  coffee: Coffee,
  leaf: Leaf,
  box: Box,
  cloud: Cloud,
  database: Database,
  layout: Layout,
  code: Code,
  container: Container
}

const TechItem = (props: { name: string, icon: keyof typeof icons, color: string, border: string, bg: string }) => {
  const IconComponent = icons[props.icon]
  
  return h('div', { 
    class: `flex items-center gap-3 p-3 rounded-xl border ${props.border} ${props.bg} backdrop-blur-sm transition-all hover:translate-x-1 cursor-default group/item w-full`
  }, [
    h('div', { class: `p-2 rounded-lg bg-slate-900/50 ${props.color}` }, [
      h(IconComponent, { size: 18, strokeWidth: 2 })
    ]),
    h('span', { class: 'font-medium text-slate-300 text-sm group-hover/item:text-slate-100' }, props.name)
  ])
}
</script>

<style scoped>
@keyframes infinite-scroll {
  0% { transform: translateY(0); }
  100% { transform: translateY(-50%); }
}

.animate-infinite-scroll {
  animation: infinite-scroll 40s linear infinite;
}

.animate-infinite-scroll:hover {
  animation-play-state: paused;
}
</style>
