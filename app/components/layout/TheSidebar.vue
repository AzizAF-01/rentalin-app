<script setup lang="ts">
import { 
  LayoutDashboard, 
  Users, 
  Building2, 
  Package, 
  ArrowRightLeft, 
  CreditCard, 
  Star, 
  Settings,
  X,
  Menu,
  LogOut,
  Search
} from 'lucide-vue-next'

const isOpen = ref(false)
const route = useRoute()

const menuItems = [
  { name: 'Dashboard', icon: LayoutDashboard, path: '/' },
  { name: 'Manajemen Users', icon: Users, path: '/users' },
  { name: 'Manajemen Tenant', icon: Building2, path: '#' },
  { name: 'Manajemen Barang', icon: Package, path: '#' },
  { name: 'Transaksi & Rental', icon: ArrowRightLeft, path: '#' },
  { name: 'Payment Controlling', icon: CreditCard, path: '#' },
  { name: 'Review & Rating', icon: Star, path: '#' },
  { name: 'System Settings', icon: Settings, path: '#' },
]

const toggleSidebar = () => {
  isOpen.value = !isOpen.value
}
</script>

<template>
  <div>
    <!-- Mobile Header -->
    <header class="lg:hidden fixed top-0 left-0 right-0 h-16 bg-white border-b border-slate-200 z-50 flex items-center justify-between px-4">
      <div class="flex items-center gap-2">
        <div class="w-8 h-8 bg-white border border-slate-200 rounded-lg flex items-center justify-center p-1 shadow-sm overflow-hidden">
          <img src="/logo.png" alt="RENTALIN" class="w-full h-full object-contain" />
        </div>
        <span class="font-bold text-slate-900 tracking-tight text-lg">RENTAL<span class="text-slate-600 font-medium italic">IN</span></span>
      </div>
      <button @click="toggleSidebar" class="p-2 text-slate-600">
        <Menu v-if="!isOpen" class="w-6 h-6" />
        <X v-else class="w-6 h-6" />
      </button>
    </header>

    <!-- Sidebar Container -->
    <aside 
      class="fixed inset-y-0 left-0 z-40 w-72 bg-transparent transition-transform duration-300 lg:translate-x-0 overflow-y-auto no-scrollbar"
      :class="isOpen ? 'translate-x-0 bg-white' : '-translate-x-full'"
    >
      <div class="flex flex-col h-full p-4">
        <!-- Logo Desktop -->
        <div class="hidden lg:flex items-center gap-3 px-2 py-4 mb-4">
          <div class="w-10 h-10 bg-white border border-slate-200 rounded-xl flex items-center justify-center p-1.5 shadow-sm overflow-hidden">
             <img src="/logo.png" alt="RENTALIN" class="w-full h-full object-contain" />
          </div>
          <span class="text-xl font-bold text-slate-900 tracking-tight">RENTAL<span class="text-slate-600 font-medium italic">IN</span></span>
        </div>

        <!-- Search -->
        <div class="mb-6 px-2">
          <div class="relative">
            <Search class="absolute left-3 top-1/2 -translate-y-1/2 w-4 h-4 text-slate-400" />
            <input 
              type="text" 
              placeholder="Search" 
              class="w-full pl-10 pr-4 py-2 bg-white border border-slate-200 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-primary/20 transition-all shadow-sm"
            />
          </div>
        </div>

        <!-- Navigation -->
        <nav class="flex-1 space-y-1 px-2">
          <NuxtLink 
            v-for="item in menuItems" 
            :key="item.name"
            :to="item.path"
            @click="isOpen = false"
            class="flex items-center gap-3 px-3 py-2.5 rounded-xl transition-all group"
            :class="route.path === item.path ? 'bg-primary text-white shadow-md shadow-primary/20' : 'text-slate-600 hover:bg-slate-50'"
          >
            <component 
              :is="item.icon" 
              class="w-5 h-5" 
              :class="route.path === item.path ? 'text-white' : 'text-slate-400 group-hover:text-slate-600'" 
            />
            <span class="text-[14px] font-medium">{{ item.name }}</span>
          </NuxtLink>
        </nav>

        <!-- Promo Card -->
        <div class="mt-8 mb-6 p-4 bg-slate-50 border border-slate-200 rounded-2xl relative overflow-hidden group">
          <button class="absolute top-2 right-2 text-slate-400 hover:text-slate-600 z-10">
            <X class="w-4 h-4" />
          </button>
          <p class="text-[13px] font-semibold text-slate-900 mb-1">New features available!</p>
          <p class="text-xs text-slate-500 mb-4 leading-relaxed">Check out the new dashboard view. Pages now load faster.</p>
          <div class="relative rounded-xl overflow-hidden mb-4 aspect-[16/10] bg-slate-200">
             <img src="https://images.unsplash.com/photo-1573497019940-1c28c88b4f3e?q=80&w=600&auto=format&fit=crop" alt="Promo" class="object-cover w-full h-full opacity-90 group-hover:scale-105 transition-transform duration-500" />
             <div class="absolute inset-0 bg-slate-950/20 flex items-center justify-center">
               <div class="w-10 h-10 bg-white/20 backdrop-blur-md rounded-full flex items-center justify-center border border-white/30 cursor-pointer hover:scale-110 transition-transform">
                 <div class="w-0 h-0 border-t-[7px] border-t-transparent border-l-[12px] border-l-white border-b-[7px] border-b-transparent ml-1"></div>
               </div>
             </div>
          </div>
          <div class="flex items-center gap-4">
            <button class="text-xs font-medium text-slate-500 hover:text-slate-700">Dismiss</button>
            <button class="text-xs font-semibold text-primary hover:text-primary/80">What's new?</button>
          </div>
        </div>

        <!-- User Profile -->
        <div class="mt-auto px-2 pt-4 border-t border-slate-100 flex items-center gap-3">
          <img src="https://i.pravatar.cc/150?u=olivia" alt="Avatar" class="w-10 h-10 rounded-full border border-slate-200" />
          <div class="flex-1 min-w-0">
            <p class="text-sm font-semibold text-slate-900 truncate">Olivia Rhye</p>
            <p class="text-[11px] text-slate-500 truncate">olivia@untitledui.com</p>
          </div>
          <button class="p-1.5 text-slate-400 hover:text-slate-600 hover:bg-slate-50 rounded-lg transition-colors">
            <LogOut class="w-5 h-5 rotate-180" />
          </button>
        </div>
      </div>
    </aside>

    <!-- Overlay -->
    <div 
      v-if="isOpen" 
      @click="toggleSidebar"
      class="lg:hidden fixed inset-0 bg-slate-900/40 backdrop-blur-[2px] z-30"
    ></div>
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
