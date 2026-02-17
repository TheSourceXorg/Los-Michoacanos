<template>
  <q-page class="menu-page">
    <div class="menu-header">
      <h1>Our Menu</h1>
      <p>Discover our authentic Mexican delicacies</p>
    </div>

    <div class="menu-container">
      <!-- Filters -->
      <div class="filters-section">
        <q-input
          v-model="searchQuery"
          outlined
          dense
          placeholder="Search menu items..."
          icon="search"
          clearable
          class="search-input"
        />

        <div class="filter-chips">
          <q-chip
            v-for="category in categories"
            :key="category"
            clickable
            :color="selectedCategory === category ? 'primary' : 'light'"
            :text-color="selectedCategory === category ? 'white' : 'black'"
            @click="selectedCategory = selectedCategory === category ? null : category"
            class="filter-chip"
          >
            {{ category }}
          </q-chip>
        </div>
      </div>

      <!-- Menu Grid / List -->
      <div class="menu-content">
        <!-- No Results -->
        <div v-if="filteredMenu.length === 0" class="no-results">
          <q-icon name="search" size="4rem" color="grey-5" />
          <p>No items found matching your criteria</p>
        </div>

        <!-- Menu Items Grid -->
        <template v-else>
          <div
            v-for="(category, index) in filteredMenu"
            :key="index"
            class="category-section"
          >
            <h2 class="category-title">
              {{ category.name }}
              <span class="item-count">({{ category.items.length }})</span>
            </h2>

            <div class="items-grid">
              <div
                v-for="item in category.items"
                :key="item.name"
                class="menu-item-card"
                @click="selectItem(item, category.name)"
              >
                <div class="item-header">
                  <h3 class="item-name">{{ item.name }}</h3>
                  <div class="item-price">
                    {{ item.price ? `$${item.price.toFixed(2)}` : 'Call for price' }}
                  </div>
                </div>
                <div class="item-hover-info">
                  <q-btn
                    size="sm"
                    flat
                    color="primary"
                    label="Add to Cart"
                    icon="add_shopping_cart"
                  />
                </div>
              </div>
            </div>
          </div>
        </template>
      </div>
    </div>

    <!-- Item Details Modal -->
    <q-dialog v-model="showItemDetail" class="item-detail-dialog">
      <q-card v-if="selectedMenuItem" class="item-detail-card">
        <q-card-section class="detail-header">
          <div class="detail-name">{{ selectedMenuItem.name }}</div>
          <div class="detail-category">From: {{ selectedCategoryName }}</div>
          <q-btn
            icon="close"
            flat
            dense
            v-close-popup
            class="absolute-top-right"
          />
        </q-card-section>

        <q-separator />

        <q-card-section class="detail-body">
          <div class="price-info">
            <span class="label">Price:</span>
            <span class="price">
              {{ selectedMenuItem.price ? `$${selectedMenuItem.price.toFixed(2)}` : 'Call for price' }}
            </span>
          </div>
        </q-card-section>

        <q-separator />

        <q-card-section class="detail-actions">
          <div class="quantity-selector">
            <q-btn
              flat
              dense
              icon="remove"
              color="primary"
              @click="quantity--"
              :disable="quantity <= 1"
            />
            <span class="quantity-value">{{ quantity }}</span>
            <q-btn
              flat
              dense
              icon="add"
              color="primary"
              @click="quantity++"
            />
          </div>
        </q-card-section>

        <q-card-actions align="right">
          <q-btn color="primary" flat label="Cancel" v-close-popup />
          <q-btn
            color="primary"
            unelevated
            :label="`Add ${quantity} to Cart`"
            @click="addToCart"
          />
        </q-card-actions>
      </q-card>
    </q-dialog>

    <!-- Add to Cart Notification -->
    <q-snackbar
      v-model="showNotification"
      color="positive"
      position="bottom-right"
      auto-close
      :timeout="2000"
    >
      {{ notificationMessage }}
    </q-snackbar>
  </q-page>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import menuData from '../assets/menu.json'

const route = useRoute()
const searchQuery = ref('')
const selectedCategory = ref(null)
const showItemDetail = ref(false)
const selectedMenuItem = ref(null)
const selectedCategoryName = ref('')
const quantity = ref(1)
const showNotification = ref(false)
const notificationMessage = ref('')

const categories = computed(() => {
  return Object.keys(menuData.menu)
})

const filteredMenu = computed(() => {
  let result = []

  for (const categoryName in menuData.menu) {
    if (selectedCategory.value && selectedCategory.value !== categoryName) {
      continue
    }

    let items = menuData.menu[categoryName]

    if (searchQuery.value) {
      const query = searchQuery.value.toLowerCase()
      items = items.filter(item =>
        item.name.toLowerCase().includes(query)
      )
    }

    if (items.length > 0) {
      result.push({
        name: categoryName,
        items: items,
      })
    }
  }

  return result
})

onMounted(() => {
  // Check if category is specified in URL
  const categoryParam = route.query.category
  if (categoryParam) {
    selectedCategory.value = categoryParam
  }
})

const selectItem = (item, category) => {
  selectedMenuItem.value = item
  selectedCategoryName.value = category
  quantity.value = 1
  showItemDetail.value = true
}

