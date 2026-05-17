# Frontend Mentor - Interactive rating component solution

This is a solution to the [Interactive rating component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/interactive-rating-component-koxpeBUmI). The app allows users to select a rating from 1 to 5 and submit it to see a thank-you state.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Getting started](#getting-started)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the app depending on their device's screen size
- See hover states for all interactive elements on the page
- Select and submit a number rating
- See the "Thank you" card state after submitting a rating

### Screenshot

![](./preview.jpg)

### Links

- Solution URL: Coming soon
- Live Site URL: Coming soon

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid (for page centering)
- Mobile-first workflow
- [Vue 3](https://vuejs.org/) - JavaScript framework
- [Vue CLI](https://cli.vuejs.org/) - Project tooling and build system

### What I learned

This project helped reinforce clean state-driven UI in Vue. The component switches between two card states (rating and thank-you) based on a single submission flag, which keeps rendering logic simple and easy to maintain.

I also practiced building accessible interactive controls by:

- Using button elements for rating choices
- Exposing selection with `aria-pressed`
- Grouping controls with `role="group"` and an accessible label
- Preventing submission until a valid rating is selected

Example from the implementation:

```vue
<button
  v-for="rating in ratings"
  :key="rating"
  class="rating-btn"
  :class="{ active: selectedRating === rating }"
  type="button"
  :aria-pressed="selectedRating === rating"
  @click="selectedRating = rating"
>
  {{ rating }}
</button>
```

### Continued development

In future projects, I want to focus on:

- Adding smoother UI transitions between component states
- Improving keyboard-only interaction flow further
- Writing component tests for user interactions (selection and submit paths)

### Useful resources

- [Frontend Mentor challenge page](https://www.frontendmentor.io/challenges/interactive-rating-component-koxpeBUmI) - Official requirements and design references
- [Vue documentation](https://vuejs.org/guide/introduction.html) - Helped with component structure and reactivity patterns
- [MDN Web Docs - `aria-pressed`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-pressed) - Useful for accessible toggle-like buttons

### AI Collaboration

No AI used.

## Getting started

### Project setup

```bash
npm install
```

### Compiles and hot-reloads for development

```bash
npm run serve
```

### Compiles and minifies for production

```bash
npm run build
```

### Lints and fixes files

```bash
npm run lint
```

## Author

- Frontend Mentor - [@rafi983](https://www.frontendmentor.io/profile/rafi983)

## Acknowledgments

Thanks to Frontend Mentor for the challenge design and project brief.
