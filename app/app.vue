<template>
  <div class="min-h-screen bg-[#E4E7EC] flex overflow-x-hidden">
    <!-- Layout: Sidebar -->
    <LayoutTheSidebar />

    <!-- Main Content Wrapper -->
    <main class="flex-1 lg:pl-72 flex flex-col min-w-0 transition-all duration-300">
      <!-- The White "Inner Card" Container -->
      <div class="flex-1 lg:mt-5 bg-white lg:rounded-tl-[40px] shadow-sm border-l border-t border-slate-200/50">
        <div class="p-6 md:p-8 lg:p-10 w-full min-h-full">
          <NuxtPage />
        </div>
      </div>
    </main>
  </div>
</template>

<style>
/* Nuxt Page Transitions */
.page-enter-active,
.page-leave-active {
  transition: all 0.2s;
}
.page-enter-from,
.page-leave-to {
  opacity: 0;
  transform: translateY(5px);
}

/* Global Styles based on Design Tokens */
body {
  @apply bg-[#E4E7EC] text-slate-600 font-sans;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

h1, h2, h3, h4, h5, h6 {
  @apply text-slate-950 font-semibold;
}

.card {
  @apply bg-white p-6 rounded-xl border border-slate-200 shadow-sm transition-shadow hover:shadow-md;
}

/* Custom Scrollbar */
::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}
::-webkit-scrollbar-track {
  @apply bg-slate-100;
}
::-webkit-scrollbar-thumb {
  @apply bg-slate-300 rounded-full hover:bg-slate-400 transition-colors;
}
</style>
