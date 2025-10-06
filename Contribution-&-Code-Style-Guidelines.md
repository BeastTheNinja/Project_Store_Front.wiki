# Contribution & Code Style Guidelines

## Code Style

- **JavaScript:** Use ES6 modules, arrow functions, and descriptive names.
- **SCSS:** Follow 7-1 architecture, use variables/mixins, and keep code DRY.

## Naming Conventions

- **JS modules:** lowercase with dashes (`product-card.js`)
- **SCSS partials:** underscore prefix, kebab-case (`_product-card.scss`)

## Adding Modules/Partials

1. JS: Add to `/js`, export/import functions, update main.js if needed.
2. SCSS: Add to correct folder, import in `style.scss`.

## Workflow for New Contributors

1. Fork and clone the repo.
2. Create a new branch for your feature/bugfix.
3. Write clear commit messages.
4. Open a pull request with a description of your changes.

## Manual QA/Testing Checklist

- [ ] Load products on homepage
- [ ] Add item to cart
- [ ] Remove item from cart
- [ ] Complete checkout flow
- [ ] Responsive on mobile/desktop

## Resources

- [DummyJSON docs](https://dummyjson.com/docs/products)
- [Figma Design](https://www.figma.com/design/V7xYAQwR7WYyfOyuqwG0tu/Store-Front?node-id=0-1)