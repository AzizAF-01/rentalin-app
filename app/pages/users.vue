<script setup lang="ts">
import { FileUp, FileDown, Plus } from 'lucide-vue-next'

// Import dummy data
import usersData from '~/data/dummy/users.json'

// Reactive state
const users = ref(usersData)
</script>

<template>
  <div>
    <LayoutTheHeader title="Manajemen User">
      <template #actions>
        <BaseButton variant="outline" :icon="FileDown" class="hidden md:flex">Export</BaseButton>
        <BaseButton variant="outline" :icon="FileUp" class="hidden md:flex">Import</BaseButton>
        <BaseButton variant="primary" :icon="Plus" class="hidden md:flex">Add User</BaseButton>
      </template>
    </LayoutTheHeader>

    <!-- User Table -->
    <UsersUserTable :users="users" />
  </div>
</template>
