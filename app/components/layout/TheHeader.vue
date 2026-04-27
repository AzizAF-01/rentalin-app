<script setup lang="ts">
interface Props {
  title: string
}

defineProps<Props>()
</script>

<template>
  <header class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-8 pt-20 lg:pt-0">
    <h1 class="text-3xl font-semibold text-slate-950 tracking-tight">{{ title }}</h1>
    
    <div class="flex items-center gap-3">
      <slot name="actions" />
    </div>
  </header>
</template>
