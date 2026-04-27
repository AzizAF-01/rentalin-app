<script setup lang="ts">
import { Info } from 'lucide-vue-next'

interface Props {
  title: string
  value: string | number
  showInfo?: boolean
}

withDefaults(defineProps<Props>(), {
  showInfo: false
})
</script>

<template>
  <div class="card flex flex-col justify-between group hover:border-primary/20 transition-all duration-300 h-full">
    <div class="flex items-start justify-between mb-2">
      <span class="text-[15px] font-semibold text-slate-900">{{ title }}</span>
      <button v-if="showInfo" class="text-primary hover:text-primary/80 transition-colors">
        <Info class="w-4 h-4" />
      </button>
    </div>
    
    <div class="mt-2">
      <span class="text-4xl font-bold text-slate-950">{{ value }}</span>
    </div>
  </div>
</template>
