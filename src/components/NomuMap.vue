<template>
  <div class="nomu-map" :class="{ locked: !interactive }">
    <!-- Dotted background, visible until the Nomu map has loaded on top. -->
    <svg class="grid" aria-hidden="true" focusable="false">
      <defs>
        <pattern id="nomu-dots" width="14" height="14" patternUnits="userSpaceOnUse">
          <circle class="gdot" cx="7" cy="7" r="1.3" />
        </pattern>
      </defs>
      <rect width="100%" height="100%" fill="url(#nomu-dots)" />
    </svg>

    <!-- Nomu map. maps.nomu.land must allow larien.dev in frame-ancestors. -->
    <iframe
      :key="view"
      class="embed"
      :src="src"
      :title="label"
      loading="lazy"
      referrerpolicy="strict-origin-when-cross-origin"
      :class="{ loaded }"
      :tabindex="interactive ? 0 : -1"
      @load="loaded = true"
    ></iframe>
  </div>
</template>

<script>
import { LINKS } from "@/i18n";

export default {
  name: "NomuMap",
  props: {
    interactive: { type: Boolean, default: true },
    label: { type: String, default: "" },
  },
  data() {
    return {
      src: LINKS.shareMap,
      loaded: false,
      view: 0,
    };
  },
  methods: {
    // The map is cross-origin, so its zoom can't be set from here. Reloading
    // the iframe brings it back to the share link's default view.
    reset() {
      this.loaded = false;
      this.view += 1;
    },
  },
};
</script>

<style scoped>
.nomu-map {
  position: fixed;
  inset: 0;
  top: var(--bar-h, 0px);
  z-index: 0;
  background: var(--bg);
}
.nomu-map.locked {
  pointer-events: none;
}
.embed,
.grid {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  border: 0;
  display: block;
}
.embed {
  opacity: 0;
  transition: opacity 0.4s ease;
}
.embed.loaded {
  opacity: 1;
}
.gdot {
  fill: var(--grid);
}
</style>
