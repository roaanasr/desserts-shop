<!-- <template>
    <div class="modal fade show d-block" tabindex="-1" role="dialog">
      <div class="modal-dialog modal-dialog-centered">
        <div class="modal-content p-3">
          <h4 class="text-success">✔ Order Confirmed</h4>
          <p>We hope you enjoy your food!</p>
          <ul class="list-group mb-3">
            <li 
              v-for="c in cart" 
              :key="c.id" 
              class="list-group-item d-flex justify-content-between"
            >
              <span>{{ c.name }} x{{ c.qty }}</span>
              <span>${{ (c.price * c.qty).toFixed(2) }}</span>
            </li>
          </ul>
          <p class="fw-bold">Total: ${{ totalPrice.toFixed(2) }}</p>
          <button class="btn btn-primary w-100" @click="$emit('new-order')">
            Start New Order
          </button>
        </div>
      </div>
    </div>
  </template>
  
  <script setup>
  defineProps({
    cart: Array,
    totalPrice: Number
  })
  </script>
   -->