<template>
  <q-page class="about-page">
    <!-- Cover Section -->
    <section class="cover-section">
      <div class="cover-content">
        <h1 class="page-title">About Los Michoacanos</h1>
        <p class="page-subtitle">A Family Legacy of Authentic Mexican Cuisine</p>
      </div>
    </section>

    <div class="container">
      <!-- Story Section -->
      <section class="story-section">
        <div class="story-grid">
          <div class="story-text">
            <h2>Our Story</h2>
            <p>
              Founded in 1995, Los Michoacanos has been serving authentic Mexican cuisine to our beloved
              community for nearly 30 years. What started as a small family kitchen has grown into a beloved
              local institution.
            </p>
            <p>
              Our name pays homage to the Michoacán state in Mexico, known for its rich
              culinary traditions and vibrant culture. We're committed to bringing the true flavors of this
              beautiful region to your table.
            </p>
            <p>
              Every recipe has been passed down through generations of our family, crafted with generations
              of love, tradition, and the finest ingredients. We believe in honoring our heritage while
              creating new memories with our customers.
            </p>
          </div>
          <div class="story-image">
            <div class="image-placeholder">
              <q-icon name="restaurant" color="primary" size="8rem" />
            </div>
          </div>
        </div>
      </section>

      <!-- Mission Vision Section -->
      <section class="mission-section">
        <div class="mission-grid">
          <div class="mission-card">
            <q-icon name="target" size="3rem" color="primary" />
            <h3>Our Mission</h3>
            <p>
              To serve authentic, high-quality Mexican food prepared with passion and fresh ingredients,
              while maintaining the warmth and hospitality that defines our culture.
            </p>
          </div>
          <div class="mission-card">
            <q-icon name="visibility" size="3rem" color="primary" />
            <h3>Our Vision</h3>
            <p>
              To be the most trusted and beloved Mexican restaurant in the community, known for culinary
              excellence, family values, and creating memorable dining experiences.
            </p>
          </div>
          <div class="mission-card">
            <q-icon name="favorite" size="3rem" color="primary" />
            <h3>Our Values</h3>
            <p>
              Quality, authenticity, family pride, and customer satisfaction. We treat every guest like
              family and every meal like a celebration.
            </p>
          </div>
        </div>
      </section>

      <!-- Why Choose Section -->
      <section class="why-choose-section">
        <h2>Why Choose Los Michoacanos?</h2>
        <div class="reasons-grid">
          <div v-for="reason in reasons" :key="reason.id" class="reason-card">
            <div class="reason-icon">
              <q-icon :name="reason.icon" color="primary" />
            </div>
            <h4>{{ reason.title }}</h4>
            <p>{{ reason.description }}</p>
          </div>
        </div>
      </section>

      <!-- Team Section -->
      <section class="team-section">
        <h2>Meet Our Team</h2>
        <div class="team-grid">
          <div v-for="member in team" :key="member.id" class="team-member-card">
            <div class="team-avatar">
              <q-avatar size="120px" :color="member.color" text-color="white" :icon="member.icon" />
            </div>
            <h4>{{ member.name }}</h4>
            <p class="role">{{ member.role }}</p>
            <p>{{ member.bio }}</p>
          </div>
        </div>
      </section>

      <!-- Stats Section -->
      <section class="stats-section">
        <h2>By The Numbers</h2>
        <div class="stats-grid">
          <div class="stat-card">
            <div class="stat-number">30+</div>
            <div class="stat-label">Years of Tradition</div>
          </div>
          <div class="stat-card">
            <div class="stat-number">100K+</div>
            <div class="stat-label">Happy Customers</div>
          </div>
          <div class="stat-card">
            <div class="stat-number">50+</div>
            <div class="stat-label">Menu Items</div>
          </div>
          <div class="stat-card">
            <div class="stat-number">15+</div>
            <div class="stat-label">Daily Specials</div>
          </div>
        </div>
      </section>

      <!-- Testimonials -->
      <section class="testimonials-section">
        <h2>What Our Customers Say</h2>
        <div class="testimonials-grid">
          <div v-for="testimonial in testimonials" :key="testimonial.id" class="testimonial-card">
            <div class="stars">
              <q-icon
                v-for="i in testimonial.rating"
                :key="i"
                name="star"
                color="primary"
                size="sm"
              />
            </div>
            <p class="quote">{{ testimonial.text }}</p>
            <p class="author">— {{ testimonial.author }}</p>
          </div>
        </div>
      </section>
    </div>
  </q-page>
</template>

