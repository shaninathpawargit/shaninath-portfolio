<template>
  <div class="site-noise" aria-hidden="true" />
  <div class="site-grid" aria-hidden="true" />
  <div class="glow-top" aria-hidden="true" />
  <div class="glow-bottom" aria-hidden="true" />

  <!-- Custom Cursor -->
  <div
    class="cursor-dot"
    :class="{ hovering: cursor.isHovering }"
    :style="{ left: cursor.x + 'px', top: cursor.y + 'px' }"
  />
  <div
    class="cursor-circle"
    :class="{ hovering: cursor.isHovering }"
    :style="{ left: cursor.delayed.x + 'px', top: cursor.delayed.y + 'px' }"
  />

  <AppNav />
  <RouterView />
  <AppFooter />
</template>

<script setup>
import { reactive, onMounted, onUnmounted } from 'vue'
import AppNav from '@/components/AppNav.vue'
import AppFooter from '@/components/AppFooter.vue'

const cursor = reactive({
  x: 0, y: 0,
  delayed: { x: 0, y: 0 },
  isHovering: false,
})

let rafId = null
const targets = new Set()

function onMouseMove(e) {
  cursor.x = e.clientX
  cursor.y = e.clientY
  if (rafId) cancelAnimationFrame(rafId)
  rafId = requestAnimationFrame(() => {
    cursor.delayed.x += (cursor.x - cursor.delayed.x) * 0.25
    cursor.delayed.y += (cursor.y - cursor.delayed.y) * 0.25
  })
}

function attachHoverListeners() {
  const els = document.querySelectorAll('a, button, [data-hover]')
  els.forEach(el => {
    if (targets.has(el)) return
    targets.add(el)
    el.addEventListener('mouseenter', () => (cursor.isHovering = true))
    el.addEventListener('mouseleave', () => (cursor.isHovering = false))
  })
}

onMounted(() => {
  window.addEventListener('mousemove', onMouseMove)
  // Re-attach hover listeners on DOM changes
  const observer = new MutationObserver(attachHoverListeners)
  observer.observe(document.body, { childList: true, subtree: true })
  attachHoverListeners()
})

onUnmounted(() => {
  window.removeEventListener('mousemove', onMouseMove)
})
</script>
