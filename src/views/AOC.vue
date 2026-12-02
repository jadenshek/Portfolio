<template>
  <div class="aoc">
    <div class="section-inner">
      <header class="aoc-header">
        <router-link class="home-link" to="/">Back to home</router-link>
        <p class="eyebrow">{{ year }} / Day {{ day }}</p>
        <h1>Advent of Code</h1>
        <h2 v-if="entry" class="puzzle-title"><a class = "title" :href="entry.url" target="_blank">{{ entry.title }}</a></h2>
        <p v-if="entry && entry.brief" class="entry-text">{{ entry.brief }}</p>
      </header>

      <div v-if="entry" class="entry-grid">
        <section
          class="entry-card full-width"
          aria-labelledby="spoiler-free-heading"
        >
          <h2 id="spoiler-free-heading">Spoiler-free commentary</h2>
          <p class="entry-text">
            {{ entry.spoiler_free_commentary || "No commentary yet." }}
          </p>
        </section>
         <section
          class="entry-card full-width"
          aria-labelledby="spoiler-heading"
        >
          <h2 id="spoiler-heading">Spoiler commentary</h2>
          <p class="spoiler-note">This section may reveal puzzle solutions.</p>
          <button
            type="button"
            :aria-expanded="showSpoilers"
            aria-controls="spoiler-commentary"
            @click="showSpoilers = !showSpoilers"
          >
            {{ showSpoilers ? "Hide" : "Reveal" }} spoiler commentary
          </button>
          <p v-if="showSpoilers" id="spoiler-commentary" class="entry-text">
            {{ entry.commentary || "No commentary yet." }}
          </p>
        </section>

        <section class="entry-card" aria-labelledby="part-one-heading">
          <h2 id="part-one-heading">Part one</h2>
          <button
            type="button"
            :aria-expanded="showPartOne"
            aria-controls="part-one-answer"
            @click="showPartOne = !showPartOne"
          >
            {{ showPartOne ? "Hide" : "Reveal" }} part one answer
          </button>
          <p v-if="showPartOne" id="part-one-answer" class="entry-text">
            {{ entry.part_one ?? "No answer yet." }}
          </p>
        </section>

        <section class="entry-card" aria-labelledby="part-two-heading">
          <h2 id="part-two-heading">Part two</h2>
          <button
            type="button"
            :aria-expanded="showPartTwo"
            aria-controls="part-two-answer"
            @click="showPartTwo = !showPartTwo"
          >
            {{ showPartTwo ? "Hide" : "Reveal" }} part two answer
          </button>
          <p v-if="showPartTwo" id="part-two-answer" class="entry-text">
            {{ entry.part_two ?? "No answer yet." }}
          </p>
        </section>
        <section class="entry-card full-width">
            <h2 class="github-link-heading">Github Solution</h2>
            <p> <a  class="github-link" :href="entry.github" target="_blank">Solution</a></p>
        </section>
       
      </div>
      <p v-else class="entry-card">
        No Advent of Code entry found for this year and day.
      </p>
    </div>
  </div>
</template>

<script>
import entries from "@/assets/api/aoc.json";

export default {
  name: "AOCPage",
  props: {
    year: { type: String, required: true },
    day: { type: String, required: true },
  },
  data() {
    return {
      showPartOne: false,
      showPartTwo: false,
      showSpoilers: false,
    };
  },
  computed: {
    entry() {
      return entries.find(
        (entry) =>
          entry.year === Number(this.year) && entry.day === Number(this.day)
      );
    },
  },
  watch: {
    entry() {
      this.showPartOne = false;
      this.showPartTwo = false;
      this.showSpoilers = false;
    },
  },
};
</script>

<style scoped>
.aoc {
  min-height: 80svh;
  padding-block: clamp(2rem, 5vw, 4rem);
  background: linear-gradient(#fff, #d7ecc9);
  color: #476039;
  text-align: left;
}

.aoc > .section-inner {
  max-width: 1100px;
}

.aoc-header {
  margin-bottom: 2.5rem;
}

.home-link {
  display: inline-flex;
  align-items: center;
  min-height: 44px;
  color: #476039;
  text-decoration: underline;
  text-underline-offset: 0.25em;
}

.home-link:hover {
  color: #2c3e50;
}

.eyebrow {
  margin-top: 2rem;
  color: #476039;
  font-family: montserrat-semiBold, sans-serif;
  font-size: 0.875rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
}

h1 {
  margin-block: 0.75rem;
  font-family: montserrat-bold, sans-serif;
  font-size: clamp(2rem, 5vw, 3rem);
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

.puzzle-title {
  margin-block: 1rem;
  font-family: montserrat-light, sans-serif;
  font-size: clamp(1.25rem, 3vw, 1.75rem);
}

.entry-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1.5rem;
}

.entry-card {
  min-width: 0;
  margin: 0;
  padding: clamp(1.25rem, 3vw, 2rem);
  background: #fff;
  border: 2px solid #657f56;
  border-top-width: 8px;
  border-radius: 10px;
}

.full-width {
  grid-column: 1 / -1;
}

.entry-card h2 {
  margin: 0 0 1.25rem;
  color: #a85e06;
  font-family: montserrat-semiBold, sans-serif;
  font-size: clamp(1.1rem, 2.5vw, 1.4rem);
  letter-spacing: 0.1em;
  text-transform: uppercase;
}

p {
  color: #2c3e50;
  font-size: 1rem;
  line-height: 1.75;
  letter-spacing: 0.025em;
}

.spoiler-note {
  margin-block: 0 1.25rem;
}

.entry-text {
  white-space: pre-wrap;
}

h1,
h2,
.entry-text {
  overflow-wrap: anywhere;
}

.entry-card .entry-text {
  margin-block: 1.25rem 0;
}

button {
  min-height: 44px;
  max-width: 100%;
  padding: 0.75rem 1.25rem;
  border: 2px solid #476039;
  border-radius: 6px;
  background: #476039;
  color: #fff;
  cursor: pointer;
  font: inherit;
  line-height: 1.5;
}

button:hover {
  background: #d7ecc9;
  color: #476039;
}

button:focus-visible,
.home-link:focus-visible {
  outline: 3px solid #a85e06;
  outline-offset: 4px;
}

@media screen and (max-width: 600px) {
  .entry-grid {
    grid-template-columns: minmax(0, 1fr);
  }
}

.title, .github-link{
    color:#476039
}

.title:hover, .github-link:hover{
    color:#a85e06
}
</style>
