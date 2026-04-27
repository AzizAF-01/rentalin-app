<script setup lang="ts">
import { Search } from 'lucide-vue-next'

interface Props {
  modelValue?: string
  placeholder?: string
  icon?: any
}

defineProps<Props>()
defineEmits(['update:modelValue'])
</script>

<template>
  <div class="relative w-full max-w-md">
    <div class="absolute inset-y-0 left-0 flex items-center pl-3 pointer-events-none text-slate-400">
      <component :is="icon || Search" class="w-4 h-4" />
    </div>
    <input
      type="text"
      :value="modelValue"
      @input="$emit('update:modelValue', ($event.target as HTMLInputElement).value)"
      :placeholder="placeholder"
      class="block w-full pl-10 pr-4 py-2 text-sm text-slate-900 border border-slate-200 rounded-xl bg-white focus:ring-primary focus:border-primary placeholder-slate-400 transition-all outline-none"
    >
  </div>
</template>
