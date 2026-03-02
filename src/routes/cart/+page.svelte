<script>
  import { cart, removeFromCart, addToCart, clearCart } from '$lib/stores/cart';
  import { goto } from '$app/navigation';
  import leftarrow from '$lib/assets/icons/left-arrow.png';

  $: total = $cart.reduce((s, ci) => s + ci.item.price * ci.qty, 0);
</script>
<div class="p-5 max-w-3xl mx-auto">
<!-- Back Button -->
<button
  on:click={() => history.back()}
  class="group mb-6 flex items-center gap-2 px-5 py-2 rounded-full
         bg-white border border-gray-200 shadow-md
         hover:shadow-xl hover:-translate-y-1
         transition-all duration-300">

  <img src={leftarrow} alt="Back"
       class="w-4 h-4 transition-transform duration-300 group-hover:-translate-x-1" />

  <span class="font-semibold text-gray-700">Go Back</span>
</button>

<!-- Title -->
<h1 class="text-2xl font-bold mb-6 text-gray-800">🛒 Your Cart</h1>

<!-- Cart Items -->
{#if $cart.length === 0}
  <p class="text-gray-500 text-center py-10">Your cart is empty.</p>
{:else}
  <div class="space-y-4">
    {#each $cart as ci}
      <div class="flex justify-between items-center
                  bg-white p-4 rounded-2xl
                  shadow-md hover:shadow-lg
                  transition duration-300">

        <!-- Item Info -->
        <div>
          <h2 class="font-semibold text-gray-800">{ci.item.name}</h2>
          <p class="text-sm text-gray-500">₹{ci.item.price} each</p>
        </div>

        <!-- Quantity Controls -->
        <div class="flex items-center gap-3">

          <button
            on:click={() => removeFromCart(ci.item.id)}
            class="w-8 h-8 flex items-center justify-center
                   rounded-full bg-red-100 text-red-600
                   hover:bg-red-200 transition">
            −
          </button>

          <span class="font-semibold text-gray-700">{ci.qty}</span>

          <button
            on:click={() => addToCart(ci.item)}
            class="w-8 h-8 flex items-center justify-center
                   rounded-full bg-green-100 text-green-600
                   hover:bg-green-200 transition">
            +
          </button>

        </div>

        <!-- Price -->
        <div class="font-bold text-gray-800">
          ₹{ci.item.price * ci.qty}
        </div>
      </div>
    {/each}
  </div>

  <!-- Total Section -->
  <div class="mt-8 p-5 rounded-2xl bg-gradient-to-r
              from-green-500 to-emerald-600
              text-white shadow-lg flex justify-between items-center">

    <span class="text-lg font-semibold">Total</span>
    <span class="text-2xl font-bold">₹{total}</span>
  </div>

  <!-- Action Buttons -->
  <div class="mt-6 flex flex-col space-y-3">
    <!-- Clear All Button -->
    <button
      class="w-full py-3 rounded-2xl
             bg-red-600 text-white font-semibold
             shadow-lg hover:shadow-2xl
             hover:scale-[1.02] active:scale-95
             transition-all duration-300"
      on:click={clearCart}>
      Clear All Items 🗑️
    </button>

    <!-- Confirm Button -->
    <button
      class="w-full py-3 rounded-2xl
             bg-black text-white font-semibold
             shadow-lg hover:shadow-2xl
             hover:scale-[1.02] active:scale-95
             transition-all duration-300"
      on:click={() => goto('/bill')}>

      Confirm Order 🚀
    </button>
  </div>
{/if}
</div>