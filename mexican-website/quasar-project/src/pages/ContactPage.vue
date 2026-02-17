<template>
  <q-page class="contact-page">
    <!-- Header -->
    <section class="contact-header">
      <h1>Get In Touch</h1>
      <p>We'd love to hear from you!</p>
    </section>

    <div class="container">
      <div class="contact-content">
        <!-- Contact Info -->
        <div class="contact-info">
          <div class="info-section">
            <h2>Contact Information</h2>

            <div class="info-card">
              <q-icon name="location_on" color="primary" size="2rem" />
              <div class="card-content">
                <h3>Address</h3>
                <p>123 Main Street</p>
                <p>Your City, State 12345</p>
              </div>
            </div>

            <div class="info-card">
              <q-icon name="phone" color="primary" size="2rem" />
              <div class="card-content">
                <h3>Phone</h3>
                <p>
                  <a href="tel:+15551234567">(555) 123-4567</a>
                </p>
                <p>Mon-Sun: 10am - 9pm</p>
              </div>
            </div>

            <div class="info-card">
              <q-icon name="email" color="primary" size="2rem" />
              <div class="card-content">
                <h3>Email</h3>
                <p>
                  <a href="mailto:info@losmichoacanos.com">info@losmichoacanos.com</a>
                </p>
                <p>Response time: Within 24 hours</p>
              </div>
            </div>

            <div class="info-card">
              <q-icon name="schedule" color="primary" size="2rem" />
              <div class="card-content">
                <h3>Hours</h3>
                <p>Monday - Thursday: 10am - 9pm</p>
                <p>Friday - Saturday: 10am - 10pm</p>
                <p>Sunday: 10am - 8pm</p>
              </div>
            </div>

            <!-- Social Media -->
            <div class="social-section">
              <h3>Follow Us</h3>
              <div class="social-links">
                <a href="#" class="social-link facebook">
                  <q-icon name="fab fa-facebook-f" />
                </a>
                <a href="#" class="social-link instagram">
                  <q-icon name="fab fa-instagram" />
                </a>
                <a href="#" class="social-link twitter">
                  <q-icon name="fab fa-twitter" />
                </a>
                <a href="#" class="social-link tiktok">
                  <q-icon name="fab fa-tiktok" />
                </a>
              </div>
            </div>
          </div>
        </div>

        <!-- Contact Form -->
        <div class="contact-form-section">
          <h2>Send us a Message</h2>
          <form @submit.prevent="submitForm" class="form">
            <div class="form-group">
              <label for="name">Name</label>
              <input
                id="name"
                v-model="form.name"
                type="text"
                placeholder="Your Name"
                required
              />
            </div>

            <div class="form-group">
              <label for="email">Email</label>
              <input
                id="email"
                v-model="form.email"
                type="email"
                placeholder="your@email.com"
                required
              />
            </div>

            <div class="form-group">
              <label for="phone">Phone (Optional)</label>
              <input
                id="phone"
                v-model="form.phone"
                type="tel"
                placeholder="(555) 123-4567"
              />
            </div>

            <div class="form-group">
              <label for="subject">Subject</label>
              <select v-model="form.subject" id="subject" required>
                <option value="">Select a subject</option>
                <option value="order">Order Inquiry</option>
                <option value="feedback">Feedback</option>
                <option value="event">Event Catering</option>
                <option value="partnership">Partnership</option>
                <option value="other">Other</option>
              </select>
            </div>

            <div class="form-group">
              <label for="message">Message</label>
              <textarea
                id="message"
                v-model="form.message"
                placeholder="Tell us what's on your mind..."
                rows="5"
                required
              ></textarea>
            </div>

            <button type="submit" class="submit-btn">
              Send Message
            </button>
          </form>
        </div>
      </div>

      <!-- Map Section -->
      <div class="map-section">
        <h2>Find Us</h2>
        <div class="map-placeholder">
          <q-icon name="location_on" size="4rem" color="primary" />
          <p>Our Location Map</p>
          <p class="subtitle">Visit us at our restaurant location</p>
        </div>
      </div>

      <!-- FAQ Section -->
      <div class="faq-section">
        <h2>Frequently Asked Questions</h2>
        <div class="faq-list">
          <div v-for="faq in faqs" :key="faq.id" class="faq-item">
            <q-expansion-item
              :label="faq.question"
              header-class="faq-header"
              expand-separator
            >
              <p class="faq-answer">{{ faq.answer }}</p>
            </q-expansion-item>
          </div>
        </div>
      </div>
    </div>

    <!-- Success Message -->
    <q-snackbar
      v-model="showSuccess"
      color="positive"
      position="top"
      auto-close
      :timeout="3000"
    >
      <div class="success-message">
        <q-icon name="check_circle" class="q-mr-md" />
        <span>{{ successMessage }}</span>
      </div>
    </q-snackbar>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({
  name: '',
  email: '',
  phone: '',
  subject: '',
  message: '',
})

