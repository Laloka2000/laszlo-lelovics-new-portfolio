<template>
  <!-- fixed to the viewport, so the logos stay around wherever the visitor scrolls -->
  <div ref="root" class="floating-logos" aria-hidden="true">
    <img v-for="logo in logos" :key="logo.name" :src="logo.icon" alt="" class="floating-logo"
      :style="{ top: logo.top, left: logo.left, width: logo.size, height: logo.size }" />
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import { gsap } from 'gsap'
import { techStack } from '../techStack.js'

// starting points in viewport %, spread so every screen has a few logos around the content
const layout = {
  'Vue.js': { top: '12%', left: '68%', size: '30px' },
  React: { top: '34%', left: '3%', size: '46px' },
  Laravel: { top: '80%', left: '9%', size: '34px' },
  Tailwind: { top: '7%', left: '24%', size: '38px' },
  JavaScript: { top: '54%', left: '52%', size: '34px' },
  'Node.js': { top: '60%', left: '92%', size: '44px' },
  PHP: { top: '24%', left: '46%', size: '36px' },
  MySQL: { top: '40%', left: '80%', size: '40px' },
  WordPress: { top: '8%', left: '88%', size: '40px' },
  Python: { top: '70%', left: '30%', size: '34px' },
  Git: { top: '86%', left: '64%', size: '30px' },
}

const logos = techStack.map((t) => ({ ...t, ...layout[t.name] }))

const root = ref(null)
let mm

onMounted(() => {
  mm = gsap.matchMedia()

  // with reduced motion the logos simply stay where they are
  mm.add('(prefers-reduced-motion: no-preference)', () => {
    const els = gsap.utils.toArray('.floating-logo', root.value)

    gsap.from(els, { autoAlpha: 0, duration: 1.2, stagger: 0.08, ease: 'power1.out' })

    // each repeat picks a new random target from wherever the logo is now, so the drift never loops visibly
    els.forEach((el) => {
      gsap.to(el, {
        x: 'random(-70, 70)',
        y: 'random(-70, 70)',
        rotation: 'random(-25, 25)',
        duration: gsap.utils.random(5, 9),
        ease: 'sine.inOut',
        repeat: -1,
        repeatRefresh: true,
      })
    })
  })
})

onBeforeUnmount(() => mm?.revert())
</script>

<style scoped>
.floating-logos {
  position: fixed;
  inset: 0;
  z-index: 0;
  overflow: hidden;
  pointer-events: none;
}

.floating-logo {
  position: absolute;
  opacity: 0.1;
  filter: grayscale(1) brightness(1.8);
  will-change: transform;
}

/* fewer logos on narrow screens so they don't crowd the text */
@media (max-width: 640px) {
  .floating-logo:nth-child(odd) {
    display: none;
  }
}
</style>