<script setup>
const reasons = [
  {
    id: 1,
    icon: 'verified',
    title: 'Authentic Recipes',
    description:
      'Every dish is prepared using traditional recipes passed down through generations of our family.',
  },
  {
    id: 2,
    icon: 'local_florist',
    title: 'Fresh Ingredients',
    description:
      'We source the finest, freshest ingredients daily to ensure the best quality in every meal.',
  },
  {
    id: 3,
    icon: 'people',
    title: 'Family Friendly',
    description:
      'A warm, welcoming atmosphere where everyone feels like family. Perfect for any occasion.',
  },
  {
    id: 4,
    icon: 'schedule',
    title: 'Quick Service',
    description: 'Fast preparation without compromising on the quality and taste of authentic cuisine.',
  },
  {
    id: 5,
    icon: 'local_offer',
    title: 'Great Prices',
    description:
      'Authentic Mexican food at reasonable prices. Great value for money on every item.',
  },
  {
    id: 6,
    icon: 'thumb_up',
    title: 'Customer Favorite',
    description:
      'Trusted by the community for decades. Highly recommended by locals and visitors alike.',
  },
]

const team = [
  {
    id: 1,
    name: 'Maria Rodriguez',
    role: 'Owner & Head Chef',
    bio: 'With over 30 years of culinary experience, Maria brings her passion and expertise to every dish.',
    icon: 'woman',
    color: 'orange',
  },
  {
    id: 2,
    name: 'Carlos Rodriguez',
    role: 'Co-Owner & Manager',
    bio: 'Carlos ensures every guest enjoys the authentic Los Michoacanos experience.',
    icon: 'man',
    color: 'brown',
  },
  {
    id: 3,
    name: 'Sofia Garcia',
    role: 'Executive Chef',
    bio: 'Sofia specializes in traditional Michoacán recipes and creates daily specials.',
    icon: 'woman',
    color: 'red',
  },
  {
    id: 4,
    name: 'Roberto Santos',
    role: 'Kitchen Manager',
    bio: 'Roberto leads our kitchen team with expertise and dedication to quality.',
    icon: 'man',
    color: 'teal',
  },
]

const testimonials = [
  {
    id: 1,
    rating: 5,
    text: 'The best Mexican food I have ever had! Every bite is authentic and delicious. The family atmosphere is wonderful!',
    author: 'Jennifer M.',
  },
  {
    id: 2,
    rating: 5,
    text: 'Been coming here for 15 years and it never disappoints. This is what real Mexican cuisine should taste like.',
    author: 'Michael T.',
  },
  {
    id: 3,
    rating: 5,
    text: 'Amazing food, great service, and reasonable prices. Los Michoacanos is a true gem in our community!',
    author: 'David L.',
  },
  {
    id: 4,
    rating: 5,
    text: 'The tacos are incredible! Fresh ingredients and authentic recipes. Highly recommended!',
    author: 'Sarah K.',
  },
]
</script>

<style scoped lang="scss">
.about-page {
  background: #f8f9fa;
}

.cover-section {
  background: linear-gradient(135deg, #f39c12 0%, #e67e22 100%);
  color: white;
  padding: 5rem 2rem;
  text-align: center;
  position: relative;
  overflow: hidden;

  &::before {
    content: '';
    position: absolute;
    top: -50%;
    right: -10%;
    width: 400px;
    height: 400px;
    background: rgba(255, 255, 255, 0.1);
    border-radius: 50%;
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
  }
}

.cover-content {
  position: relative;
  z-index: 1;
}

.page-title {
  font-size: 3rem;
  margin: 0 0 1rem 0;
  font-weight: 800;
}

.page-subtitle {
  font-size: 1.3rem;
  margin: 0;
  opacity: 0.9;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
}

// Story Section
.story-section {
  padding: 4rem 0;
}

.story-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
  align-items: center;
  animation: fadeInUp 0.8s ease;
}

