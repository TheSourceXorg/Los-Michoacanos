# Los Michoacanos Restaurant Website 🌮

A beautiful, interactive, and fully responsive restaurant website built with Vue 3 and Quasar Framework. Showcasing authentic Mexican cuisine with seamless user experience and stunning animations.

## 🎨 Features

### Pages

- **Home Page** - Hero section with calls-to-action, featured items, why choose us section, menu categories preview, and testimonials
- **Menu Page** - Interactive menu with searchable items, category filtering, and add-to-cart functionality
- **About Page** - Restaurant story, mission & vision, team members, statistics, and customer testimonials
- **Contact Page** - Contact form, location information, business hours, social media links, and FAQ section

### Interactive Features

- 🛒 **Shopping Cart** - Add items to cart with quantity controls, persistent storage via localStorage
- 🔍 **Menu Search** - Real-time search functionality across all menu items
- 🏷️ **Category Filtering** - Filter menu items by category (Tacos, Burritos, Quesadillas, etc.)
- 📱 **Responsive Design** - Fully responsive on mobile, tablet, and desktop
- ✨ **Smooth Animations** - Beautiful entrance animations, hover effects, and transitions
- 🎭 **Modern UI** - Clean, professional design with orange/gold accent colors

### Visual Effects

- Animated hero section with floating background elements
- Card hover effects with lift animations
- Smooth page transitions
- Rotation animations on brand icon
- Bounce animations on images
- Fade-in animations on page load
- Shimmer effects on hover
- Smooth scrolling navigation

## 🏗️ Project Structure

```
src/
├── assets/
│   └── menu.json          # Restaurant menu data
├── components/
│   ├── MenuItem.vue       # Individual menu item component
│   └── CartDrawer.vue     # Shopping cart drawer component
├── css/
│   ├── app.scss           # Global styles and animations
│   └── quasar.variables.scss
├── layouts/
│   └── MainLayout.vue     # Main layout with header and footer
├── pages/
│   ├── IndexPage.vue      # Home page
│   ├── MenuPage.vue       # Menu/catalog page
│   ├── AboutPage.vue      # About us page
│   ├── ContactPage.vue    # Contact and FAQ page
│   └── ErrorNotFound.vue  # 404 page
├── router/
│   ├── index.js           # Router configuration
│   └── routes.js          # Route definitions
│── App.vue                # Main app component
└── boot/                  # Boot files (includes)
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v20 or higher)
- pnpm (v10 or higher)

### Installation

1. Navigate to the project directory:

```bash
cd mexican-website/quasar-project
```

2. Install dependencies:

```bash
pnpm install
```

3. Start the development server:

```bash
pnpm dev
```

The website will be available at `http://localhost:5173` (or the port shown in your terminal)

## 📝 Build for Production

```bash
pnpm build
```

This creates an optimized production build in the `dist` folder.

## 🎨 Color Scheme

- **Primary Color**: #f39c12 (Orange)
- **Secondary Color**: #e67e22 (Dark Orange)
- **Dark Color**: #2c3e50 (Dark Blue-Gray)
- **Light Background**: #f8f9fa (Light Gray)
- **Text Color**: #333 (Dark Gray)

## 📦 Menu Structure

The menu is organized in `src/assets/menu.json` with the following categories:

- Tacos (12 items)
- Burritos (4 items)
- Quesadillas (2 items)
- Tortas (3 items)
- Menudo (1 item)
- Combinaciones (13 items)
- Sides (2 items)
- CarnesPorLibra (10 items)

Each item includes:

- Item name
- Price (some items have "Call for price")

## 🛍️ Cart Features

- Add items to cart with quantity selection
- Persistent cart storage using localStorage
- Real-time cart count badge on header
- Quantity adjustment in cart drawer
- Tax calculation (8%)
- Total price display
- Remove items from cart

## 🎯 Key Components

### MainLayout.vue

The main layout component includes:

- Header with navigation and cart button
- Mobile-responsive drawer menu
- Footer with hours, social links, and contact info
- Cart drawer integration

### IndexPage.vue (Home)

- Eye-catching hero section
- Featured items showcase
- Why choose us section
- Menu categories preview
- Call-to-action section
- Customer testimonials

### MenuPage.vue

- Searchable menu items
- Category filtering with chips
- Interactive menu cards
- Add to cart with quantity selection
- No results message
- Responsive grid layout

### AboutPage.vue

- Restaurant story section
- Mission, vision, and values
- Team member profiles
- Business statistics
- Customer testimonials
- Why choose us reasons

### ContactPage.vue

- Contact information section
- Contact form
- Location placeholder (map integration ready)
- Frequently asked questions (FAQ)
- Business hours
- Social media links

## 📱 Responsive Design

The website is fully responsive with breakpoints at:

- Desktop: 1200px+
- Tablet: 768px - 1199px
- Mobile: Below 768px

## ⚡ Performance Features

- Lazy loading of routes
- Optimized component structure
- Efficient CSS animations
- Minified production builds
- Fast page transitions

## 🔄 How to Customize

### Change Restaurant Name

Update in:

1. `src/layouts/MainLayout.vue` - `header-brand` section
2. `src/pages/IndexPage.vue` - `hero-title` and `hero-subtitle`
3. `src/assets/menu.json` - `restaurant` field

### Update Contact Information

Edit in `src/pages/ContactPage.vue`:

- Address
- Phone number
- Email
- Hours of operation

### Modify Menu Items

Edit `src/assets/menu.json` to add/remove/update menu items

### Change Colors

Update the SCSS variables in `src/css/app.scss`

## 🚀 Future Enhancements

- Online ordering integration
- Payment gateway (Stripe, PayPal)
- Email notification system
- Admin dashboard
- Customer reviews/ratings
- Photo gallery
- Multi-language support
- Dark mode toggle
- Real Google Maps integration
- Analytics tracking

## 📄 License

This project is open source and available for use.

## 👨‍💻 Development Tips

1. **Hot Module Replacement**: Changes to Vue files will hot-reload automatically
2. **Component Preview**: Use Quasar's dev tools to preview components
3. **Accessibility**: Use semantic HTML and ARIA labels
4. **Performance**: Minimize expensive re-renders with proper computed properties

## 🤝 Contributing

Feel free to fork and customize this website for your restaurant!

## 📞 Support

For issues or questions, please refer to:

- [Quasar Documentation](https://quasar.dev/)
- [Vue 3 Documentation](https://vuejs.org/)
- [Quasar Components](https://quasar.dev/vue-components)

---

**Enjoy your beautiful restaurant website! 🍽️✨**
