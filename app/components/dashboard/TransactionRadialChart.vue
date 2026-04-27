<script setup lang="ts">
interface Props {
  total: number
}

defineProps<Props>()
</script>

<template>
  <div class="card h-full !p-0 border-none shadow-none bg-transparent flex flex-col">
    <div class="flex-1 flex items-center justify-center py-8 relative">
      <!-- Radial Chart SVG -->
      <svg viewBox="0 0 120 120" class="w-64 h-64 -rotate-90">
        <!-- Background Tracks (Gray Circles) -->
        <circle cx="60" cy="60" r="50" fill="none" stroke="#F1F5F9" stroke-width="7" />
        <circle cx="60" cy="60" r="42" fill="none" stroke="#F1F5F9" stroke-width="7" />
        <circle cx="60" cy="60" r="34" fill="none" stroke="#F1F5F9" stroke-width="7" />

        <!-- Progress Rings - outer to inner, dark to light orange -->
        <!-- Outer ring: approx 80% -->
        <circle
          cx="60" cy="60" r="50"
          fill="none"
          stroke="#E8461A"
          stroke-width="7"
          stroke-dasharray="251.2 314"
          stroke-linecap="round"
          class="transition-all duration-1000 ease-out"
        />
        <!-- Middle ring: approx 65% -->
        <circle
          cx="60" cy="60" r="42"
          fill="none"
          stroke="#F07050"
          stroke-width="7"
          stroke-dasharray="155 238.8"
          stroke-linecap="round"
          class="transition-all duration-1000 ease-out delay-100"
        />
        <!-- Inner ring: approx 45% -->
        <circle
          cx="60" cy="60" r="34"
          fill="none"
          stroke="#F5A898"
          stroke-width="7"
          stroke-dasharray="74 163.4"
          stroke-linecap="round"
          class="transition-all duration-1000 ease-out delay-200"
        />
      </svg>

      <!-- Center Text -->
      <div class="absolute inset-0 flex items-center justify-center">
        <span class="text-3xl font-bold text-slate-900 drop-shadow-sm">{{ total }}</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* Ensure smooth drawing animations */
svg circle {
  transform-origin: center;
}
</style>
