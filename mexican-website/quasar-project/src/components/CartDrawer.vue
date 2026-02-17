<template>
  <q-drawer :model-value="modelValue" @update:model-value="$emit('update:modelValue', $event)" side="right" class="cart-drawer">
    <q-scroll-area class="fit">
      <div class="cart-header">
        <h2>Shopping Cart</h2>
        <q-btn icon="close" flat dense @click="$emit('update:modelValue', false)" />
      </div>

      <q-separator />

      <div v-if="cartItems.length === 0" class="empty-cart">
        <q-icon name="shopping_cart" size="3rem" color="grey" />
        <p>Your cart is empty</p>
        <q-btn
          flat
          color="primary"
          label="Continue Shopping"
          @click="$emit('update:modelValue', false)"
        />
      </div>

      <div v-else class="cart-items">
        <div v-for="item in cartItems" :key="item.id" class="cart-item">
          <div class="item-info">
            <h4>{{ item.name }}</h4>
            <p class="item-category">{{ item.category }}</p>
          </div>

          <div class="item-controls">
            <div class="quantity-control">
              <q-btn
                flat
                dense
                size="sm"
                icon="remove"
                @click="decreaseQuantity(item.id)"
              />
              <span class="quantity">{{ item.quantity }}</span>
              <q-btn
                flat
                dense
                size="sm"
                icon="add"
                @click="increaseQuantity(item.id)"
              />
            </div>
            <p class="item-price">${{ (item.price * item.quantity).toFixed(2) }}</p>
            <q-btn
              flat
              dense
              size="sm"
              icon="delete"
              color="negative"
              @click="removeItem(item.id)"
            />
          </div>
        </div>
      </div>

      <q-separator v-if="cartItems.length > 0" />

      <div v-if="cartItems.length > 0" class="cart-summary">
        <div class="summary-row">
          <span>Subtotal:</span>
          <span>${{ subtotal.toFixed(2) }}</span>
        </div>
        <div class="summary-row">
          <span>Tax (8%):</span>
          <span>${{ tax.toFixed(2) }}</span>
        </div>
        <div class="summary-row total">
          <span>Total:</span>
          <span>${{ total.toFixed(2) }}</span>
        </div>

        <div class="cart-actions">
          <q-btn
            color="primary"
            unelevated
            label="Checkout"
            class="full-width q-mb-md"
          />
          <q-btn
            outline
            color="primary"
            label="Continue Shopping"
            class="full-width"
            @click="$emit('update:modelValue', false)"
          />
        </div>
      </div>
    </q-scroll-area>
  </q-drawer>
</template>

<script setup>
import { ref, computed, watch } from 'vue'

const props = defineProps({
  modelValue: Boolean,
})

defineEmits(['update:modelValue'])

const cartItems = ref([])

// Load cart from localStorage
const loadCart = () => {
  const cart = localStorage.getItem('restaurantCart')
  if (cart) {
    try {
      cartItems.value = JSON.parse(cart)
    } catch {
      cartItems.value = []
    }
  }
}

// Computed properties
const subtotal = computed(() => {
  return cartItems.value.reduce((sum, item) => sum + (item.price * item.quantity), 0)
})

const tax = computed(() => subtotal.value * 0.08)

const total = computed(() => subtotal.value + tax.value)

// Methods
const decreaseQuantity = (id) => {
  const item = cartItems.value.find(i => i.id === id)
  if (item && item.quantity > 1) {
    item.quantity--
    saveCart()
  }
}

const increaseQuantity = (id) => {
  const item = cartItems.value.find(i => i.id === id)
  if (item) {
    item.quantity++
    saveCart()
  }
}

const removeItem = (id) => {
  cartItems.value = cartItems.value.filter(i => i.id !== id)
  saveCart()
}

const saveCart = () => {
  localStorage.setItem('restaurantCart', JSON.stringify(cartItems.value))
}

// Watch for drawer open/close to reload cart
watch(
  () => props.modelValue,
  (newVal) => {
    if (newVal) {
      loadCart()
    }
  }
)

// Initial load
loadCart()
</script>

<style scoped lang="scss">
.cart-drawer {
  .q-drawer__content {
    background: white;
  }
}

.cart-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem;

  h2 {
    font-size: 1.3rem;
    margin: 0;
    color: #2c3e50;
  }
}

.empty-cart {
  text-align: center;
  padding: 3rem 1.5rem;
  color: #999;

  p {
    margin: 1rem 0;
  }
}

.cart-items {
  padding: 1rem;
}

.cart-item {
  padding: 1rem;
  border: 1px solid #eee;
  border-radius: 8px;
  margin-bottom: 1rem;

  .item-info {
    margin-bottom: 1rem;

    h4 {
      margin: 0 0 0.25rem 0;
      color: #2c3e50;
      font-size: 0.95rem;
    }

    .item-category {
      margin: 0;
      font-size: 0.85rem;
      color: #f39c12;
    }
  }

  .item-controls {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 0.75rem;

    .quantity-control {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      background: #f8f9fa;
      border-radius: 4px;
      padding: 0.25rem;

      .quantity {
        min-width: 20px;
        text-align: center;
        font-weight: 600;
      }
    }

    .item-price {
      font-weight: 700;
      color: #f39c12;
      min-width: 70px;
      text-align: right;
    }
  }
}

.cart-summary {
  padding: 1.5rem;

  .summary-row {
    display: flex;
    justify-content: space-between;
    margin-bottom: 0.75rem;
    color: #666;

    &.total {
      font-size: 1.1rem;
      font-weight: 700;
      color: #2c3e50;
      border-top: 2px solid #eee;
      padding-top: 0.75rem;
      margin-top: 0.75rem;
    }
  }

  .cart-actions {
    margin-top: 1.5rem;
  }
}
</style>