const showSuccess = ref(false)
const successMessage = ref('')

const faqs = [
  {
    id: 1,
    question: 'Do you offer delivery?',
    answer:
      'Yes, we offer delivery through popular platforms. You can also call us directly to place a delivery order.',
  },
  {
    id: 2,
    question: 'Can I place a catering order for events?',
    answer:
      'Absolutely! We offer catering services for parties, corporate events, and special occasions. Please contact us for details and pricing.',
  },
  {
    id: 3,
    question: 'What are your payment methods?',
    answer:
      'We accept cash, all major credit cards, and digital payment methods like Apple Pay and Google Pay.',
  },
  {
    id: 4,
    question: 'Do you have vegetarian options?',
    answer:
      'Yes! We offer several vegetarian dishes including bean tacos, cheese quesadillas, and vegetable combinations.',
  },
  {
    id: 5,
    question: 'How long does it take to prepare an order?',
    answer:
      'Typical orders are ready in 15-20 minutes. Larger orders or catering may take longer. We can provide estimates when you call.',
  },
  {
    id: 6,
    question: 'Do you accommodate dietary restrictions?',
    answer:
      'Yes, we can accommodate many dietary needs including gluten-free, dairy-free, and spicy/non-spicy preferences. Please let us know when ordering.',
  },
]

const submitForm = async () => {
  // Simulate form submission
  console.log('Form submitted:', form.value)

  // Show success message
  successMessage.value = `Thank you, ${form.value.name}! We've received your message and will get back to you soon.`
  showSuccess.value = true

  // Reset form
  form.value = {
    name: '',
    email: '',
    phone: '',
    subject: '',
    message: '',
  }
}
</script>

<style scoped lang="scss">
.contact-page {
  background: #f8f9fa;
}

.contact-header {
  background: linear-gradient(135deg, #f39c12 0%, #e67e22 100%);
  color: white;
  padding: 4rem 2rem;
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

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
}

.contact-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
  margin: 3rem 0;
  animation: fadeIn 0.5s ease;
}

// Info Section
.contact-info {
  .info-section h2 {
    font-size: 1.8rem;
    margin-bottom: 2rem;
    color: #2c3e50;
  }
}

.info-card {
  display: flex;
  gap: 1.5rem;
  padding: 1.5rem;
  background: white;
  border-radius: 12px;
  margin-bottom: 1.5rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
  animation: fadeInLeft 0.5s ease;

  &:hover {
    transform: translateX(10px);
    box-shadow: 0 8px 16px rgba(243, 156, 18, 0.1);
  }

  .card-content {
    flex: 1;

    h3 {
      font-size: 1.1rem;
      margin: 0 0 0.5rem 0;
      color: #2c3e50;
    }

    p {
      margin: 0.25rem 0;
      color: #666;

      a {
        color: #f39c12;
        text-decoration: none;
        transition: color 0.3s ease;

        &:hover {
          color: #e67e22;
        }
      }
    }
  }
}

