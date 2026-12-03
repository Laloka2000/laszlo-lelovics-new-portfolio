<template>
  <Transition name="cc">
    <section v-if="isOpen" class="cc" role="dialog" aria-modal="false" :aria-label="$t('cookies.dialogLabel')"
      @keydown.esc="back">
      <Transition name="cc-view" mode="out-in">
        <!-- base view -->
        <div v-if="view === 'base'" key="base" class="cc-view">
          <h2 class="cc-title">{{ $t('cookies.title') }}</h2>
          <p class="cc-body">{{ $t('cookies.body') }}</p>

          <!-- visible labels are the accessible names, so screen readers announce what sighted users see -->
          <div class="cc-actions">
            <button type="button" class="cc-btn cc-btn-line" @click="reject">
              {{ $t('cookies.reject') }}
            </button>
            <button type="button" class="cc-btn cc-btn-solid" @click="accept">
              {{ $t('cookies.accept') }}
            </button>
          </div>

          <button type="button" class="cc-more" @click="toSettings">
            {{ $t('cookies.settings') }}
          </button>
        </div>

        <!-- settings view -->
        <div v-else key="settings" class="cc-view">
          <h2 class="cc-title">{{ $t('cookies.settingsTitle') }}</h2>

          <div class="cc-rows">
            <label class="cc-opt locked" for="cc-necessary">
              <input id="cc-necessary" type="checkbox" checked disabled>
              <span class="cc-box" aria-hidden="true"><Check :size="12" :stroke-width="3" /></span>
              <span class="cc-opt-name">{{ $t('cookies.necessary.title') }}</span>
              <span class="cc-opt-tag">{{ $t('cookies.necessary.badge') }}</span>
              <span class="cc-opt-desc">{{ $t('cookies.necessary.desc') }}</span>
            </label>

            <label class="cc-opt" for="cc-analytics">
              <input id="cc-analytics" ref="analyticsInput" v-model="analyticsChecked" type="checkbox">
              <span class="cc-box" aria-hidden="true"><Check :size="12" :stroke-width="3" /></span>
              <span class="cc-opt-name">{{ $t('cookies.analytics.title') }}</span>
              <span class="cc-opt-tag">{{ $t('cookies.analytics.badge') }}</span>
              <span class="cc-opt-desc">{{ $t('cookies.analytics.desc') }}</span>
            </label>
          </div>

          <div class="cc-actions">
            <button type="button" class="cc-btn cc-btn-line" @click="reject">
              {{ $t('cookies.rejectAll') }}
            </button>
            <button type="button" class="cc-btn cc-btn-solid" @click="save(analyticsChecked)">
              {{ $t('cookies.save') }}
            </button>
          </div>

          <button type="button" class="cc-more" @click="back">
            <span class="sigil" aria-hidden="true">← </span>{{ $t('cookies.back') }}
          </button>
        </div>
      </Transition>
    </section>
  </Transition>
</template>

<script setup>
import { ref, watch, nextTick } from 'vue'
import { Check } from 'lucide-vue-next'
import { useConsent } from '../composables/useConsent.js'

const { consent, isOpen, view, accept, reject, save, close, openSettings, showBase } = useConsent()

const analyticsChecked = ref(false)
const analyticsInput = ref(null)

// every time the settings view opens, start from the stored choice and focus the toggle
watch(
  () => isOpen.value && view.value === 'settings',
  async (inSettings) => {
    if (!inSettings) return
    analyticsChecked.value = !!consent.value?.analytics
    await nextTick()
    analyticsInput.value?.focus({ preventScroll: true })
  },
  { immediate: true }
)

function toSettings() {
  openSettings()
}

// Esc / "back" never counts as consent: it returns to the first view, or closes if a choice already exists
function back() {
  if (view.value !== 'settings') return
  if (consent.value) close()
  else showBase()
}
</script>

<style scoped>
.cc {
  /* secondary text: ~9:1 on black (the site-wide muted token is ~4.2:1, too faint at these sizes) */
  --cc-soft: rgba(232, 255, 232, 0.72);
  position: fixed;
  z-index: 40;
  left: 24px;
  bottom: calc(24px + env(safe-area-inset-bottom, 0px));
  width: calc(100% - 48px);
  max-width: 440px;
  padding: 22px 22px 18px;
  border: 1px solid var(--color-terminal-border);
  border-radius: 12px;
  background: rgba(0, 0, 0, 0.9);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  box-shadow:
    0 18px 48px rgba(0, 0, 0, 0.6),
    0 0 32px rgba(0, 255, 136, 0.05);
}

