<script setup lang="ts">
interface Props {
  variant?: 'customer' | 'churned' | 'success'
}

withDefaults(defineProps<Props>(), {
  variant: 'customer'
})
</script>

<template>
  <span
    class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium border"
    :class="[
      variant === 'customer' ? 'bg-status-customer-bg text-status-customer-text border-status-customer-text/10' : '',
      variant === 'churned' ? 'bg-status-churned-bg text-status-churned-text border-status-churned-text/10' : '',
      variant === 'success' ? 'bg-status-success-bg text-status-success-text border-status-success-text/10' : '',
    ]"
  >
    <span class="w-1.5 h-1.5 rounded-full mr-1.5" 
      :class="[
        variant === 'customer' ? 'bg-status-customer-text' : '',
        variant === 'churned' ? 'bg-status-churned-text' : '',
        variant === 'success' ? 'bg-status-success-text' : '',
      ]"
    ></span>
    <slot />
  </span>
</template>
