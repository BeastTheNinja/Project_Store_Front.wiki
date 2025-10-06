# JavaScript ES6 Module Structure

## Overview

This project uses ES6 modules for code organization and maintainability.

### Main Modules

- **api.js**  
  Handles all interactions with the DummyJSON API.
- **cart.js**  
  Manages cart logic, localStorage, and price calculations.
- **view.js**  
  Contains DOM rendering functions for product cards, product details, cart, and categories.
- **main.js**  
  Entry point; initializes the app and loads data.

## Example Module Skeleton

```javascript
// api.js
export async function getProducts() { /* ... */ }
export async function getCategories() { /* ... */ }
export async function getProductById(id) { /* ... */ }
export async function searchProducts(query) { /* ... */ }
```

```javascript
// cart.js
export function addToCart(product) { /* ... */ }
export function removeFromCart(productId) { /* ... */ }
export function getCartItems() { /* ... */ }
export function getCartTotal() { /* ... */ }
export function saveCart() { /* ... */ }
```

## Extending Modules

When adding a new feature or module:
- Create a new `.js` file in the `js/` directory.
- Export functions at the top level.
- Import only what you use.