.cc-view {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.cc-title {
  margin: 0;
  font-size: 16px;
  font-weight: 700;
  letter-spacing: 0.02em;
  color: var(--color-terminal-fg);
}

.cc-body {
  margin: 0;
  font-size: 13px;
  line-height: 1.65;
  color: var(--cc-soft);
}

/* both buttons share one size, so rejecting is as easy as accepting */
.cc-actions {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin-top: 2px;
}

.cc-btn {
  padding: 10px 14px;
  border: 1px solid var(--color-terminal-accent);
  border-radius: 999px;
  font-size: 12.5px;
  font-weight: 600;
  letter-spacing: 0.02em;
  white-space: nowrap;
  cursor: pointer;
  transition: background-color 0.2s ease, border-color 0.2s ease, color 0.2s ease;
}

.cc-btn-solid {
  background: var(--color-terminal-accent);
  color: #000;
}

.cc-btn-solid:hover {
  background: #7dffc0;
  border-color: #7dffc0;
}

.cc-btn-line {
  background: transparent;
  color: var(--color-terminal-accent);
}

.cc-btn-line:hover {
  background: var(--color-terminal-accent-dim);
}

.cc-more {
  align-self: flex-start;
  padding: 2px 0;
  background: none;
  border: 0;
  font: inherit;
  font-size: 12.5px;
  letter-spacing: 0.02em;
  color: var(--cc-soft);
  cursor: pointer;
  transition: color 0.2s ease;
}

.cc-more:hover {
  color: var(--color-terminal-accent);
}

.sigil {
  color: var(--color-terminal-accent);
}

/* ── settings rows ── */
.cc-rows {
  display: flex;
  flex-direction: column;
  border-top: 1px solid var(--color-terminal-border);
}

.cc-opt {
  position: relative;
  display: grid;
  grid-template-columns: auto 1fr auto;
  align-items: center;
  gap: 6px 12px;
  padding: 12px 0;
  border-bottom: 1px solid var(--color-terminal-border);
  font-size: 13px;
  cursor: pointer;
}

.cc-opt input {
  position: absolute;
  opacity: 0;
  pointer-events: none;
}

.cc-opt:has(input:focus-visible) {
  outline: 1px solid var(--color-terminal-accent);
  outline-offset: 2px;
  border-radius: 4px;
}

/* visual checkbox; the real <input> sits right before it, so :checked drives the look */
.cc-box {
  display: grid;
  place-items: center;
  width: 18px;
  height: 18px;
  border: 1.5px solid var(--color-terminal-accent);
  border-radius: 5px;
  color: #000;
  transition: background-color 0.15s ease;
}

.cc-box svg {
  opacity: 0;
  transition: opacity 0.15s ease;
}

.cc-opt input:checked + .cc-box {
  background: var(--color-terminal-accent);
}

.cc-opt input:checked + .cc-box svg {
  opacity: 1;
}

.cc-opt-name {
  font-weight: 600;
  color: var(--color-terminal-fg);
  transition: color 0.2s ease;
}

.cc-opt:not(.locked):hover .cc-opt-name {
  color: var(--color-terminal-accent);
}

.cc-opt-tag {
  font-size: 11.5px;
  text-align: right;
  color: var(--cc-soft);
}

.cc-opt-desc {
  grid-column: 2 / 4;
  font-size: 12px;
  line-height: 1.6;
  color: var(--cc-soft);
}

/* locked = always on: only the checkbox is dimmed, the text stays readable */
.cc-opt.locked {
  cursor: not-allowed;
}

.cc-opt.locked .cc-box {
  opacity: 0.6;
}

/* ── transitions ── */
.cc-enter-active,
.cc-leave-active {
  transition: opacity 0.25s ease, transform 0.25s ease;
}

.cc-enter-from,
.cc-leave-to {
  opacity: 0;
  transform: translateY(12px);
}

.cc-view-enter-active,
.cc-view-leave-active {
  transition: opacity 0.15s ease;
}

.cc-view-enter-from,
.cc-view-leave-to {
  opacity: 0;
}

@media (max-width: 480px) {
  .cc {
    left: 16px;
    bottom: calc(16px + env(safe-area-inset-bottom, 0px));
    width: calc(100% - 32px);
    padding: 18px 16px 14px;
  }

  .cc-actions {
    grid-template-columns: 1fr;
  }
}

@media (prefers-reduced-motion: reduce) {
  .cc-enter-from,
  .cc-leave-to {
    transform: none;
  }
}
</style>
