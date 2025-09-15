<!-- <template>
    <div class="card p-3">
      <h5 class="text-primary">Your Cart ({{ cartCount }})</h5>
      <ul class="list-group mb-3">
        <li 
          v-for="(c, index) in cart" 
          :key="index" 
          class="list-group-item d-flex justify-content-between"
        >
          <span>{{ c.name }} x{{ c.qty }}</span>
          <span>${{ (c.price * c.qty).toFixed(2) }}</span>
        </li>
      </ul>
      <p class="fw-bold">Total: ${{ totalPrice.toFixed(2) }}</p>
      <button class="btn btn-success w-100" @click="$emit('confirm-order')">
        Confirm Order
      </button>
    </div>
  </template>
  
  <script setup>
  defineProps({
    cart: Array,
    cartCount: Number,
    totalPrice: Number
  })
  </script>
   -->