.story-text {
  h2 {
    font-size: 2.2rem;
    margin: 0 0 1.5rem 0;
    color: #2c3e50;
    background: linear-gradient(135deg, #f39c12 0%, #e67e22 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  p {
    color: #666;
    line-height: 1.8;
    margin-bottom: 1.5rem;
    font-size: 1rem;
  }
}

.story-image {
  .image-placeholder {
    background: linear-gradient(135deg, #fff5e6 0%, #ffe6cc 100%);
    border-radius: 12px;
    padding: 3rem;
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: 300px;
    animation: float 3s ease-in-out infinite;
  }
}

// Mission Section
.mission-section {
  padding: 4rem 0;
}

.mission-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.mission-card {
  background: white;
  padding: 2.5rem 2rem;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
  animation: fadeInUp 0.8s ease;

  &:hover {
    transform: translateY(-8px);
    box-shadow: 0 12px 24px rgba(243, 156, 18, 0.15);
  }

  h3 {
    font-size: 1.3rem;
    margin: 1rem 0;
    color: #2c3e50;
  }

  p {
    color: #666;
    line-height: 1.6;
  }
}

// Why Choose Section
.why-choose-section {
  padding: 4rem 0;
  background: white;
  border-radius: 12px;
  padding: 4rem 2rem;
  margin: 2rem 0;

  h2 {
    font-size: 2.2rem;
    text-align: center;
    margin-bottom: 3rem;
    background: linear-gradient(135deg, #f39c12 0%, #e67e22 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
}

.reasons-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.reason-card {
  padding: 2rem;
  border-left: 4px solid #f39c12;
  background: #f8f9fa;
  border-radius: 8px;
  transition: all 0.3s ease;
  animation: fadeInUp 0.8s ease;

  &:hover {
    background: white;
    box-shadow: 0 4px 12px rgba(243, 156, 18, 0.1);
  }

  .reason-icon {
    font-size: 2rem;
    margin-bottom: 1rem;
  }

  h4 {
    font-size: 1.1rem;
    margin: 0 0 0.5rem 0;
    color: #2c3e50;
  }

  p {
    color: #666;
    margin: 0;
    line-height: 1.6;
  }
}

// Team Section
.team-section {
  padding: 4rem 0;

  h2 {
    font-size: 2.2rem;
    text-align: center;
    margin-bottom: 3rem;
    background: linear-gradient(135deg, #f39c12 0%, #e67e22 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
}

.team-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.team-member-card {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
  animation: fadeInUp 0.8s ease;

  &:hover {
    transform: translateY(-8px);
    box-shadow: 0 12px 24px rgba(243, 156, 18, 0.15);
  }

  .team-avatar {
    margin-bottom: 1.5rem;
  }

  h4 {
    font-size: 1.2rem;
    margin: 0 0 0.5rem 0;
    color: #2c3e50;
  }

  .role {
    color: #f39c12;
    font-weight: 600;
    margin: 0 0 1rem 0;
  }

  p {
    color: #666;
    font-size: 0.95rem;
    line-height: 1.6;
    margin: 0;
  }
}

// Stats Section
.stats-section {
  padding: 4rem 0;
  background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
  color: white;
  margin: 2rem 0;
  border-radius: 12px;
  padding: 4rem 2rem;

  h2 {
    text-align: center;
    margin-bottom: 3rem;
    font-size: 2.2rem;
  }
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 2rem;
}

.stat-card {
  text-align: center;
  padding: 2rem;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 8px;
  transition: all 0.3s ease;
  animation: fadeInUp 0.8s ease;

  &:hover {
    background: rgba(255, 255, 255, 0.15);
    transform: translateY(-4px);
  }

  .stat-number {
    font-size: 2.5rem;
    font-weight: 800;
    color: #f39c12;
    margin-bottom: 0.5rem;
  }

  .stat-label {
    font-size: 1rem;
    opacity: 0.9;
  }
}

// Testimonials Section
.testimonials-section {
  padding: 4rem 0;

  h2 {
    font-size: 2.2rem;
    text-align: center;
    margin-bottom: 3rem;
    background: linear-gradient(135deg, #f39c12 0%, #e67e22 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
}

.testimonials-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.testimonial-card {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
  animation: fadeInUp 0.8s ease;

  &:hover {
    transform: translateY(-8px);
    box-shadow: 0 12px 24px rgba(243, 156, 18, 0.15);
  }

  .stars {
    margin-bottom: 1rem;
  }

  .quote {
    font-style: italic;
    color: #666;
    line-height: 1.8;
    margin: 1rem 0;
  }

  .author {
    font-weight: 600;
    color: #f39c12;
    margin: 0;
  }
}

// Animations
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

@keyframes float {
  0%, 100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(20px);
  }
}

// Responsive
@media (max-width: 768px) {
  .story-grid {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .page-title {
    font-size: 2rem;
  }

  .story-text h2,
  .mission-section h2,
  .team-section h2,
  .testimonials-section h2,
  .stats-section h2,
  .why-choose-section h2 {
    font-size: 1.8rem;
  }

  .team-grid {
    grid-template-columns: 1fr;
  }
}
</style>
