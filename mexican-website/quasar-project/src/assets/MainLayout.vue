<template>
  <q-layout view="hHh lpr lFf">
    <!-- Header Navigation -->
    <q-header elevated class="header-nav">
      <q-toolbar class="toolbar-custom">
        <q-btn
          flat
          dense
          round
          icon="menu"
          aria-label="Menu"
          class="q-mr-md"
          @click="toggleDrawer"
        />

        <router-link to="/" class="header-brand">
          <div class="brand-icon">🌮</div>
          <div class="brand-name">Los Michoacanos</div>
        </router-link>

        <q-space />

        <!-- Desktop Navigation -->
        <nav class="desktop-nav">
          <router-link to="/" class="nav-link">Home</router-link>
          <router-link to="/menu" class="nav-link">Menu</router-link>
          <router-link to="/about" class="nav-link">About</router-link>
          <router-link to="/contact" class="nav-link">Contact</router-link>
        </nav>

        <q-btn
          unelevated
          round
          dense
          icon="shopping_cart"
          class="cart-btn q-ml-md"
          @click="showCartDrawer = true"
        >
          <q-badge
            v-if="cartCount > 0"
            color="red"
            floating
            rounded
            :label="cartCount"
          />
        </q-btn>
      </q-toolbar>
    </q-header>

    <!-- Mobile Drawer -->
    <q-drawer
      v-model="drawer"
      show-if-above
      bordered
      class="drawer-custom"
    >
      <q-list>
        <q-item-label header class="text-h6 text-center q-py-lg">
          Los Michoacanos
        </q-item-label>

        <q-item
          clickable
          :active="$route.path === '/'"
          to="/"
          active-class="active-drawer-item"
          @click="drawer = false"
        >
          <q-item-section avatar>
            <q-icon name="home" />
          </q-item-section>
          <q-item-section>
            <q-item-label>Home</q-item-label>
          </q-item-section>
        </q-item>

        <q-item
          clickable
          :active="$route.path === '/menu'"
          to="/menu"
          active-class="active-drawer-item"
          @click="drawer = false"
        >
          <q-item-section avatar>
            <q-icon name="restaurant" />
          </q-item-section>
          <q-item-section>
            <q-item-label>Menu</q-item-label>
          </q-item-section>
        </q-item>

        <q-item
          clickable
          :active="$route.path === '/about'"
          to="/about"
          active-class="active-drawer-item"
          @click="drawer = false"
        >
          <q-item-section avatar>
            <q-icon name="info" />
          </q-item-section>
          <q-item-section>
            <q-item-label>About</q-item-label>
          </q-item-section>
        </q-item>

        <q-item
          clickable
          :active="$route.path === '/contact'"
          to="/contact"
          active-class="active-drawer-item"
          @click="drawer = false"
        >
          <q-item-section avatar>
            <q-icon name="mail" />
          </q-item-section>
          <q-item-section>
            <q-item-label>Contact</q-item-label>
          </q-item-section>
        </q-item>

        <q-separator class="q-my-md" />

        <div class="text-center q-pa-md">
          <q-btn
            outline
            color="primary"
            label="View Cart"
            @click="showCartDrawer = true"
            class="full-width"
          />
        </div>
      </q-list>
    </q-drawer>

    <!-- Page Container -->
    <q-page-container>
      <router-view />
      
      <!-- Footer -->
      <footer class="footer-custom">
        <div class="footer-toolbar">
          <div class="footer-content">
            <div class="footer-section">
              <h4>Los Michoacanos</h4>
              <p>Authentic Mexican Cuisine</p>
            </div>
            <div class="footer-section">
              <h4>Hours</h4>
              <p>Mon - Thu: 10am - 9pm</p>
              <p>Fri - Sat: 10am - 10pm</p>
              <p>Sun: 10am - 8pm</p>
            </div>
            <div class="footer-section">
              <h4>Follow Us</h4>
              <div class="social-links">
                <q-icon name="fab fa-facebook" size="sm" class="q-mx-xs" />
                <q-icon name="fab fa-instagram" size="sm" class="q-mx-xs" />
                <q-icon name="fab fa-twitter" size="sm" class="q-mx-xs" />
              </div>
            </div>
          </div>
          <div class="footer-bottom">
            <p>&copy; 2026 Los Michoacanos. All rights reserved.</p>
          </div>
        </div>
      </footer>
    </q-page-container>

    <!-- Cart Drawer -->
    <CartDrawer v-model="showCartDrawer" />
  </q-layout>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import CartDrawer from '../components/CartDrawer.vue'

