<script setup lang="ts">
interface Props {
  modelValue?: boolean
}

defineProps<Props>()
defineEmits(['update:modelValue'])
</script>

<template>
  <input
    type="checkbox"
    :checked="modelValue"
    @change="$emit('update:modelValue', ($event.target as HTMLInputElement).checked)"
    class="w-4 h-4 text-primary bg-white border-slate-300 rounded focus:ring-primary focus:ring-2 accent-primary cursor-pointer transition-all"
  >
</template>
