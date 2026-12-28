<template>
  <div class="typed">
    <!-- Visual typewriter. Hidden from assistive tech: the live region below
         announces each whole phrase once instead of every keystroke. The
         link is mouse-only (tabindex -1) because the same destinations are
         reachable as the project cards right below. -->
    <!-- Every phrase, invisible, stacked in the same grid cell: the cell is
         always as tall as the longest phrase at the current width/language,
         so the panel never resizes while typing. -->
    <span v-for="(s, k) in phrases" :key="k" class="cell off" aria-hidden="true">{{ textOf(s) }}</span>
    <!-- The whole phrase is always laid out, with the part not typed yet
         invisible, so the text stays still while it's being typed. -->
    <span class="cell now" aria-hidden="true">
      <template v-for="(p, k) in parts">
        <component :is="p.tag" v-if="p.on" :key="'on' + k" v-bind="p.attrs">{{ p.on }}</component>
        <span v-if="p.caret" :key="'caret' + k" class="caret"></span>
        <span v-if="p.off" :key="'off' + k" class="off">{{ p.off }}</span>
      </template>
    </span>
    <span class="sr-only" aria-live="polite">{{ spoken }}</span>
  </div>
</template>

<script>
const TICK = 65; // ms per typed / erased character
const HOLD_FULL = 30; // ticks (~2s) holding the full phrase
const HOLD_EMPTY = 6; // ticks pause before the next phrase
const REDUCED_SWAP = 4000; // ms between phrases with reduced motion

// The first phrase always opens; the others come in a new order on each visit.
function shuffled(length) {
  const order = Array.from({ length }, (_, k) => k);
  for (let k = length - 1; k > 1; k--) {
    const j = 1 + Math.floor(Math.random() * k);
    [order[k], order[j]] = [order[j], order[k]];
  }
  return order;
}

export default {
  name: "TypeLine",
  props: {
    lead: { type: String, default: "" }, // goes before every phrase
    phrases: { type: Array, required: true },
    reduced: { type: Boolean, default: false },
  },
  data() {
    return { i: 0, n: 0, deleting: false, hold: 0, order: shuffled(this.phrases.length) };
  },
  computed: {
    phrase() {
      return this.phrases[this.order[this.i % this.order.length]];
    },
    full() {
      return this.textOf(this.phrase);
    },
    // Screen readers don't say that a word is crossed out, so it's left out.
    spoken() {
      const s = this.phrase;
      return (this.lead + s.pre + s.link + s.post).replace(/\s+/g, " ");
    },
    parts() {
      const s = this.phrase;
      const n = this.reduced ? this.full.length : this.n;
      let from = 0;
      let caret = false;
      return [
        { tag: "span", text: this.lead + (s.start || "") },
        { tag: "s", text: s.cut || "" },
        { tag: "span", text: s.pre },
        { tag: "a", text: s.link, attrs: { href: s.href, tabindex: "-1", class: "lk" } },
        { tag: "span", text: s.post },
      ]
        .filter((p) => p.text)
        .map((p) => {
          const typed = Math.max(0, Math.min(n - from, p.text.length));
          from += p.text.length;
          const here = !caret && n <= from;
          caret = caret || here;
          // Crossed out only once the whole word is there.
          const attrs = p.tag === "s" && n < from ? { class: "typing" } : p.attrs;
          return { tag: p.tag, attrs, on: p.text.slice(0, typed), off: p.text.slice(typed), caret: here };
        });
    },
  },
  watch: {
    phrases() {
      this.restart();
    },
    reduced() {
      this.restart();
    },
  },
  mounted() {
    this.start();
  },
  beforeDestroy() {
    clearInterval(this.timer);
  },
  methods: {
    textOf(s) {
      return this.lead + (s.start || "") + (s.cut || "") + s.pre + s.link + s.post;
    },
    start() {
      clearInterval(this.timer);
      this.timer = this.reduced
        ? setInterval(() => (this.i = (this.i + 1) % this.phrases.length), REDUCED_SWAP)
        : setInterval(this.tick, TICK);
    },
    restart() {
      this.i = 0;
      this.n = 0;
      this.deleting = false;
      this.hold = 0;
      this.start();
    },
    tick() {
      if (this.hold > 0) {
        this.hold--;
        return;
      }
      if (!this.deleting) {
        if (this.n < this.full.length) this.n++;
        else {
          this.deleting = true;
          this.hold = HOLD_FULL;
        }
      } else if (this.n > 0) {
        this.n--;
      } else {
        this.deleting = false;
        this.i = (this.i + 1) % this.phrases.length;
        this.hold = HOLD_EMPTY;
      }
    },
  },
};
</script>

<style scoped>
.typed {
  display: grid;
}
.cell {
  grid-area: 1 / 1;
  min-width: 0;
  overflow-wrap: anywhere;
}
.now {
  align-self: center;
}
.off {
  visibility: hidden;
}
s {
  text-decoration-thickness: 2px;
}
s.typing {
  text-decoration: none;
}
.lk {
  border-bottom: 2px solid var(--accent);
}
.lk:hover {
  text-decoration: none;
}
/* Takes no room, so the text around it doesn't move. */
.caret {
  position: relative;
}
.caret::after {
  content: "";
  position: absolute;
  left: 2px;
  bottom: -0.05em;
  width: 0.55em;
  height: 1.1em;
  background: var(--accent);
  animation: blink 1s steps(1) infinite;
}
@keyframes blink {
  50% {
    opacity: 0;
  }
}
@media (prefers-reduced-motion: reduce) {
  .caret::after {
    animation: none;
  }
}
</style>
