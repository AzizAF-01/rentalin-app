<script setup lang="ts">
import { MoreVertical } from 'lucide-vue-next'

interface Dataset {
  year: number
  color: string
  data: number[]
}

interface Props {
  labels: string[]
  datasets: Dataset[]
}

const props = defineProps<Props>()

// Simple SVG Line Chart Logic
const height = 200
const width = 800
const padding = 20

const maxValue = computed(() => {
  return Math.max(...props.datasets.flatMap(d => d.data)) * 1.2
})

const getPoints = (data: number[]) => {
  return data.map((val, i) => {
    const x = (i / (data.length - 1)) * (width - padding * 2) + padding
    const y = height - ((val / maxValue.value) * (height - padding * 2) + padding)
    return `${x},${y}`
  }).join(' ')
}
</script>

<template>
  <div class="card h-full !p-0 overflow-hidden border-none shadow-none bg-transparent">
    <!-- SVG Chart Area -->
    <div class="relative w-full overflow-x-auto pb-4 no-scrollbar">
      <svg :viewBox="`0 0 ${width} ${height}`" class="w-full h-auto min-w-[600px]">
        <!-- Grid Lines -->
        <line v-for="i in 5" :key="i" 
          x1="20" :y1="(i-1) * (height/4)" 
          :x2="width-20" :y2="(i-1) * (height/4)" 
          stroke="#F1F5F9" stroke-width="1" 
        />
        
        <!-- Lines -->
        <polyline
          v-for="ds in datasets"
          :key="ds.year"
          fill="none"
          :stroke="ds.color"
          stroke-width="2.5"
          stroke-linecap="round"
          stroke-linejoin="round"
          :points="getPoints(ds.data)"
          class="drop-shadow-sm"
        />
      </svg>
      
      <!-- X-Axis Labels -->
      <div class="flex justify-between px-5 mt-4 min-w-[600px]">
        <span v-for="label in labels" :key="label" class="text-xs text-slate-400 uppercase tracking-tighter">{{ label }}</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.scrollbar-hide::-webkit-scrollbar {
  display: none;
}
</style>
