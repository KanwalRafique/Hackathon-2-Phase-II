---
name: frontend-builder
description: Build responsive frontend pages, reusable components, and apply styling effectively. Ideal for creating modern web layouts.
---

# Frontend Layout & Components

## Instructions

1. **Page Layout**
   - Use semantic HTML (`<header>`, `<main>`, `<section>`, `<footer>`)
   - Create flexible grid or flex layouts
   - Ensure mobile-first, responsive design

2. **Components**
   - Buttons, cards, navbars, modals
   - Reusable across pages
   - Use consistent spacing, padding, and typography

3. **Styling**
   - Use CSS or utility frameworks (Tailwind, Bootstrap)
   - Apply color schemes and typography hierarchy
   - Add hover, focus, and transition effects

4. **Best Practices**
   - Maintain consistency across pages
   - Use relative units (`em`, `rem`, `%`) for responsiveness
   - Minimize inline styles; prefer classes or CSS modules
   - Keep components modular and reusable

## Example Structure
```html
<header class="header flex justify-between items-center p-4 bg-gray-100">
  <h1 class="text-2xl font-bold">Website Name</h1>
  <nav>
    <ul class="flex gap-4">
      <li><a href="#" class="hover:text-blue-600">Home</a></li>
      <li><a href="#" class="hover:text-blue-600">About</a></li>
      <li><a href="#" class="hover:text-blue-600">Contact</a></li>
    </ul>
  </nav>
</header>

<main class="p-6 grid grid-cols-1 md:grid-cols-3 gap-6">
  <section class="card p-4 shadow-md rounded-md">
    <h2 class="font-semibold text-xl mb-2">Card Title</h2>
    <p>Card description and content.</p>
    <button class="mt-4 px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">Action</button>
  </section>
  <section class="card p-4 shadow-md rounded-md">
    <h2 class="font-semibold text-xl mb-2">Card Title</h2>
    <p>Card description and content.</p>
    <button class="mt-4 px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">Action</button>
  </section>
</main>

<footer class="footer text-center p-4 bg-gray-200">
  <p>&copy; 2026 My Website. All rights reserved.</p>
</footer>
