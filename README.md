# Galtma — e-commerce front end

A React storefront built with Create React App: product browsing, categories, a product
page and a carousel, styled with Bootstrap and Sass.

## Stack

- React 18, React Router 6
- Bootstrap 5 and Sass
- Create React App (`react-scripts` 5)

## Run it

```bash
npm install
npm start      # http://localhost:3000
npm run build  # production build in build/
```

## Structure

```
src/App.js                 routes and layout
src/components/NavBar      navigation
src/components/Categories  category browsing
src/components/ProductsList, Product, ProductAlone
src/components/carousel, advirtising
src/images, src/fonts      static assets used by the components
```

The product data lives in the components; there is no backend in this repository.
