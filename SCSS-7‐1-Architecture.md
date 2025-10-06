# SCSS 7-1 Architecture

This project uses the [7-1 architecture pattern](https://sass-guidelin.es/#the-7-1-pattern).

## Folder Structure

```
scss/
|– abstracts/   // _variables.scss, _mixins.scss, _functions.scss
|– base/        // _reset.scss, _typography.scss
|– components/  // _buttons.scss, _product-card.scss
|– layout/      // _header.scss, _footer.scss, _navigation.scss, _grid.scss
|– pages/       // _home.scss, _product.scss, _cart.scss
|– themes/      // _theme.scss
|– vendors/     // third-party styles
|– style.scss   // main SCSS file importing everything
```

## Example Partial

```scss
// _variables.scss
$primary-color: #3a86ff;
$secondary-color: #ffbe0b;
$accent-color: #fb5607;
$font-stack: 'Poppins', sans-serif;
$border-radius: 6px;
```

## Importing Partials

```scss
// style.scss
@import 'abstracts/variables';
@import 'base/typography';
@import 'components/product-card';
// ...
```

## Adding New Styles

- Place new component styles in `components/`
- Add new page styles to `pages/`
- Use variables and mixins from `abstracts/`