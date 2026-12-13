<template>
  <div class="va-wrap" @keydown.esc="vaOpen = false">
    <div
      v-if="vaOpen"
      id="va-panel"
      class="va-panel"
      role="dialog"
      aria-label="Accessibility tools for visually impaired visitors"
    >
      <div class="va-panel-head">
        <span class="va-panel-title">Accessibility</span>
        <button type="button" class="va-close" aria-label="Close accessibility tools" @click="vaOpen = false">
          &times;
        </button>
      </div>

      <p v-if="!vaSupported" class="va-note">
        Read aloud is not supported in this browser. Please try Chrome, Edge or Safari.
      </p>

      <div class="va-group">
        <p class="va-label">Read aloud</p>
        <div class="va-row">
          <button type="button" class="va-btn va-btn-main" :disabled="!vaSupported" @click="vaReadPage">
            Read page
          </button>
          <button type="button" class="va-btn" :disabled="!vaSpeaking" @click="vaPauseResume">
            {{ vaPaused ? "Resume" : "Pause" }}
          </button>
          <button type="button" class="va-btn" :disabled="!vaSpeaking" @click="vaStop">Stop</button>
        </div>
        <button type="button" class="va-btn va-btn-wide" :disabled="!vaSupported" @click="vaReadSelection">
          Read selected text
        </button>
        <label class="va-speed" for="va-rate">
          Speed: {{ vaRate.toFixed(1) }}x
          <input id="va-rate" type="range" min="0.6" max="1.6" step="0.1" v-model.number="vaRate" />
        </label>
      </div>

      <div class="va-group">
        <p class="va-label">Display</p>
        <button
          type="button"
          class="va-toggle"
          :class="{ 'is-on': vaContrast }"
          :aria-pressed="vaContrast"
          @click="vaContrast = !vaContrast; vaApply()"
        >
          <span>High contrast</span><i class="va-switch" aria-hidden="true"></i>
        </button>
        <button
          type="button"
          class="va-toggle"
          :class="{ 'is-on': vaLarge }"
          :aria-pressed="vaLarge"
          @click="vaLarge = !vaLarge; vaApply()"
        >
          <span>Larger text</span><i class="va-switch" aria-hidden="true"></i>
        </button>
        <button
          type="button"
          class="va-toggle"
          :class="{ 'is-on': vaLinks }"
          :aria-pressed="vaLinks"
          @click="vaLinks = !vaLinks; vaApply()"
        >
          <span>Highlight links and buttons</span><i class="va-switch" aria-hidden="true"></i>
        </button>
      </div>

      <button type="button" class="va-reset" @click="vaReset">Reset all</button>
    </div>

    <button
      type="button"
      class="va-fab"
      :class="{ 'is-open': vaOpen }"
      :aria-expanded="vaOpen"
      aria-controls="va-panel"
      aria-label="Open accessibility tools for visually impaired visitors"
      title="Accessibility"
      @click="vaOpen = !vaOpen"
    >
      <svg viewBox="0 0 64 64" width="36" height="36" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <!-- speech bubble with crossed-out eye -->
        <path d="M4 5h20a2 2 0 0 1 2 2v12a2 2 0 0 1-2 2H15l-5 5v-5H4a2 2 0 0 1-2-2V7a2 2 0 0 1 2-2z" stroke-width="1.8" />
        <path d="M6.5 13c3-4.5 9-4.5 12 0-3 4.5-9 4.5-12 0z" stroke-width="1.5" />
        <circle cx="12.5" cy="13" r="1.8" fill="currentColor" stroke="none" />
        <path d="M7 18L18 8" stroke-width="1.8" />
        <!-- person with white cane -->
        <circle cx="42" cy="14" r="6" fill="currentColor" stroke="none" />
        <path d="M42 22l-2 16" stroke-width="5" />
        <path d="M41 26l-9 6" stroke-width="3.6" />
        <path d="M41 26l8 8" stroke-width="3.6" />
        <path d="M40 38l-6 19" stroke-width="4" />
        <path d="M40 38l8 19" stroke-width="4" />
        <path d="M32 32L14 61" stroke-width="2" />
      </svg>
    </button>
  </div>
</template>

