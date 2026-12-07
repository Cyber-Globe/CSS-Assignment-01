# ANSWERS.md

## 1. Selector types explained

**Element selector**: targets every instance of an HTML tag. `p { color: blue; }` styles all paragraphs.
**Class selector**: targets any element with a matching `class`, using a dot. Reusable across many elements. `.card { padding: 16px; }`
**ID selector**: targets the one element with a matching `id`, using `#`. IDs must be unique per page and have higher specificity than classes. `#header { background: black; }`
**Descendant selector** (a space): targets elements nested anywhere inside another, at any depth. `nav a { color: white; }`
**Child selector** (`>`): targets only direct children, one level down. `ul > li { list-style: none; }`
**Pseudo-class selector** (`:`): targets an element based on its state or position, not its markup. `a:hover { color: red; }`, `li:first-child { font-weight: bold; }`

Specificity (low to high): element, then class and pseudo-class, then ID.

## 2. Selectors used in my product section

Assumed HTML structure:

```html
<section id="products">
  <article>
    <h3>Laptop</h3>
    <p class="price">$800</p>
    <button>Buy</button>
  </article>
  <article class="featured">... Keyboard ...</article>
  <article>... Mouse ... <button disabled>Sold out</button></article>
</section>
```

## Target Selector Type

All products `#products article` ID + descendant
Product titles `#products h3` ID + descendant
Product prices `#products .price` ID + class
Featured product `.featured` Class
Featured product's button `.featured button` Class + descendant
Disabled button `button:disabled` Element + pseudo-class
First product `#products article:first-child` Pseudo-class
Last product `#products article:last-child` Pseudo-class
Hovered buttons `#products button:hover` Pseudo-class
First letter of titles `#products h3::first-letter` Pseudo-element

Note: `::first-letter` uses two colons because it is a pseudo-element, not a pseudo-class.

## 3. CSS Diner

I completed all CSS Diner levels. Screenshot: `screenshots/css-diner-complete.png`
