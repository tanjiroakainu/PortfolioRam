<template>
  <canvas
    ref="canvas"
    class="matrix-background"
  />
</template>

<script lang="ts" setup>
import { ref, onMounted, onUnmounted } from 'vue';

const canvas = ref<HTMLCanvasElement | null>(null);
let animationId: number = 0;

onMounted(() => {
  if (!canvas.value) return;
  
  const ctx = canvas.value.getContext('2d');
  if (!ctx) return;
  
  // Set canvas size to match window
  const resizeCanvas = () => {
    if (!canvas.value || !ctx) return;
    canvas.value.width = window.innerWidth;
    canvas.value.height = window.innerHeight;
  };
  
  resizeCanvas();
  window.addEventListener('resize', resizeCanvas);
  
  // Matrix rain – slightly sparser columns for a cleaner look
  const fontSize = 16;
  const columns = Math.floor(window.innerWidth / fontSize);
  const drops: number[] = [];
  const speeds: number[] = [];
  const sizes: number[] = [];
  const characterTypes: number[] = [];
  
  // Initialize drops with varied properties
  for (let i = 0; i < columns; i++) {
    drops[i] = Math.floor(Math.random() * -100); // Random starting position above viewport
    speeds[i] = Math.random() * 0.5 + 0.5; // Random speed multiplier between 0.5 and 1
    sizes[i] = Math.random() > 0.9 ? 1.5 : Math.random() > 0.5 ? 1 : 0.85; // Varied font sizes
    characterTypes[i] = Math.floor(Math.random() * 3); // 0: emerald, 1: ice, 2: mix
  }
  
  // Characters to use in the matrix - more varied character set
  const matrixChars = {
    default: 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789$+-*/=%"\'#&_(),.;:?!\\|{}<>[]^~',
    japanese: 'あいうえおかきくけこさしすせそたちつてとなにぬねのはひふへほまみむめもやゆよらりるれろわをん',
    special: '♠♣♥♦♤♧♡♢★☆✓✗✦✧♪♫☀☁☂☃♛♕♚♔✿❀✾✽◉◈◇◆⚝⚹☮☯☭℃℉'
  };
  
  // Combined character set
  const matrix = matrixChars.default + matrixChars.japanese + matrixChars.special;
  
  const draw = () => {
    if (!ctx || !canvas.value) return;
    
    // Subtle trail for a cleaner, less busy look
    ctx.fillStyle = 'rgba(15, 23, 42, 0.04)';
    ctx.fillRect(0, 0, canvas.value.width, canvas.value.height);
    
    // Draw each drop
    for (let i = 0; i < drops.length; i++) {
      // Random character
      const text = matrix[Math.floor(Math.random() * matrix.length)];
      
      const x = i * fontSize;
      const y = drops[i] * fontSize;
      
      const currentFontSize = Math.floor(fontSize * sizes[i]);
      ctx.font = `${currentFontSize}px monospace`;
      
      // Softer brightness range for a more refined look
      const brightness = Math.random() * 0.5 + 0.2;
      
      if (characterTypes[i] === 0) {
        const isHighlight = Math.random() > 0.9;
        ctx.fillStyle = isHighlight 
          ? `rgba(52, 211, 153, ${Math.min(brightness + 0.25, 0.6)})`
          : `rgba(16, 185, 129, ${brightness * 0.55})`;
        if (isHighlight) {
          ctx.shadowColor = 'rgba(16, 185, 129, 0.5)';
          ctx.shadowBlur = 8;
        } else {
          ctx.shadowBlur = 0;
        }
      } else if (characterTypes[i] === 1) {
        const isHighlight = Math.random() > 0.9;
        ctx.fillStyle = isHighlight 
          ? `rgba(147, 197, 253, ${Math.min(brightness + 0.25, 0.6)})`
          : `rgba(59, 130, 246, ${brightness * 0.55})`;
        if (isHighlight) {
          ctx.shadowColor = 'rgba(59, 130, 246, 0.5)';
          ctx.shadowBlur = 8;
        } else {
          ctx.shadowBlur = 0;
        }
      } else {
        const isIce = Math.random() > 0.5;
        const isHighlight = Math.random() > 0.9;
        if (isIce) {
          ctx.fillStyle = isHighlight 
            ? `rgba(147, 197, 253, ${Math.min(brightness + 0.2, 0.55)})` 
            : `rgba(59, 130, 246, ${brightness * 0.5})`;
          if (isHighlight) {
            ctx.shadowColor = 'rgba(59, 130, 246, 0.5)';
            ctx.shadowBlur = 8;
          } else {
            ctx.shadowBlur = 0;
          }
        } else {
          ctx.fillStyle = isHighlight 
            ? `rgba(52, 211, 153, ${Math.min(brightness + 0.2, 0.55)})` 
            : `rgba(16, 185, 129, ${brightness * 0.5})`;
          if (isHighlight) {
            ctx.shadowColor = 'rgba(16, 185, 129, 0.5)';
            ctx.shadowBlur = 8;
          } else {
            ctx.shadowBlur = 0;
          }
        }
      }
      
      // Draw the character if it's visible
      if (y > 0 && y < canvas.value.height) {
        ctx.fillText(text, x, y);
      }
      
      // Reset shadow blur after drawing
      ctx.shadowBlur = 0;
      
      // Reset drop when it reaches bottom or randomly
      if (y > canvas.value.height || Math.random() > 0.995) {
        drops[i] = 0;
        // Occasionally change character type and size
        if (Math.random() > 0.8) {
          characterTypes[i] = Math.floor(Math.random() * 3);
          sizes[i] = Math.random() > 0.9 ? 1.5 : Math.random() > 0.5 ? 1 : 0.85;
        }
      }
      
      // Move the drop down based on its speed
      drops[i] += speeds[i];
    }
    
    // Request next animation frame
    animationId = requestAnimationFrame(draw);
  };
  
  // Start animation
  draw();
});

onUnmounted(() => {
  // Clean up animation on component unmount
  if (animationId) {
    cancelAnimationFrame(animationId);
  }
  
  window.removeEventListener('resize', () => {});
});
</script>

<style lang="scss" scoped>
.matrix-background {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: -1;
  opacity: 0.24;
  pointer-events: none;
}
</style>