<script>
export default {
  name: "AccessibilityTools",
  data() {
    return {
      vaOpen: false,
      vaSupported: typeof window !== "undefined" && "speechSynthesis" in window,
      vaSpeaking: false,
      vaPaused: false,
      vaRate: 1,
      vaContrast: false,
      vaLarge: false,
      vaLinks: false,
    };
  },
  watch: {
    // Stop reading when the visitor moves to another page
    "$route"() {
      this.vaStop();
    },
  },
  mounted() {
    this.vaRestore();
  },
  beforeUnmount() {
    if (this.vaSupported) window.speechSynthesis.cancel();
  },
  methods: {
    vaApply() {
      const root = document.documentElement;
      root.classList.toggle("va-contrast", this.vaContrast);
      root.classList.toggle("va-large", this.vaLarge);
      root.classList.toggle("va-links", this.vaLinks);
      try {
        localStorage.setItem(
          "ccbe-va",
          JSON.stringify({ c: this.vaContrast, l: this.vaLarge, k: this.vaLinks, r: this.vaRate })
        );
      } catch (e) {
        /* storage may be unavailable */
      }
    },
    vaRestore() {
      try {
        const saved = JSON.parse(localStorage.getItem("ccbe-va") || "null");
        if (saved) {
          this.vaContrast = !!saved.c;
          this.vaLarge = !!saved.l;
          this.vaLinks = !!saved.k;
          if (saved.r) this.vaRate = Number(saved.r) || 1;
        }
      } catch (e) {
        /* ignore */
      }
      this.vaApply();
    },
    vaReset() {
      this.vaStop();
      this.vaContrast = false;
      this.vaLarge = false;
      this.vaLinks = false;
      this.vaRate = 1;
      this.vaApply();
    },
    vaPageTexts() {
      const sel = "h1, h2, h3, h4, p, li, td, th, .hm-card-title, .hm-value-title, .hm-quote-text";
      const out = [];
      document.querySelectorAll(sel).forEach((el) => {
        if (el.closest('[aria-hidden="true"], .va-wrap, nav, footer')) return;
        if (el.querySelector(sel)) return; // read the inner item instead, to avoid repeats
        const t = (el.innerText || "").replace(/\s+/g, " ").trim();
        if (t) out.push(t);
      });
      return out;
    },
    vaSpeak(list) {
      if (!this.vaSupported) return;
      const synth = window.speechSynthesis;
      synth.cancel();
      // Short sentences keep long text from being cut off by some browsers
      const chunks = [];
      list.forEach((t) => {
        (t.match(/[^.!?]+[.!?]*\s*/g) || [t]).forEach((s) => {
          if (s.trim()) chunks.push(s.trim());
        });
      });
      if (!chunks.length) return;
      this.vaSpeaking = true;
      this.vaPaused = false;
      chunks.forEach((s, idx) => {
        const u = new SpeechSynthesisUtterance(s);
        u.lang = "en-GB";
        u.rate = this.vaRate;
        if (idx === chunks.length - 1) {
          u.onend = () => {
            this.vaSpeaking = false;
            this.vaPaused = false;
          };
        }
        synth.speak(u);
      });
    },
    vaReadPage() {
      this.vaApply();
      this.vaSpeak(this.vaPageTexts());
    },
    vaReadSelection() {
      const text = (window.getSelection && window.getSelection().toString().trim()) || "";
      this.vaApply();
      this.vaSpeak(text ? [text] : ["Please select some text on the page first."]);
    },
    vaPauseResume() {
      const synth = window.speechSynthesis;
      if (this.vaPaused) {
        synth.resume();
        this.vaPaused = false;
      } else {
        synth.pause();
        this.vaPaused = true;
      }
    },
    vaStop() {
      if (this.vaSupported) window.speechSynthesis.cancel();
      this.vaSpeaking = false;
      this.vaPaused = false;
    },
  },
};
</script>

<style>
/* Accessibility display modes (applied to the whole site) */
html.va-large {
  font-size: 120%;
}
html.va-contrast {
  filter: contrast(1.4) saturate(1.15);
}
html.va-links a,
html.va-links button {
  outline: 3px solid #fbb700;
  outline-offset: 2px;
}
html.va-links a {
  text-decoration: underline !important;
}
</style>

