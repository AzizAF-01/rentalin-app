<script setup lang="ts">
import { Calendar, Filter, MoreVertical } from 'lucide-vue-next'

// Import dummy data
import statsData from '~/data/dummy/stats.json'
import usersData from '~/data/dummy/users.json'
import activityData from '~/data/dummy/activity.json'

// Reactive state
const stats = ref(statsData)
const users = ref(usersData)
const activity = ref(activityData)

const timeRanges = ['12 months', '30 days', '7 days', '24 hours']
const activeRange = ref('12 months')
</script>

<template>
  <div>
    <!-- Page Header (Title Only for Desktop, Actions handled below) -->
    <header class="mb-8 pt-20 lg:pt-0">
      <h1 class="text-3xl font-semibold text-slate-950 tracking-tight">Dashboard</h1>
    </header>

    <!-- Controls Row (Filters + Actions) -->
    <div class="flex items-center justify-between gap-3 mb-8">
      <!-- Time Range Toggle (Grouped Style) -->
      <div class="flex items-center bg-white border border-slate-200 rounded-lg shadow-sm overflow-hidden">
        <button 
          v-for="(range, index) in timeRanges" 
          :key="range"
          @click="activeRange = range"
          class="px-4 py-2 text-[13px] md:text-sm font-medium transition-all"
          :class="[
            activeRange === range ? 'bg-slate-50 text-slate-900 font-semibold' : 'text-slate-500 hover:text-slate-700',
            index !== timeRanges.length - 1 ? 'border-r border-slate-200' : ''
          ]"
        >
          <!-- Mobile Label -->
          <span class="md:hidden">{{ range.replace(' months', 'm').replace(' days', 'd').replace(' hours', 'h') }}</span>
          <!-- Desktop Label -->
          <span class="hidden md:inline">{{ range }}</span>
        </button>
      </div>
      
      <!-- Actions -->
      <div class="flex items-center gap-2 md:gap-3">
        <BaseButton variant="outline" :icon="Calendar" class="hidden md:flex">Select dates</BaseButton>
        <BaseButton variant="outline" :icon="Filter" class="hidden md:flex">Filters</BaseButton>
        <!-- Mobile Filter Button (Matches Screenshot) -->
        <div class="md:hidden p-2 bg-white border border-slate-200 rounded-lg shadow-sm cursor-pointer hover:bg-slate-50">
          <Filter class="w-5 h-5 text-slate-600" />
        </div>
      </div>
    </div>

    <!-- Stats Grid -->
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 mb-10">
      <DashboardStatsCard 
        title="Reservations" 
        :value="stats.reservations.value" 
      />
      <DashboardStatsCard 
        title="Items ordered" 
        :value="stats.itemsOrdered.value" 
      />
      <DashboardStatsCard 
        title="Revenue" 
        :value="stats.revenue.value" 
        show-info
      />
      <DashboardStatsCard 
        title="Due" 
        :value="stats.due.value" 
        show-info
      />
    </div>

    <!-- Main Dashboard Body -->
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-12">
      <!-- Transaction Section -->
      <div class="lg:col-span-1">
        <div class="flex items-center justify-between mb-2">
           <h2 class="text-lg font-medium text-slate-500">Transaction</h2>
           <button class="text-slate-400 hover:text-slate-600"><MoreVertical class="w-5 h-5" /></button>
        </div>
        <hr class="border-slate-100 mb-8" />
        <ClientOnly>
          <DashboardTransactionRadialChart :total="stats.reservations.value" />
        </ClientOnly>
      </div>

      <!-- Activity Section -->
      <div class="lg:col-span-2">
        <div class="flex items-center justify-between mb-2">
           <h2 class="text-lg font-medium text-slate-500">User Activity</h2>
           <div class="flex items-center gap-6">
              <div v-for="ds in activity.chart.datasets" :key="ds.year" class="flex items-center gap-2">
                <div class="w-2 h-2 rounded-full" :style="{ backgroundColor: ds.color }"></div>
                <span class="text-[12px] font-medium text-slate-400">{{ ds.year }}</span>
              </div>
              <button class="text-slate-400 hover:text-slate-600"><MoreVertical class="w-5 h-5" /></button>
           </div>
        </div>
        <hr class="border-slate-100 mb-8" />
        <ClientOnly>
          <DashboardActivityChart 
            :labels="activity.chart.labels" 
            :datasets="activity.chart.datasets" 
          />
        </ClientOnly>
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
