<script>
  import { menuItems } from '$lib/data/menu';
  import { addToCart, removeFromCart, cart } from '$lib/stores/cart';
  import Header from '$lib/components/Header.svelte';
  import Sidebar from '$lib/components/Sidebar.svelte';
  import logo from '$lib/assets/logo.jpg';
  import { categories } from '$lib/data/categories';

  let selectedCategory = 'lollipops';
  let showSidebar = false;
</script>

<Header bind:showSidebar {logo} />

<div class="md:ml-64">
  <div class="pt-16 md:pt-0">
    <div class="flex">

      <Sidebar {categories} bind:showSidebar bind:selectedCategory variant="mobile" />
      <Sidebar {categories} bind:selectedCategory variant="desktop" />

      <div class="flex-1 min-h-screen bg-gradient-to-br from-slate-100 via-gray-100 to-slate-200 p-6 md:p-10 overflow-y-auto md:mt-14">

        <!-- Page Title -->
        <div class="text-center mb-12">
          <h1 class="text-3xl md:text-5xl font-extrabold tracking-wide text-gray-800">
            🍗 Lollipops
          </h1>
          <p class="text-gray-500 mt-2 text-sm md:text-base">
            Crispy, juicy & spicy delights
          </p>
        </div>

        <!-- Grid -->
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 max-w-7xl mx-auto">

          {#each menuItems.lollipops as item}
            {@const cartItem = $cart.find(ci => ci.item.id === item.id)}
            {@const qty = cartItem ? cartItem.qty : 0}

            <div class="group relative bg-white/70 backdrop-blur-xl border border-gray-200
                        rounded-3xl shadow-lg hover:shadow-2xl
                        transition-all duration-500 p-8 flex flex-col justify-between">

              <!-- Top Section -->
              <div>
                <div class="flex items-center gap-3 mb-4">

                  <!-- Veg / Egg / Non-Veg Indicator -->
                  <div class={"w-5 h-5 border-2 flex items-center justify-center rounded-sm " + 
                    (item.type === 'veg' ? 'border-green-600' :
                    item.type === 'egg' ? 'border-yellow-500' :
                    'border-red-600')}>

                    <div class={"w-2.5 h-2.5 rounded-full " +
                      (item.type === 'veg' ? 'bg-green-600' :
                      item.type === 'egg' ? 'bg-yellow-500' :
                      'bg-red-600')}>
                    </div>
                  </div>

                  <h2 class="text-xl md:text-2xl font-semibold text-gray-800 tracking-wide">
                    {item.name}
                  </h2>
                </div>

                <p class="text-lg md:text-xl font-bold text-gray-900 mb-6">
                  ₹{item.price}
                </p>
              </div>

              <!-- Buttons -->
              <div class="flex items-center justify-center gap-5 mt-4">

                {#if qty > 0}
                  <button
                    on:click={() => removeFromCart(item.id)}
                    class="w-10 h-10 flex items-center justify-center
                           rounded-full bg-gray-900 text-white
                           hover:bg-black transition duration-300 shadow-md">
                    −
                  </button>

                  <span class="text-lg font-bold text-gray-800">
                    {qty}
                  </span>

                  <button
                    on:click={() => addToCart(item)}
                    class="w-10 h-10 flex items-center justify-center
                           rounded-full bg-emerald-600 text-white
                           hover:bg-emerald-700 transition duration-300 shadow-md">
                    +
                  </button>

                {:else}
                  <button
                    on:click={() => addToCart(item)}
                    class="w-full py-3 rounded-xl
                           bg-gray-900 text-white font-semibold
                           tracking-wide
                           hover:bg-black hover:shadow-xl
                           transition-all duration-300">
                    Add to Cart
                  </button>
                {/if}

              </div>

            </div>
          {/each}

        </div>

      </div>
    </div>
  </div>
</div>