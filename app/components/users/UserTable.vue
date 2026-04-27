<script setup lang="ts">
import { Trash2, Edit2, ChevronDown, ChevronLeft, ChevronRight, Search, SlidersHorizontal, X, Building2 } from 'lucide-vue-next'

interface User {
  id: string
  name: string
  email: string
  phone: string
  status: 'Customer' | 'Churned'
  tenant: string
  licenseUsed: number
  licenseTotal: number
  joinedAt: string
  avatar: string
}

interface Props {
  users: User[]
}

defineProps<Props>()
</script>

<template>
  <div>
    <!-- Table Header Actions (Desktop) -->
    <div class="hidden md:flex items-center justify-between gap-4 mb-6">
       <div class="flex items-center gap-2">
         <div class="flex items-center px-3 py-1.5 bg-white border border-slate-200 rounded-lg text-sm text-slate-600 font-medium cursor-pointer hover:bg-slate-50">
           All time <X class="w-3 h-3 ml-2 text-slate-400" />
         </div>
         <BaseButton variant="outline" size="sm" :icon="SlidersHorizontal">More filters</BaseButton>
       </div>
       <div class="w-64">
         <BaseInput placeholder="Search" />
       </div>
    </div>

    <!-- Table Container -->
    <div class="card overflow-hidden !p-0">
      <!-- Desktop Table -->
      <div class="hidden md:block overflow-x-auto no-scrollbar">
        <table class="w-full text-left border-collapse">
          <thead>
            <tr class="border-b border-slate-100 bg-slate-50/30">
              <th class="p-4 w-12 text-center">
                <BaseCheckbox />
              </th>
              <th class="p-4 text-xs font-medium text-slate-500 uppercase tracking-wider">
                <div class="flex items-center gap-1">
                   User Name <ChevronDown class="w-3.5 h-3.5" />
                </div>
              </th>
              <th class="p-4 text-xs font-medium text-slate-500 uppercase tracking-wider">Role</th>
              <th class="p-4 text-xs font-medium text-slate-500 uppercase tracking-wider">Tenant</th>
              <th class="p-4 text-xs font-medium text-slate-500 uppercase tracking-wider">Contact</th>
              <th class="p-4 text-xs font-medium text-slate-500 uppercase tracking-wider">License use</th>
              <th class="p-4"></th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-50">
            <tr v-for="user in users" :key="user.id" class="hover:bg-slate-50/50 transition-colors group">
              <td class="p-4 text-center">
                <BaseCheckbox />
              </td>
              <td class="p-4">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-full bg-slate-100 border border-slate-200 flex-shrink-0 overflow-hidden">
                    <img :src="user.avatar" class="w-full h-full object-cover" alt="" />
                  </div>
                  <div class="flex flex-col">
                    <span class="text-sm font-semibold text-slate-900 leading-none mb-1">{{ user.name }}</span>
                    <span class="text-xs text-slate-500">{{ user.email }}</span>
                  </div>
                </div>
              </td>
              <td class="p-4">
                <BaseBadge :variant="user.status === 'Customer' ? 'customer' : 'churned'">
                  {{ user.status }}
                </BaseBadge>
              </td>
              <td class="p-4">
                <span class="text-sm text-slate-600">{{ user.tenant }}</span>
              </td>
              <td class="p-4 text-sm text-slate-600">
                {{ user.phone }}
              </td>
              <td class="p-4">
                <UsersLicenseProgressBar :used="user.licenseUsed" :total="user.licenseTotal" />
              </td>
              <td class="p-4">
                <div class="flex items-center justify-end gap-1 opacity-0 group-hover:opacity-100 transition-opacity">
                  <button class="p-2 text-slate-400 hover:text-rose-600 transition-colors"><Trash2 class="w-4 h-4" /></button>
                  <button class="p-2 text-slate-400 hover:text-slate-600 transition-colors"><Edit2 class="w-4 h-4" /></button>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- Mobile List View -->
      <div class="md:hidden">
        <!-- Mobile Actions -->
        <div class="p-4 space-y-4 border-b border-slate-100">
          <div class="flex items-center gap-2 overflow-x-auto no-scrollbar">
             <BaseButton variant="outline" size="sm" :icon="SlidersHorizontal">Customize</BaseButton>
             <BaseButton variant="outline" size="sm">Export</BaseButton>
             <BaseButton variant="outline" size="sm">Import</BaseButton>
          </div>
          <BaseInput placeholder="Search" />
          <div class="flex items-center justify-between gap-4">
            <BaseButton variant="outline" class="flex-1" :icon="SlidersHorizontal">Edit filters</BaseButton>
          </div>
          <div class="flex items-center px-3 py-1 bg-primary/5 text-primary border border-primary/20 rounded-full text-xs font-medium w-fit">
            All time <X class="w-3 h-3 ml-2" />
          </div>
        </div>
        
        <!-- Mobile Table Header -->
        <div class="flex items-center justify-between px-4 py-3 bg-slate-50/50 border-b border-slate-100">
          <div class="flex items-center gap-3">
             <BaseCheckbox />
             <span class="text-[11px] font-semibold text-slate-500 uppercase tracking-wider">Company</span>
             <ChevronDown class="w-3 h-3 text-slate-400" />
          </div>
          <span class="text-[11px] font-semibold text-slate-500 uppercase tracking-wider">License use</span>
        </div>

        <!-- Mobile List Items -->
        <div class="divide-y divide-slate-50">
          <div v-for="user in users" :key="user.id" class="p-4 flex items-center justify-between gap-4">
            <div class="flex items-center gap-3 min-w-0">
              <BaseCheckbox />
              <div class="w-10 h-10 rounded-xl bg-secondary/10 flex items-center justify-center flex-shrink-0 text-secondary border border-secondary/10">
                <Building2 v-if="user.id === 'USR-001'" class="w-5 h-5" />
                <Building2 v-else-if="user.id === 'USR-002'" class="w-5 h-5" />
                <div v-else class="font-bold text-xs uppercase">{{ user.name.slice(0, 1) }}</div>
              </div>
              <div class="flex flex-col min-w-0">
                <span class="text-sm font-semibold text-slate-900 truncate leading-none mb-1">{{ user.tenant }}</span>
                <span class="text-xs text-slate-400 truncate">{{ user.email.split('@')[1] }}</span>
              </div>
            </div>
            <UsersLicenseProgressBar :used="user.licenseUsed" :total="user.licenseTotal" />
          </div>
        </div>
      </div>

      <!-- Pagination -->
      <div class="flex items-center justify-between p-4 border-t border-slate-100 bg-white">
        <BaseButton variant="outline" size="sm" :icon="ChevronLeft" class="md:px-4">Previous</BaseButton>
        <span class="text-sm text-slate-500 font-medium">Page 1 of 10</span>
        <BaseButton variant="outline" size="sm" :icon="ChevronRight" icon-position="right" class="md:px-4">Next</BaseButton>
      </div>
    </div>
  </div>
</template>

<style scoped>
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
</style>
