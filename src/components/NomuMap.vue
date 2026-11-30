<template>
  <div class="nomu-map">
    <!-- Dotted background, visible until the Nomu map has loaded on top. -->
    <svg class="grid" aria-hidden="true" focusable="false">
      <defs>
        <pattern id="nomu-dots" width="14" height="14" patternUnits="userSpaceOnUse">
          <circle class="gdot" cx="7" cy="7" r="1.3" />
        </pattern>
      </defs>
      <rect width="100%" height="100%" fill="url(#nomu-dots)" />
    </svg>

    <!-- The Nomu map iframe itself is in public/index.html (#nomu-map), so it
         starts loading with the page. This component drives it. -->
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
  watch: {
    interactive: "sync",
    label: "sync",
  },
  mounted() {
    this.sync();
  },
  methods: {
    frame() {
      return document.getElementById("nomu-map");
    },
    sync() {
      const f = this.frame();
      if (!f) return;
      f.classList.toggle("locked", !this.interactive);
      f.tabIndex = this.interactive ? 0 : -1;
      if (this.label) f.title = this.label;
    },
    // The map is cross-origin, so its zoom can't be set from here. Reloading
    // the iframe brings it back to the share link's default view.
    reset() {
      const f = this.frame();
      if (!f) return;
      f.classList.remove("loaded");
      f.src = LINKS.shareMap;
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
.grid {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  display: block;
}
.gdot {
  fill: var(--grid);
}
</style>
