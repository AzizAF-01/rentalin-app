<script setup lang="ts">
interface Props {
  used: number
  total: number
}

const props = defineProps<Props>()
const percentage = computed(() => (props.used / props.total) * 100)
</script>

<template>
  <div class="flex items-center gap-3 w-full max-w-[120px]">
    <div class="flex-1 h-2 bg-slate-100 rounded-full overflow-hidden">
      <div 
        class="h-full bg-primary rounded-full transition-all duration-500"
        :style="{ width: `${percentage}%` }"
      ></div>
    </div>
  </div>
</template>
