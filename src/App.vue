<template>
  <main class="page">
    <section class="card" :class="{ submitted }" aria-live="polite">
      <template v-if="!submitted">
        <div class="icon-wrap" aria-hidden="true">
          <img src="../images/icon-star.svg" alt="" />
        </div>

        <h1>How did we do?</h1>
        <p>
          Please let us know how we did with your support request. All feedback is appreciated
          to help us improve our offering!
        </p>

        <div class="rating-list" role="group" aria-label="Choose a rating from 1 to 5">
          <button
            v-for="rating in ratings"
            :key="rating"
            class="rating-btn"
            :class="{ active: selectedRating === rating }"
            type="button"
            :aria-pressed="selectedRating === rating"
            :aria-label="`Rate ${rating}`"
            @click="selectedRating = rating"
          >
            {{ rating }}
          </button>
        </div>

        <button class="submit-btn" type="button" :disabled="selectedRating === null" @click="submit">
          Submit
        </button>
      </template>

      <template v-else>
        <img class="thank-you-illustration" src="../images/illustration-thank-you.svg" alt="Thank you" />
        <p class="selected-rating">You selected {{ selectedRating }} out of 5</p>
        <h2>Thank you!</h2>
        <p class="thank-you-message">
          We appreciate you taking the time to give a rating. If you ever need more support,
          don’t hesitate to get in touch!
        </p>
      </template>
    </section>
  </main>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      ratings: [1, 2, 3, 4, 5],
      selectedRating: null,
      submitted: false
    }
  },
  methods: {
    submit() {
      if (this.selectedRating !== null) {
        this.submitted = true
      }
    }
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Overpass:wght@400;700&display=swap');

:root {
  --orange-500: hsl(25, 97%, 53%);
  --white: hsl(0, 100%, 100%);
  --grey-500: hsl(217, 12%, 63%);
  --grey-900: hsl(213, 19%, 18%);
  --grey-950: hsl(216, 12%, 8%);
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: 'Overpass', sans-serif;
  font-size: 15px;
  background-color: var(--grey-950);
}

#app {
  min-height: 100vh;
}

.page {
  min-height: 100vh;
  display: grid;
  place-items: center;
  padding: 1.5rem;
}

.card {
  width: 100%;
  max-width: 25.75rem;
  background: radial-gradient(circle at top, hsl(215, 20%, 17%), hsl(215, 24%, 12%));
  border-radius: 1.75rem;
  padding: 2rem;
  color: var(--grey-500);
}

.icon-wrap {
  width: 3rem;
  height: 3rem;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background-color: hsl(214, 19%, 19%);
}

h1,
h2 {
  margin: 1.9rem 0 0.65rem;
  color: var(--white);
  font-size: 1.75rem;
  line-height: 1.1;
}

p {
  margin: 0;
  line-height: 1.55;
}

.rating-list {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
  margin-top: 1.65rem;
}

.rating-btn {
  width: 3.2rem;
  height: 3.2rem;
  border: none;
  border-radius: 50%;
  background-color: hsl(214, 19%, 19%);
  color: var(--grey-500);
  font: inherit;
  font-weight: 700;
  cursor: pointer;
  transition: background-color 0.2s ease, color 0.2s ease;
}

.rating-btn:hover {
  background-color: var(--orange-500);
  color: var(--grey-950);
}

.rating-btn:focus-visible,
.submit-btn:focus-visible {
  outline: 2px solid var(--orange-500);
  outline-offset: 2px;
}

.rating-btn.active {
  background-color: var(--white);
  color: var(--grey-950);
}

.submit-btn {
  width: 100%;
  margin-top: 2rem;
  border: none;
  border-radius: 9999px;
  padding: 0.9rem 1rem;
  background-color: var(--orange-500);
  color: var(--grey-950);
  font: inherit;
  font-size: 0.95rem;
  font-weight: 700;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.submit-btn:hover:not(:disabled) {
  background-color: var(--white);
}

.submit-btn:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

.card.submitted {
  text-align: center;
}

.thank-you-illustration {
  margin-top: 0.8rem;
  width: 10.2rem;
}

.selected-rating {
  display: inline-block;
  margin-top: 2rem;
  margin-bottom: 1.8rem;
  padding: 0.4rem 1rem;
  border-radius: 9999px;
  background-color: hsl(214, 19%, 19%);
  color: var(--orange-500);
}

.thank-you-message {
  margin-top: 0.5rem;
}

@media (max-width: 31.25rem) {
  .card {
    padding: 1.45rem;
    border-radius: 1rem;
    max-width: 21.2rem;
  }

  h1,
  h2 {
    font-size: 1.5rem;
    margin-top: 1.45rem;
  }

  .rating-list {
    gap: 0.75rem;
  }

  .rating-btn {
    width: 2.75rem;
    height: 2.75rem;
  }

  .submit-btn {
    margin-top: 1.5rem;
  }

  .selected-rating {
    margin-top: 1.55rem;
    margin-bottom: 1.2rem;
  }
}
</style>
