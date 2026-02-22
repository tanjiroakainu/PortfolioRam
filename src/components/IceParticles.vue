<template>
  <canvas
    ref="canvas"
    class="ice-particles-canvas"
  />
</template>

<script lang="ts" setup>
import { ref, onMounted, onUnmounted } from 'vue';

interface Particle {
  x: number;
  y: number;
  radius: number;
  speed: number;
  opacity: number;
  shape: number; // 0: circle, 1: square, 2: diamond, 3: snowflake, 4: code symbol
  rotation: number;
  rotationSpeed: number;
  wobble: number;
  wobbleSpeed: number;
  codeSymbol?: string;
}

const canvas = ref<HTMLCanvasElement | null>(null);
let animationId: number = 0;

// Code symbols for particle rendering
const codeSymbols = ['{ }', '[ ]', '( )', '< >', '//', '/*', '*/', '=>', ';;', '++', '--', '&&', '||', '!=', '==', '===', '!=='];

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
  
  // Create particles
  const particles: Particle[] = [];
  const particleCount = Math.min(150, Math.floor(window.innerWidth / 15)); // Increase particle count
  
  for (let i = 0; i < particleCount; i++) {
    const isCodeSymbol = Math.random() > 0.7; // 30% chance to be a code symbol
    particles.push({
      x: Math.random() * window.innerWidth,
      y: Math.random() * window.innerHeight * -1 - 100, // Start above the viewport
      radius: Math.random() * 4 + 1.5, // Slightly larger particles (1.5-5.5px)
      speed: Math.random() * 1.2 + 0.6, // Slightly faster (0.6-1.8)
      opacity: Math.random() * 0.8 + 0.3, // Higher opacity (0.3-1.0)
      shape: isCodeSymbol ? 4 : Math.floor(Math.random() * 4), // More shape variety
      rotation: Math.random() * Math.PI * 2,
      rotationSpeed: (Math.random() - 0.5) * 0.02, // Faster rotation
      wobble: Math.random() * 2,
      wobbleSpeed: Math.random() * 0.02,
      codeSymbol: isCodeSymbol ? codeSymbols[Math.floor(Math.random() * codeSymbols.length)] : undefined
    });
  }
  
  const draw = () => {
    if (!ctx || !canvas.value) return;
    
    // Clear canvas with very subtle blue tint for trail effect
    ctx.fillStyle = 'rgba(15, 23, 42, 0.02)'; // Increased opacity for longer trails
    ctx.fillRect(0, 0, canvas.value.width, canvas.value.height);
    
    // Update and draw particles
    particles.forEach(particle => {
      // Move particle
      particle.y += particle.speed;
      particle.x += Math.sin(particle.y * 0.01 + particle.wobble) * 0.8; // More pronounced sideways motion
      particle.wobble += particle.wobbleSpeed;
      particle.rotation += particle.rotationSpeed;
      
      // Reset if it goes off screen
      if (particle.y > canvas.value!.height + 10) {
        particle.y = -10;
        particle.x = Math.random() * canvas.value!.width;
        particle.speed = Math.random() * 1.2 + 0.6; // Randomize speed again
      }
      
      // Enhanced ice-blue gradient colors with more variation
      const blueBase = 180 + Math.floor(Math.random() * 60); // More color variation
      const blueValue = particle.shape === 4 ? 255 : blueBase; // Code symbols are brighter
      const color = `rgba(147, ${blueValue}, 253, ${particle.opacity}`;
      
      // Add glow effect to all particles
      const glowChance = particle.shape === 4 ? 0.9 : 0.6; // Code symbols glow more often
      if (Math.random() > (1 - glowChance)) {
        ctx.shadowBlur = 12; // Increased glow
        ctx.shadowColor = 'rgba(147, 197, 253, 0.7)'; // Brighter glow
      } else {
        ctx.shadowBlur = 0;
      }
      
      ctx.fillStyle = color;
      ctx.save();
      ctx.translate(particle.x, particle.y);
      ctx.rotate(particle.rotation);
      
      // Draw different shapes
      if (particle.shape === 0) {
        // Circle
        ctx.beginPath();
        ctx.arc(0, 0, particle.radius, 0, Math.PI * 2);
        ctx.fill();
      } else if (particle.shape === 1) {
        // Square
        ctx.fillRect(-particle.radius, -particle.radius, particle.radius * 2, particle.radius * 2);
      } else if (particle.shape === 2) {
        // Diamond
        ctx.beginPath();
        ctx.moveTo(0, -particle.radius);
        ctx.lineTo(particle.radius, 0);
        ctx.lineTo(0, particle.radius);
        ctx.lineTo(-particle.radius, 0);
        ctx.closePath();
        ctx.fill();
      } else if (particle.shape === 3) {
        // Snowflake
        const r = particle.radius;
        for (let i = 0; i < 6; i++) {
          ctx.beginPath();
          ctx.moveTo(0, 0);
          ctx.lineTo(0, r);
          ctx.stroke();
          
          // Add some branching to the snowflake
          ctx.beginPath();
          ctx.moveTo(0, r * 0.4);
          ctx.lineTo(r * 0.3, r * 0.7);
          ctx.stroke();
          
          ctx.beginPath();
          ctx.moveTo(0, r * 0.4);
          ctx.lineTo(-r * 0.3, r * 0.7);
          ctx.stroke();
          
          ctx.rotate(Math.PI / 3);
        }
      } else if (particle.shape === 4 && particle.codeSymbol) {
        // Code symbol
        ctx.font = `${particle.radius * 2}px monospace`;
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText(particle.codeSymbol, 0, 0);
      }
      
      ctx.restore();
      ctx.shadowBlur = 0;
    });
    
    // Continue animation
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
.ice-particles-canvas {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: -1;
  pointer-events: none;
  opacity: 0.6; // Increased opacity to make particles more visible
}
</style>