<style scoped>
.va-wrap {
  position: fixed;
  left: 20px;
  bottom: 20px;
  z-index: 1000;
}
.va-fab {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 58px;
  height: 58px;
  padding: 0;
  color: #ff5f15;
  background: #ffffff;
  border: 3px solid #ff5f15;
  border-radius: 50%;
  box-shadow: 0 8px 22px rgba(17, 17, 17, 0.25);
  cursor: pointer;
  transition: transform 0.25s ease, background-color 0.25s ease, color 0.25s ease;
}
.va-fab:hover,
.va-fab.is-open {
  color: #ffffff;
  background: #ff5f15;
  transform: scale(1.06);
}
.va-fab:focus-visible,
.va-btn:focus-visible,
.va-toggle:focus-visible,
.va-close:focus-visible,
.va-reset:focus-visible {
  outline: 3px solid #fbb700;
  outline-offset: 3px;
}
.va-panel {
  position: absolute;
  left: 0;
  bottom: 70px;
  width: 310px;
  max-height: calc(100vh - 110px);
  max-height: calc(100dvh - 110px);
  padding: 16px;
  overflow-y: auto;
  color: #ffffff;
  background: linear-gradient(180deg, #111111 0%, #1d1d1d 100%);
  border: 1px solid rgba(251, 183, 0, 0.5);
  border-radius: 20px;
  box-shadow: 0 18px 44px rgba(0, 0, 0, 0.45);
  box-sizing: border-box;
}
.va-panel-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 12px;
}
.va-panel-title {
  font-size: 1.05rem;
  font-weight: 800;
  color: #fbb700;
}
.va-close {
  width: 32px;
  height: 32px;
  font-size: 20px;
  line-height: 1;
  color: #ffffff;
  background: rgba(255, 255, 255, 0.12);
  border: 0;
  border-radius: 50%;
  cursor: pointer;
}
.va-close:hover {
  background: #ff5f15;
}
.va-note {
  margin: 0 0 10px;
  font-size: 0.82rem;
  color: #ffd9c7;
}
.va-group {
  margin-bottom: 14px;
  padding: 12px;
  background: rgba(255, 255, 255, 0.06);
  border-radius: 14px;
}
.va-label {
  margin: 0 0 8px;
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 0.6px;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.7);
}
.va-row {
  display: flex;
  gap: 8px;
  margin-bottom: 8px;
}
.va-btn {
  flex: 1;
  padding: 9px 10px;
  font-size: 0.85rem;
  font-weight: 700;
  color: #ffffff;
  background: rgba(255, 255, 255, 0.12);
  border: 0;
  border-radius: 999px;
  cursor: pointer;
  transition: background-color 0.25s ease, color 0.25s ease;
}
.va-btn:hover:not(:disabled) {
  background: #ffffff;
  color: #111111;
}
.va-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}
.va-btn-main {
  color: #111111;
  background: #fbb700;
}
.va-btn-main:hover:not(:disabled) {
  background: #ff5f15;
  color: #ffffff;
}
.va-btn-wide {
  display: block;
  width: 100%;
  margin-bottom: 10px;
}
.va-speed {
  display: block;
  font-size: 0.82rem;
  color: rgba(255, 255, 255, 0.85);
}
.va-speed input {
  display: block;
  width: 100%;
  margin-top: 6px;
  accent-color: #fbb700;
}
.va-toggle {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  margin-bottom: 8px;
  padding: 10px 12px;
  font-size: 0.88rem;
  font-weight: 600;
  text-align: left;
  color: #ffffff;
  background: rgba(255, 255, 255, 0.08);
  border: 0;
  border-radius: 12px;
  cursor: pointer;
}
.va-toggle:last-child {
  margin-bottom: 0;
}
.va-switch {
  position: relative;
  flex: 0 0 auto;
  width: 40px;
  height: 22px;
  margin-left: 10px;
  background: rgba(255, 255, 255, 0.25);
  border-radius: 999px;
  transition: background-color 0.25s ease;
}
.va-switch::after {
  content: "";
  position: absolute;
  top: 3px;
  left: 3px;
  width: 16px;
  height: 16px;
  background: #ffffff;
  border-radius: 50%;
  transition: transform 0.25s ease;
}
.va-toggle.is-on .va-switch {
  background: #ff5f15;
}
.va-toggle.is-on .va-switch::after {
  transform: translateX(18px);
}
.va-reset {
  display: block;
  width: 100%;
  padding: 10px;
  font-size: 0.85rem;
  font-weight: 700;
  color: #111111;
  background: #ffffff;
  border: 0;
  border-radius: 999px;
  cursor: pointer;
}
.va-reset:hover {
  background: #fbb700;
}

@media (max-width: 480px) {
  .va-wrap {
    left: 14px;
  }
  .va-panel {
    width: calc(100vw - 28px);
  }
}
@media (prefers-reduced-motion: reduce) {
  .va-fab,
  .va-btn,
  .va-switch,
  .va-switch::after {
    transition: none;
  }
  .va-fab:hover,
  .va-fab.is-open {
    transform: none;
  }
}
</style>