.social-section {
  margin-top: 2rem;

  h3 {
    font-size: 1.1rem;
    margin-bottom: 1rem;
    color: #2c3e50;
  }
}

.social-links {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.social-link {
  width: 50px;
  height: 50px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: all 0.3s ease;
  color: white;
  text-decoration: none;

  &.facebook {
    background: #3b5998;

    &:hover {
      transform: translateY(-4px);
      background: #2d4373;
    }
  }

  &.instagram {
    background: #e4405f;

    &:hover {
      transform: translateY(-4px);
      background: #c41f4e;
    }
  }

  &.twitter {
    background: #1da1f2;

    &:hover {
      transform: translateY(-4px);
      background: #1a91da;
    }
  }

  &.tiktok {
    background: #000;

    &:hover {
      transform: translateY(-4px);
      background: #333;
    }
  }
}

// Form Section
.contact-form-section {
  animation: fadeInRight 0.5s ease;

  h2 {
    font-size: 1.8rem;
    margin-bottom: 2rem;
    color: #2c3e50;
  }
}

.form {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.form-group {
  margin-bottom: 1.5rem;

  label {
    display: block;
    margin-bottom: 0.5rem;
    font-weight: 600;
    color: #2c3e50;
  }

  input,
  select,
  textarea {
    width: 100%;
    padding: 0.75rem;
    border: 1px solid #ddd;
    border-radius: 8px;
    font-size: 1rem;
    font-family: inherit;
    transition: all 0.3s ease;

    &:focus {
      outline: none;
      border-color: #f39c12;
      box-shadow: 0 0 0 3px rgba(243, 156, 18, 0.1);
    }
  }

  textarea {
    resize: vertical;
  }
}

.submit-btn {
  width: 100%;
  padding: 1rem;
  background: linear-gradient(135deg, #f39c12 0%, #e67e22 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;

  &:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 16px rgba(243, 156, 18, 0.3);
  }

  &:active {
    transform: translateY(0);
  }
}

// Map Section
.map-section {
  margin: 4rem 0;

  h2 {
    font-size: 1.8rem;
    text-align: center;
    margin-bottom: 2rem;
    color: #2c3e50;
  }
}

.map-placeholder {
  background: #e8f5e9;
  border-radius: 12px;
  padding: 4rem 2rem;
  text-align: center;
  color: #666;

  p {
    margin: 0.5rem 0;
    font-size: 1.1rem;

    &.subtitle {
      opacity: 0.7;
      font-size: 0.95rem;
    }
  }
}

// FAQ Section
.faq-section {
  margin: 4rem 0 3rem 0;

  h2 {
    font-size: 1.8rem;
    text-align: center;
    margin-bottom: 2rem;
    color: #2c3e50;
  }
}

.faq-list {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.faq-item {
  border-bottom: 1px solid #eee;

  &:last-child {
    border-bottom: none;
  }

  .faq-header {
    padding: 1.5rem;
    font-weight: 600;
    color: #2c3e50;
    transition: all 0.3s ease;

    &:hover {
      background: #f8f9fa;
    }
  }

  .faq-answer {
    color: #666;
    line-height: 1.8;
  }
}

// Success Message
.success-message {
  display: flex;
  align-items: center;
}

// Animations
@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@keyframes fadeInLeft {
  from {
    opacity: 0;
    transform: translateX(-30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes fadeInRight {
  from {
    opacity: 0;
    transform: translateX(30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

// Responsive
@media (max-width: 768px) {
  .contact-content {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .contact-header h1 {
    font-size: 1.8rem;
  }

  .info-card,
  .contact-form-section h2,
  .faq-section h2,
  .map-section h2 {
    font-size: 1rem;
  }

  .submit-btn {
    padding: 0.75rem;
  }
}
</style>
