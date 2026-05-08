<template>
  <canvas ref="bgCanvas" class="background-canvas"></canvas>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const bgCanvas = ref(null)
let ctx, particles, animationId

class Particle {
  constructor(w, h) {
    this.x = Math.random() * w
    this.y = Math.random() * h
    this.size = Math.random() * 2 + 1
    this.speedX = Math.random() * 0.5 - 0.25
    this.speedY = Math.random() * 0.5 - 0.25
  }
  update(w, h) {
    this.x += this.speedX
    this.y += this.speedY
    if (this.x > w) this.x = 0
    if (this.x < 0) this.x = w
    if (this.y > h) this.y = 0
    if (this.y < 0) this.y = h
  }
  draw() {
    ctx.fillStyle = 'rgba(255, 255, 255, 0.3)'
    ctx.beginPath()
    ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2)
    ctx.fill()
  }
}

const init = () => {
  const w = bgCanvas.value.width = window.innerWidth
  const h = bgCanvas.value.height = window.innerHeight
  particles = Array.from({ length: 80 }, () => new Particle(w, h))
}

const animate = () => {
  ctx.clearRect(0, 0, bgCanvas.value.width, bgCanvas.value.height)
  particles.forEach(p => {
    p.update(bgCanvas.value.width, bgCanvas.value.height)
    p.draw()
  })
  animationId = requestAnimationFrame(animate)
}

onMounted(() => {
  ctx = bgCanvas.value.getContext('2d')
  init()
  animate()
  window.addEventListener('resize', init)
})

onBeforeUnmount(() => {
  cancelAnimationFrame(animationId)
  window.removeEventListener('resize', init)
})
</script>

<style scoped>
.background-canvas {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  z-index: -1; /* Se mantiene detrás de todo */
  background: radial-gradient(circle, #e6069c 0%, #0f0f1a 100%);
}
</style>
