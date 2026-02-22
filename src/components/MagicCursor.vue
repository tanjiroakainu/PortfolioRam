<template>
  <div>
    <div
      ref="cursor"
      class="magic-cursor"
    />
    <div
      v-for="(trail, index) in trails"
      :key="index"
      class="cursor-trail"
      :style="{ 
        left: `${trail.x}px`, 
        top: `${trail.y}px`,
        opacity: trail.opacity,
        transform: `scale(${trail.scale})`
      }"
    />
  </div>
</template>

<script lang="ts" setup>
import { ref, onMounted, onUnmounted } from 'vue';

interface Trail {
  x: number;
  y: number;
  opacity: number;
  scale: number;
}

const cursor = ref<HTMLElement | null>(null);
const trails = ref<Trail[]>([]);
const maxTrails = 15; // Number of trailing elements
const _cursorSize = 10; // Main cursor size

let cursorPos = { x: 0, y: 0 };
let mousePos = { x: 0, y: 0 };
let _isMouseMoving = false;
let animationFrameId = 0;

// Initialize trail elements
for (let i = 0; i < maxTrails; i++) {
  trails.value.push({
    x: 0,
    y: 0,
    opacity: 0,
    scale: 0
  });
}

const updateMousePosition = (e: MouseEvent) => {
  mousePos.x = e.clientX;
  mousePos.y = e.clientY;
  _isMouseMoving = true;
  
  // Hide default cursor
  document.body.style.cursor = 'none';
};

const updateCursorPosition = () => {
  // Smooth cursor movement with easing
  cursorPos.x += (mousePos.x - cursorPos.x) * 0.1;
  cursorPos.y += (mousePos.y - cursorPos.y) * 0.1;
  
  if (cursor.value) {
    cursor.value.style.left = `${cursorPos.x}px`;
    cursor.value.style.top = `${cursorPos.y}px`;
  }
  
  // Update trails
  for (let i = trails.value.length - 1; i > 0; i--) {
    trails.value[i].x = trails.value[i-1].x;
    trails.value[i].y = trails.value[i-1].y;
  }
  
  // Update first trail to current cursor position
  if (trails.value.length > 0) {
    trails.value[0].x = cursorPos.x;
    trails.value[0].y = cursorPos.y;
  }
  
  // Update opacity and scale for the trail effect
  for (let i = 0; i < trails.value.length; i++) {
    // Gradually decrease opacity and scale based on position in the trail
    trails.value[i].opacity = 1 - (i / trails.value.length);
    trails.value[i].scale = 1 - (i / trails.value.length) * 0.8;
  }
  
  // Continue animation
  animationFrameId = requestAnimationFrame(updateCursorPosition);
};

// Handle cursor on clickable elements (target can be text node → use Element)
const handleMouseEnter = (e: MouseEvent) => {
  const node = e.target as Node | null;
  const target = node instanceof Element ? node : node?.parentElement ?? null;
  if (!target) return;
  if (
    target.tagName === 'A' ||
    target.tagName === 'BUTTON' ||
    target.closest('a') ||
    target.closest('button') ||
    target.classList.contains('btn')
  ) {
    if (cursor.value) {
      cursor.value.classList.add('cursor-hover');
    }
  }
};

const handleMouseLeave = () => {
  if (cursor.value) {
    cursor.value.classList.remove('cursor-hover');
  }
};

onMounted(() => {
  cursorPos.x = window.innerWidth / 2;
  cursorPos.y = window.innerHeight / 2;
  
  document.addEventListener('mousemove', updateMousePosition);
  document.addEventListener('mouseenter', handleMouseEnter, true);
  document.addEventListener('mouseleave', handleMouseLeave, true);
  
  // Start animation
  updateCursorPosition();
  
  // Restore cursor when mouse leaves window
  document.body.addEventListener('mouseleave', () => {
    document.body.style.cursor = 'auto';
  });
  
  document.body.addEventListener('mouseenter', () => {
    document.body.style.cursor = 'none';
  });
});

onUnmounted(() => {
  document.removeEventListener('mousemove', updateMousePosition);
  document.removeEventListener('mouseenter', handleMouseEnter, true);
  document.removeEventListener('mouseleave', handleMouseLeave, true);
  
  if (animationFrameId) {
    cancelAnimationFrame(animationFrameId);
  }
});
</script>

<style lang="scss" scoped>
.magic-cursor {
  position: fixed;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: var(--color-primary-light);
  pointer-events: none;
  z-index: 9999;
  transform: translate(-50%, -50%);
  transition: transform 0.1s, background-color 0.3s;
  mix-blend-mode: difference;
  box-shadow: 0 0 12px var(--color-primary-glow);
  
  &.cursor-hover {
    transform: translate(-50%, -50%) scale(2);
    background: white;
    mix-blend-mode: difference;
  }
}

.cursor-trail {
  position: fixed;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--color-ice);
  pointer-events: none;
  z-index: 9998;
  transform: translate(-50%, -50%);
  transition: opacity 0.2s;
  mix-blend-mode: screen;
  box-shadow: 0 0 10px var(--color-ice-glow);
  
  &:nth-child(odd) {
    background: var(--color-primary-light);
    box-shadow: 0 0 10px var(--color-primary-glow);
  }
}

@media (max-width: 768px) {
  .magic-cursor, .cursor-trail {
    display: none; // Disable on mobile/touch devices
  }
}
</style>
