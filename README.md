# GPU Galaxy - Graphics Card Webshop

A modern React webshop for buying graphics cards, built with Vite, TypeScript, and React Router.

## Project Structure

```
src/
├── components/        # Reusable UI components
│   ├── Header.tsx     # Navigation header with logo
│   ├── Header.css
│   ├── ProductCard.tsx # Individual GPU card component
│   └── ProductCard.css
├── pages/            # Page components
│   ├── ProductList.tsx # Main shop page with GPU grid
│   ├── ProductList.css
│   ├── Cart.tsx       # Shopping cart (in progress)
│   ├── ProductDetail.tsx # Single product detail (in progress)
├── data/             # Mock data and constants
│   └── products.ts    # Sample GPU data
├── types/            # TypeScript type definitions
│   └── index.ts       # GPU, CartItem, Cart interfaces
├── App.tsx           # Main app component with routing
├── App.css
├── main.tsx          # React entry point
└── index.css         # Global styles
```

## Key Features

- **Product Listing**: Browse available graphics cards in a responsive grid
- **Product Cards**: Display GPU specs (VRAM, CUDA Cores, Power)
- **Shopping Cart**: Add items to cart with quantity control
- **Navigation**: Header with logo and cart link
- **Responsive Design**: Mobile-friendly layout

## Tech Stack

- **Frontend**: React 18 with TypeScript
- **Build Tool**: Vite (fast dev server, optimized builds)
- **Routing**: React Router v6
- **Styling**: CSS modules
- **Development**: ESLint with TypeScript support

## Getting Started

### Prerequisites
- Node.js 16+ and npm

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

The app will be available at `http://localhost:5173`

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm preview
```

## Component Architecture

### Header Component
- Displays "GPU Galaxy" branding
- Navigation links to shop and cart
- Styled with dark theme (dark navy background)

### ProductCard Component
- Props: `product` (GPU interface) and `onAddToCart` callback
- Displays: Image, specs (VRAM, CUDA cores, power), price
- Quantity selector before adding to cart
- Disabled state for out-of-stock items

### ProductList Page
- Displays grid of all GPUs from mock data
- Manages cart state locally (should be moved to context/store)
- Passes GPUs to ProductCard components

## Type Definitions

```typescript
interface GPU {
  id: string
  name: string
  brand: string
  vram: number
  memory_type: string
  clock_speed: number
  cuda_cores: number
  power_consumption: number
  price: number
  stock: number
  image_url: string
  description: string
  release_date: string
}

interface CartItem {
  product: GPU
  quantity: number
}
```

## Future Enhancements

- [ ] Complete Cart page with checkout flow
- [ ] Product detail pages
- [ ] Global state management (Context API or Redux)
- [ ] Backend API integration
- [ ] User authentication
- [ ] Product search and filtering
- [ ] Wishlist feature
- [ ] Order history
- [ ] Payment integration

## Development Notes

- Mock product data is in `src/data/products.ts`
- All styling is CSS with BEM naming convention
- Components are functional components with hooks
- Color scheme: Dark navy (#1a1a2e) with neon accents (#00ff00, #ff6b6b)
