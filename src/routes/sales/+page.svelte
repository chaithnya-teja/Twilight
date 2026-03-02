<script>
  import { todayTotal, thisWeekTotal, thisMonthTotal, thisYearTotal } from '$lib/stores/sales';
  import leftarrow from '$lib/assets/icons/left-arrow.png';
</script>

<div class="p-4">
<button
  on:click={() => history.back()}
  class="group relative flex items-center gap-2 px-6 py-2.5 rounded-full
         bg-white/80 backdrop-blur-md border border-gray-200
         shadow-lg hover:shadow-2xl hover:-translate-y-1
         transition-all duration-300 overflow-hidden">

  <span class="absolute inset-0 bg-gradient-to-r from-gray-100 via-white to-gray-100
               opacity-0 group-hover:opacity-100 transition duration-300"></span>

  <img src={leftarrow} alt="Back"
       class="w-4 h-4 relative z-10 transition-transform duration-300 group-hover:-translate-x-1" />

  <span class="relative z-10 font-semibold text-gray-700">Go Back</span>
</button>
  <h1 class="text-2xl font-bold mb-4 mt-10">Sales Summary</h1>

  <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
    <div class="bg-blue-100 p-4 rounded-lg">
      <h2 class="text-lg font-semibold">Today</h2>
      <p class="text-2xl font-bold">₹{$todayTotal}</p>
    </div>

    <div class="bg-green-100 p-4 rounded-lg">
      <h2 class="text-lg font-semibold">This Week</h2>
      <p class="text-2xl font-bold">₹{$thisWeekTotal}</p>
    </div>

    <div class="bg-yellow-100 p-4 rounded-lg">
      <h2 class="text-lg font-semibold">This Month</h2>
      <p class="text-2xl font-bold">₹{$thisMonthTotal}</p>
    </div>

    <div class="bg-purple-100 p-4 rounded-lg">
      <h2 class="text-lg font-semibold">This Year</h2>
      <p class="text-2xl font-bold">₹{$thisYearTotal}</p>
    </div>
  </div>
</div>