const addToCart = () => {
  if (!selectedMenuItem.value) return

  // Get existing cart
  const cartJSON = localStorage.getItem('restaurantCart')
  let cart = cartJSON ? JSON.parse(cartJSON) : []

  // Add item to cart
  const cartItem = {
    name: selectedMenuItem.value.name,
    price: selectedMenuItem.value.price,
    quantity: quantity.value,
    category: selectedCategoryName.value,
    id: `${selectedCategoryName.value}-${selectedMenuItem.value.name}-${Date.now()}`,
  }

  cart.push(cartItem)
  localStorage.setItem('restaurantCart', JSON.stringify(cart))

  notificationMessage.value = `Added ${quantity.value} x ${selectedMenuItem.value.name} to cart!`
  showNotification.value = true

  // Close dialog
  showItemDetail.value = false
}
</script>

<style scoped lang="scss">
.menu-page {
  background: #f8f9fa;
  padding-bottom: 4rem;
}

.menu-header {
  background: linear-gradient(135deg, #f39c12 0%, #e67e22 100%);
  color: white;
  padding: 3rem 2rem;
  text-align: center;

  h1 {
    font-size: 2.5rem;
    margin: 0 0 0.5rem 0;
    font-weight: 800;
  }

  p {
    font-size: 1.1rem;
    margin: 0;
    opacity: 0.95;
  }
}

.menu-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
}

.filters-section {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  margin-bottom: 2rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  animation: slideInDown 0.5s ease;
}

.search-input {
  margin-bottom: 1.5rem;
}

.filter-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
}

.filter-chip {
  transition: all 0.3s ease;
  cursor: pointer;

  &:hover {
    transform: scale(1.05);
  }
}

.menu-content {
  animation: fadeIn 0.5s ease;
}

.no-results {
  text-align: center;
  padding: 4rem 2rem;
  background: white;
  border-radius: 12px;
  color: #999;

  p {
    font-size: 1.1rem;
    margin-top: 1rem;
  }
}

.category-section {
  margin-bottom: 3rem;
  animation: fadeInUp 0.5s ease;
}

.category-title {
  font-size: 1.8rem;
  color: #2c3e50;
  margin: 0 0 1.5rem 0;
  padding-bottom: 0.75rem;
  border-bottom: 3px solid #f39c12;
  display: inline-block;

  .item-count {
    color: #f39c12;
    font-size: 0.9em;
    margin-left: 0.5rem;
  }
}

.items-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1.5rem;
}

.menu-item-card {
  background: white;
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  border: 2px solid transparent;

  &::before {
    content: '';
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
    transition: left 0.5s ease;
  }

  &:hover {
    transform: translateY(-8px);
    box-shadow: 0 8px 20px rgba(243, 156, 18, 0.2);
    border-color: #f39c12;

    &::before {
      left: 100%;
    }

    .item-hover-info {
      opacity: 1;
      transform: translateY(0);
    }
  }

  .item-header {
    margin-bottom: 1rem;
  }

  .item-name {
    font-size: 1.1rem;
    font-weight: 600;
    color: #2c3e50;
    margin: 0 0 0.5rem 0;
    transition: color 0.3s ease;
  }

  .item-price {
    font-size: 1.25rem;
    color: #f39c12;
    font-weight: 700;
  }

  .item-hover-info {
    opacity: 0;
    transform: translateY(10px);
    transition: all 0.3s ease;
    margin-top: 1rem;
    padding-top: 1rem;
    border-top: 1px solid #eee;
  }
}

.item-detail-dialog {
  .item-detail-card {
    min-width: 450px;
  }

  .detail-header {
    background: linear-gradient(135deg, #f39c12 0%, #e67e22 100%);
    color: white;
    padding: 2rem !important;

    .detail-name {
      font-size: 1.5rem;
      font-weight: 700;
      margin-bottom: 0.5rem;
    }

    .detail-category {
      font-size: 0.95rem;
      opacity: 0.9;
    }
  }

  .detail-body {
    padding: 1.5rem !important;

    .price-info {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 1.1rem;

      .label {
        color: #666;
        font-weight: 500;
      }

      .price {
        color: #f39c12;
        font-weight: 700;
        font-size: 1.3rem;
      }
    }
  }

  .detail-actions {
    padding: 1.5rem !important;
    justify-content: center;

    .quantity-selector {
      display: flex;
      align-items: center;
      gap: 1.5rem;
      background: #f8f9fa;
      padding: 1rem 1.5rem;
      border-radius: 8px;

      .quantity-value {
        font-weight: 600;
        font-size: 1.1rem;
        min-width: 30px;
        text-align: center;
      }
    }
  }
}

// Animations
@keyframes slideInDown {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

// Responsive
@media (max-width: 768px) {
  .menu-header h1 {
    font-size: 1.8rem;
  }

  .items-grid {
    grid-template-columns: 1fr;
  }

  .item-detail-dialog {
    .item-detail-card {
      min-width: 90vw;
      max-width: 100%;
    }
  }

  .filter-chips {
    justify-content: center;
  }
}
</style>
