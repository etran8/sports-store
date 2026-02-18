# Sports Store E-Commerce

A modern, responsive e-commerce website for sporting goods built with React and Vite.

## Features

### 🛍️ Shopping Experience

- **Holiday Sale Page** - 10 featured products with 20% discount
- **Full Collection** - 40+ products across multiple categories
- **Quick View Modal** - Instant product details without page navigation
- **Smart Search** - Real-time product filtering
- **Category Navigation** - Filter by Footwear, Fitness, Tech, Weights, Swimming, and Accessories
- **Shopping Cart** - Add items with quantity tracking and feedback animations

### 🎨 Design Highlights

- Dynamic gradient banners with background images
- Unique banner designs for sale vs. collection pages
- Translucent glass-effect product cards
- Smooth animations and hover effects
- 5-column responsive grid layout
- Arrow-based pagination (10 items per page)

### 💰 Pricing

- **Sale Items**: Automatic 20% discount display with crossed-out original prices
- **Collection Items**: Regular pricing
- Real-time price calculations

### 📱 Pages

- **Shop** - Holiday sale with featured deals
- **Collection** - Complete product catalog with pagination
- **About** - Company information
- **Help** - FAQ and support
- **Contact** - Contact form and information

## Tech Stack

- **React 19.2.0** - UI framework
- **Vite 7.2.4** - Build tool and dev server
- **CSS3** - Custom styling with CSS variables
- **State Management** - React Context API for cart
- **Client-Side Routing** - Custom page navigation

## Project Structure

```
sports-store/
├── src/
│   ├── components/
│   │   ├── Banner.jsx          # Hero banner with page variants
│   │   ├── Footer.jsx          # Site footer with links
│   │   ├── Header.jsx          # Navigation and search
│   │   ├── ProductCard.jsx     # Product display card
│   │   ├── ProductDetailModal.jsx  # Quick view modal
│   │   └── Cart.jsx            # Shopping cart drawer
│   ├── pages/
│   │   ├── Shop.jsx            # Holiday sale page
│   │   ├── Collection.jsx      # Full catalog with pagination
│   │   ├── About.jsx           # About page
│   │   ├── Help.jsx            # Help/FAQ page
│   │   └── Contact.jsx         # Contact page
│   ├── context/
│   │   └── CartContext.jsx     # Cart state management
│   ├── data/
│   │   ├── products.json       # Sale products (10 items)
│   │   └── collection.json     # Collection products (40 items)
│   ├── App.jsx                 # Main app component
│   └── main.jsx                # App entry point
├── public/                     # Static assets
└── index.html                  # HTML template
```

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Clone the repository

```bash
git clone <repository-url>
cd sports-store
```

2. Install dependencies

```bash
npm install
```

3. Start the development server

```bash
npm run dev
```

4. Open your browser to `http://localhost:5173`

### Build for Production

```bash
npm run build
```

The built files will be in the `dist/` directory.

## Product Data Structure

Products are stored in JSON files with the following structure:

```json
{
  "id": "p001",
  "name": "Product Name",
  "sku": "SKU-CODE",
  "category": "Footwear",
  "price": 149.99,
  "currency": "USD",
  "stock": 50,
  "rating": 4.5,
  "images": ["image-url"],
  "description": "Product description",
  "tags": ["tag1", "tag2"],
  "colors": ["black", "white"],
  "sizes": ["M", "L", "XL"]
}
```

### Modifying Prices

- Edit `src/data/products.json` for sale items
- Edit `src/data/collection.json` for collection items
- Sale items automatically receive 20% discount

## Categories

- **Footwear** - Shoes for various sports
- **Fitness** - Training equipment and accessories
- **Tech** - Smart devices and wearables
- **Weights** - Strength training equipment
- **Swimming** - Pool and water sports gear
- **Accessories** - Bags, clothing, and extras

## Key Features Implementation

### Sale Pricing

Sale items (in `products.json`) automatically display:

- Original price with strikethrough
- 20% discounted price in accent color
- Calculated in `ProductCard.jsx`

### Pagination

Collection page uses client-side pagination:

- 10 items per page
- Arrow navigation (← and →)
- Disabled states on first/last page
- Resets to page 1 when filters change

### Category Filtering

- Only active on Collection page
- Shop page always shows all sale items
- Real-time filtering without page reload

### Add to Cart Feedback

- Visual counter badge (+1, +2, etc.)
- Pop animation on click
- Persistent across page navigation

## Customization

### Changing Colors

Edit CSS variables in `src/index.css`:

```css
:root {
  --accent: #646cff;
  --container-max: 1400px;
  /* ... more variables */
}
```

### Adding Products

Add new product objects to:

- `src/data/products.json` - for sale items
- `src/data/collection.json` - for collection items

### Banner Customization

Edit `src/components/Banner.jsx` to modify:

- Background images (Unsplash URLs)
- Text content
- Button actions
- Gradient colors in `Banner.css`

## License

This project is for educational purposes.

## Future Enhancements

- Backend integration for real inventory
- User authentication and accounts
- Payment processing
- Product reviews and ratings
- Wishlist functionality
- Order history
- Admin dashboard
