<script setup lang="ts">
interface Props {
  variant?: 'primary' | 'outline' | 'ghost'
  size?: 'sm' | 'md' | 'lg'
  icon?: any
  iconPosition?: 'left' | 'right'
}

withDefaults(defineProps<Props>(), {
  variant: 'primary',
  size: 'md',
  iconPosition: 'left'
})
</script>

<template>
  <button
    class="inline-flex items-center justify-center gap-2 font-medium transition-all duration-200 rounded-lg active:scale-95 disabled:opacity-50 disabled:pointer-events-none"
    :class="[
      variant === 'primary' ? 'bg-primary text-white hover:bg-primary/90 shadow-sm' : '',
      variant === 'outline' ? 'bg-white text-slate-700 border border-slate-200 hover:bg-slate-50' : '',
      variant === 'ghost' ? 'bg-transparent text-slate-600 hover:bg-slate-100' : '',
      size === 'sm' ? 'px-3 py-1.5 text-xs' : '',
      size === 'md' ? 'px-4 py-2 text-sm' : '',
      size === 'lg' ? 'px-5 py-2.5 text-base' : '',
    ]"
  >
    <component :is="icon" v-if="icon && iconPosition === 'left'" class="w-4 h-4" />
    <slot />
    <component :is="icon" v-if="icon && iconPosition === 'right'" class="w-4 h-4" />
  </button>
</template>
