<template>
  <q-page class="index-page">
    <!-- Hero Section -->
    <section class="hero-section">
      <div class="hero-content">
        <div class="hero-text">
          <h1 class="hero-title">Welcome to Los Michoacanos</h1>
          <p class="hero-subtitle">
            Authentic Mexican Cuisine Since 1995
          </p>
          <p class="hero-description">
            Experience the true flavors of Michoacán with our traditional recipes and fresh ingredients
          </p>
          <div class="hero-buttons">
            <q-btn
              to="/menu"
              unelevated
              size="lg"
              class="btn-primary"
              label="Explore Menu"
              icon-right="arrow_forward"
            />
            <q-btn
              to="/contact"
              outline
              size="lg"
              color="primary"
              label="Order Now"
            />
          </div>
        </div>
        <div class="hero-image">
          <div class="hero-emoji">🌮🌯🫔</div>
        </div>
      </div>
    </section>

    <!-- Featured Items Section -->
    <section class="featured-section">
      <div class="container">
        <h2 class="section-title">Our Specialties</h2>
        <div class="featured-grid">
          <div
            v-for="(item, index) in featuredItems"
            :key="index"
            class="featured-card"
            @click="selectItem(item)"
          >
            <div class="card-emoji">{{ item.emoji }}</div>
            <h3>{{ item.name }}</h3>
            <p>{{ item.description }}</p>
            <q-btn
              flat
              color="primary"
              label="Learn More"
              icon="info"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- Why Choose Us Section -->
    <section class="why-us-section">
      <div class="container">
        <h2 class="section-title text-white">Why Choose Us?</h2>
        <div class="features-grid">
          <div
            v-for="(feature, index) in features"
            :key="index"
            class="feature-card"
          >
            <q-icon :name="feature.icon" class="feature-icon" />
            <h3>{{ feature.title }}</h3>
            <p>{{ feature.description }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Categories Preview Section -->
    <section class="categories-section">
      <div class="container">
        <h2 class="section-title">Menu Categories</h2>
        <div class="categories-showcase">
          <div
            v-for="(category, index) in categories"
            :key="index"
            class="category-card"
          >
            <div class="category-emoji">{{ category.emoji }}</div>
            <h3>{{ category.name }}</h3>
            <p class="category-count">{{ category.count }} items</p>
            <router-link :to="`/menu?category=${category.slug}`" class="view-link">
              View Menu →
            </router-link>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA Section -->
    <section class="cta-section">
      <div class="container">
        <div class="cta-content">
          <h2>Ready to Taste Excellence?</h2>
          <p>Order today and experience authentic Mexican flavors delivered to your door</p>
          <q-btn
            to="/menu"
            unelevated
            size="lg"
            color="secondary"
            label="View Full Menu"
            icon-right="local_dining"
          />
        </div>
      </div>
    </section>

    <!-- Item Detail Modal -->
    <q-dialog v-model="showItemDialog" class="item-dialog">
      <q-card v-if="selectedItem" class="item-card">
        <q-card-section class="item-header">
          <div class="item-emoji-large">{{ selectedItem.emoji }}</div>
          <div class="item-name">{{ selectedItem.name }}</div>
          <q-btn
            icon="close"
            flat
            dense
            v-close-popup
            class="absolute-top-right"
          />
        </q-card-section>
        <q-separator />
        <q-card-section class="item-body">
          <p>{{ selectedItem.description }}</p>
        </q-card-section>
        <q-card-actions align="right">
          <q-btn color="primary" flat label="Close" v-close-popup />
          <q-btn color="primary" unelevated label="View in Menu" to="/menu" />
        </q-card-actions>
      </q-card>
    </q-dialog>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const showItemDialog = ref(false)
const selectedItem = ref(null)

const featuredItems = [
  {
    emoji: '🌮',
    name: 'Premium Tacos',
    description: 'Hand-made tortillas filled with your choice of marinated meats and fresh toppings',
  },
  {
    emoji: '🫔',
    name: 'Authentic Burritos',
    description: 'Generously filled with rice, beans, and your favorite protein, smothered in sauce',
  },
  {
    emoji: '🌯',
    name: 'Fresh Quesadillas',
    description: 'Crispy tortillas filled with melted cheese and your choice of fillings',
  },
  {
    emoji: '🍲',
    name: 'Traditional Menudo',
    description: 'Rich and hearty hominy soup with tender meat and authentic spices',
  },
]

const features = [
  {
    icon: 'star_rate',
    title: 'Premium Quality',
    description: 'Only the finest ingredients sourced fresh daily for authentic taste',
  },
  {
    icon: 'schedule',
    title: 'Quick Service',
    description: 'Fast preparation without compromising on quality or taste',
  },
  {
    icon: 'people',
    title: 'Family Tradition',
    description: 'Over 30 years of heritage and family recipes passed down through generations',
  },
  {
    icon: 'thumb_up',
    title: 'Customer Favorite',
    description: 'Trusted by thousands of satisfied customers across the community',
  },
]

const categories = [
  {
    name: 'Tacos',
    emoji: '🌮',
    slug: 'tacos',
    count: 12,
  },
  {
    name: 'Burritos',
    emoji: '🫔',
    slug: 'burritos',
    count: 4,
  },
  {
    name: 'Quesadillas',
    emoji: '🌯',
    slug: 'quesadillas',
    count: 2,
  },
  {
    name: 'Tortas',
    emoji: '🥙',
    slug: 'tortas',
    count: 3,
  },
]

const selectItem = (item) => {
  selectedItem.value = item
  showItemDialog.value = true
}
</script>

<style scoped lang="scss">
.index-page {
  background: #f8f9fa;
}

// Hero Section
.hero-section {
  background: linear-gradient(135deg, #f39c12 0%, #e67e22 100%);
  color: white;
  padding: 6rem 2rem;
  position: relative;
  overflow: hidden;

  &::before {
    content: '';
    position: absolute;
    top: -50%;
    right: -10%;
    width: 500px;
    height: 500px;
    background: rgba(255, 255, 255, 0.1);
    border-radius: 50%;
    animation: float 6s ease-in-out infinite;
  }

  &::after {
    content: '';
    position: absolute;
    bottom: -30%;
    left: -10%;
    width: 300px;
    height: 300px;
    background: rgba(255, 255, 255, 0.05);
    border-radius: 50%;
    animation: float 8s ease-in-out infinite reverse;
  }
}

.hero-content {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
  position: relative;
  z-index: 1;
}

.hero-text {
  animation: slideInLeft 0.8s ease;
}

.hero-title {
  font-size: 3.5rem;
  font-weight: 800;
  margin: 0 0 1rem 0;
  line-height: 1.2;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
}

.hero-subtitle {
  font-size: 1.5rem;
  margin-bottom: 1rem;
  opacity: 0.95;
}

.hero-description {
  font-size: 1.1rem;
  margin-bottom: 2rem;
  opacity: 0.9;
  max-width: 500px;
}

.hero-buttons {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.btn-primary {
  background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%) !important;
  color: white !important;
  transition: all 0.3s ease;

  &:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(0, 0, 0, 0.3);
  }
}

.hero-image {
  animation: slideInRight 0.8s ease;
}

.hero-emoji {
  font-size: 8rem;
  text-align: center;
  animation: bounce 2s ease-in-out infinite;
}

// Featured Section
.featured-section {
  padding: 4rem 2rem;
  background: white;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.section-title {
  font-size: 2.5rem;
  font-weight: 800;
  text-align: center;
  margin-bottom: 3rem;
  background: linear-gradient(135deg, #f39c12 0%, #e67e22 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.featured-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.featured-card {
  background: white;
  border-radius: 12px;
  padding: 2rem;
  text-align: center;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
  cursor: pointer;
  border: 2px solid transparent;

  &:hover {
    transform: translateY(-8px);
    box-shadow: 0 12px 24px rgba(243, 156, 18, 0.2);
    border-color: #f39c12;

    .card-emoji {
      animation: bounce 0.6s ease;
    }
  }

  .card-emoji {
    font-size: 3.5rem;
    margin-bottom: 1rem;
  }

  h3 {
    font-size: 1.5rem;
    margin: 0 0 0.5rem 0;
    color: #2c3e50;
  }

  p {
    color: #666;
    margin-bottom: 1.5rem;
  }
}

// Why Us Section
.why-us-section {
  background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
  padding: 4rem 2rem;
  color: white;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.feature-card {
  text-align: center;
  animation: fadeInUp 0.8s ease both;

  &:nth-child(1) {
    animation-delay: 0.1s;
  }

  &:nth-child(2) {
    animation-delay: 0.2s;
  }

  &:nth-child(3) {
    animation-delay: 0.3s;
  }

  &:nth-child(4) {
    animation-delay: 0.4s;
  }

  .feature-icon {
    font-size: 3rem;
    color: #f39c12;
    margin-bottom: 1rem;
  }

  h3 {
    font-size: 1.3rem;
    margin: 0 0 0.5rem 0;
  }

  p {
    opacity: 0.9;
  }
}

// Categories Section
.categories-section {
  background: white;
  padding: 4rem 2rem;
}

.categories-showcase {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.5rem;
}

.category-card {
  background: linear-gradient(135deg, #fff5e6 0%, #ffe6cc 100%);
  border-radius: 12px;
  padding: 2rem;
  text-align: center;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
  cursor: pointer;

  &:hover {
    transform: translateY(-4px);
    box-shadow: 0 12px 24px rgba(243, 156, 18, 0.2);

    .category-emoji {
      animation: spin 0.6s ease;
    }
  }

  .category-emoji {
    font-size: 3rem;
    margin-bottom: 1rem;
  }

  h3 {
    font-size: 1.3rem;
    margin: 0 0 0.25rem 0;
    color: #2c3e50;
  }

  .category-count {
    color: #f39c12;
    font-size: 0.9rem;
    margin-bottom: 1rem;
  }

  .view-link {
    color: #e67e22;
    text-decoration: none;
    font-weight: 600;
    transition: color 0.3s ease;

    &:hover {
      color: #f39c12;
    }
  }
}

// CTA Section
.cta-section {
  background: linear-gradient(135deg, #f39c12 0%, #e67e22 100%);
  padding: 4rem 2rem;
  color: white;
}

.cta-content {
  max-width: 600px;
  margin: 0 auto;
  text-align: center;

  h2 {
    font-size: 2.5rem;
    margin-bottom: 1rem;
  }

  p {
    font-size: 1.1rem;
    margin-bottom: 2rem;
    opacity: 0.9;
  }
}

// Item Dialog
.item-dialog {
  .item-card {
    min-width: 400px;
  }

  .item-header {
    text-align: center;
    padding: 2rem !important;

    .item-emoji-large {
      font-size: 4rem;
      margin-bottom: 1rem;
    }

    .item-name {
      font-size: 1.5rem;
      font-weight: 600;
      color: #2c3e50;
    }
  }

  .item-body {
    color: #666;
  }
}

// Animations
@keyframes slideInLeft {
  from {
    opacity: 0;
    transform: translateX(-50px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes slideInRight {
  from {
    opacity: 0;
    transform: translateX(50px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes bounce {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-20px);
  }
}

@keyframes float {
  0%, 100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(20px);
  }
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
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

// Responsive
@media (max-width: 768px) {
  .hero-content {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .hero-title {
    font-size: 2rem;
  }

  .hero-emoji {
    font-size: 4rem;
  }

  .section-title {
    font-size: 1.8rem;
  }

  .hero-buttons {
    flex-direction: column;
  }

  .item-dialog {
    .item-card {
      min-width: 300px;
    }
  }
}
</style>