const drawer = ref(false)
const showCartDrawer = ref(false)

// Cart state (would normally be in a store)
const cartCount = computed(() => {
  const cart = localStorage.getItem('restaurantCart')
  if (!cart) return 0
  try {
    return JSON.parse(cart).length
  } catch {
    return 0
  }
})

const toggleDrawer = () => {
  drawer.value = !drawer.value
}

// Update cart count when storage changes
onMounted(() => {
  window.addEventListener('storage', () => {
    // Force recompute
  })
})
</script>

<style scoped lang="scss">
.header-nav {
  background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
}

.toolbar-custom {
  max-width: 1400px;
  margin: 0 auto;
  width: 100%;
}

.header-brand {
  display: flex;
  align-items: center;
  gap: 10px;
  font-weight: 600;
  color: #fff;
  font-size: 1.3rem;
  cursor: pointer;
  animation: fadeInDown 0.6s ease;
  text-decoration: none;
  transition: all 0.3s ease;

  &:hover {
    color: #f39c12;
  }

  .brand-icon {
    font-size: 1.8rem;
    animation: spin 3s linear infinite;
  }
}

.desktop-nav {
  display: flex;
  gap: 2rem;
  margin: 0 2rem;

  .nav-link {
    color: #fff;
    text-decoration: none;
    font-weight: 500;
    padding: 0.5rem 0;
    position: relative;
    transition: color 0.3s ease;

    &::after {
      content: '';
      position: absolute;
      bottom: 0;
      left: 0;
      width: 0;
      height: 2px;
      background: #f39c12;
      transition: width 0.3s ease;
    }

    &:hover {
      color: #f39c12;

      &::after {
        width: 100%;
      }
    }

    &.router-link-active {
      color: #f39c12;

      &::after {
        width: 100%;
      }
    }
  }
}

.cart-btn {
  background: #f39c12 !important;
  color: #fff !important;
  transition: all 0.3s ease;

  &:hover {
    transform: scale(1.1);
    box-shadow: 0 4px 12px rgba(243, 156, 18, 0.3);
  }
}

.drawer-custom {
  background: #f8f9fa;

  .active-drawer-item {
    background-color: #fff3e0 !important;
    color: #f39c12 !important;

    .q-icon {
      color: #f39c12;
    }
  }
}

.footer-custom {
  background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
  color: #fff;
  margin-top: 0;
  width: 100%;
  position: relative;
}

.footer-toolbar {
  flex-direction: column;
  padding: 2rem 1rem !important;
  width: 100%;
}

.footer-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 2rem;
  width: 100%;
  max-width: 1200px;
  margin: 0 auto 1rem;

  .footer-section {
    h4 {
      margin: 0 0 0.5rem 0;
      color: #f39c12;
      font-size: 1.1rem;
    }

    p {
      margin: 0.25rem 0;
      font-size: 0.9rem;
      opacity: 0.9;
    }
  }
}

.footer-bottom {
  text-align: center;
  padding-top: 1rem;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  opacity: 0.8;
  font-size: 0.9rem;
}

.social-links {
  display: flex;
  gap: 0.5rem;
  color: #f39c12;

  .q-icon {
    cursor: pointer;
    transition: transform 0.3s ease;

    &:hover {
      transform: scale(1.2);
    }
  }
}

@keyframes fadeInDown {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

@media (max-width: 768px) {
  .desktop-nav {
    display: none;
  }
}
</style>