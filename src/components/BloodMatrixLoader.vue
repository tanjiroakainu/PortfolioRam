<template>
  <div
    class="blood-matrix-loader"
    :class="{ 'fade-out': isFadingOut }"
    @mousemove="updateCustomCursor"
  >
    <canvas
      ref="canvas"
      class="blood-matrix-canvas"
    />
    
    <!-- Custom Matrix Cursor -->
    <div
      class="matrix-cursor-container"
      :style="{ left: `${cursorPos.x}px`, top: `${cursorPos.y}px` }"
    >
      <div class="matrix-cursor-inner" />
      <div class="matrix-cursor-outer" />
    </div>
    
    <!-- Enhanced Random Popup Messages -->
    <div 
      v-for="(popup, index) in activePopups" 
      :key="index" 
      class="matrix-popup"
      :class="[popup.type, popup.animation]"
      :style="{ 
        left: `${popup.x}%`, 
        top: `${popup.y}%`,
        opacity: popup.opacity,
        transform: `scale(${popup.scale}) ${popup.transform || ''}`,
        zIndex: popup.zIndex
      }"
    >
      {{ popup.text }}
    </div>
    
    <div class="loader-content">
      <h1 class="loader-text">
        Hello World
      </h1>
      <p class="loader-subtitle">
        System Developer with Role-Based System Mastery
      </p>
      <div class="loader-tech">
        <span class="tech-badge">Vue.js</span>
        <span class="tech-badge">TypeScript</span>
      </div>
      <div class="progress-container">
        <div class="progress-bar">
          <div
            class="progress"
            :style="{ width: `${progress}%` }"
          />
        </div>
        <div class="progress-text">
          Loading... {{ Math.floor(progress) }}%
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive, onMounted, onUnmounted, watch } from 'vue';

interface Popup {
  text: string;
  x: number;
  y: number;
  opacity: number;
  scale: number;
  type: string;
  animation: string;
  transform?: string;
  zIndex: number;
}

const canvas = ref<HTMLCanvasElement | null>(null);
const isFadingOut = ref(false);
const progress = ref(0);
const loadingTime = 15000; // 15 seconds
const progressInterval = 50; // Update progress every 50ms
const _popupIntervalBase = 500; // Base interval for popups
let animationId: number = 0;
let progressTimer: number | null = null;
let popupTimer: number | null = null;
let popupTimers: number[] = []; // Store all popup timers

// Custom cursor position
const cursorPos = reactive({ x: 0, y: 0 });
const updateCustomCursor = (e: MouseEvent) => {
  cursorPos.x = e.clientX;
  cursorPos.y = e.clientY;
};

// Enhanced popup messages with better content and categories
const popupMessages = [
  // Questions - red styling
  { text: "What kind of systems are we talking about?", type: "question", animation: "slide-right" },
  { text: "What's up client?", type: "question", animation: "slide-left" },
  { text: "How are you?", type: "question", animation: "slide-top" },
  { text: "Need a role-based access control system?", type: "question", animation: "slide-bottom" },
  { text: "Looking for a custom enterprise solution?", type: "question", animation: "fade" },
  { text: "Do you need help with a capstone project?", type: "question", animation: "zoom" },
  { text: "Want to see my portfolio?", type: "question", animation: "slide-right" },
  { text: "Interested in full-stack development?", type: "question", animation: "slide-left" },
  { text: "Need a system with multiple user roles?", type: "question", animation: "zoom" },
  
  // Skills & expertise - blue styling
  { text: "I specialize in role-based systems", type: "info", animation: "slide-top" },
  { text: "Portfolio built with TypeScript & Vue", type: "info", animation: "slide-left" },
  { text: "Full-stack development expertise", type: "info", animation: "slide-right" },
  { text: "Enterprise solutions architect", type: "info", animation: "slide-bottom" },
  { text: "Scalable system design specialist", type: "info", animation: "fade" },
  { text: "Custom workflow automations", type: "info", animation: "zoom" },
  { text: "Database optimization expert", type: "info", animation: "slide-left" },
  { text: "API integration specialist", type: "info", animation: "slide-top" },
  { text: "Authentication & authorization expert", type: "info", animation: "slide-right" },
  
  // Tech stack - green styling
  { text: "Vue.js frontend development", type: "tech", animation: "slide-top" },
  { text: "TypeScript type safety", type: "tech", animation: "slide-right" },
  { text: "Node.js backend solutions", type: "tech", animation: "slide-left" },
  { text: "RESTful API development", type: "tech", animation: "zoom" },
  { text: "SQL & NoSQL databases", type: "tech", animation: "slide-bottom" },
  { text: "Docker containerization", type: "tech", animation: "fade" },
  { text: "CI/CD pipeline automation", type: "tech", animation: "slide-top" },
  { text: "React component architecture", type: "tech", animation: "slide-right" },
  { text: "RBAC implementation patterns", type: "tech", animation: "zoom" },
  
  // Project types - purple styling  
  { text: "Complex thesis applications", type: "project", animation: "zoom" },
  { text: "Capstone project development", type: "project", animation: "slide-right" },
  { text: "Enterprise resource planning", type: "project", animation: "slide-left" },
  { text: "Content management systems", type: "project", animation: "slide-bottom" },
  { text: "E-commerce platforms", type: "project", animation: "slide-top" },
  { text: "Mobile app development", type: "project", animation: "fade" },
  { text: "Data visualization dashboards", type: "project", animation: "zoom" },
  { text: "User management systems", type: "project", animation: "slide-left" },
  { text: "Custom inventory solutions", type: "project", animation: "slide-right" }
];

const activePopups = ref<Popup[]>([]);

// Enhanced popup creation with better positioning and animations
const addRandomPopup = () => {
  // Use a much lower maximum for a cleaner look
  const maxPopups = 5; // Fixed maximum regardless of progress
  
  if (activePopups.value.length >= maxPopups) {
    // Remove oldest popup when too many are active
    const oldestPopup = activePopups.value[0];
    activePopups.value[0].opacity = 0;
    activePopups.value[0].scale = 0.8;
    
    setTimeout(() => {
      activePopups.value = activePopups.value.filter(p => p !== oldestPopup);
    }, 300);
    return; // Don't add a new one if we're at the limit
  }
  
  // Use weighted random selection to prevent too many of the same type
  const typeWeights = { question: 25, info: 25, tech: 25, project: 25 };
  
  // Adjust weights based on current popup distribution
  const currentTypes = activePopups.value.reduce((acc, popup) => {
    acc[popup.type] = (acc[popup.type] || 0) + 1;
    return acc;
  }, {} as Record<string, number>);
  
  // Reduce weight for over-represented types
  Object.keys(currentTypes).forEach(type => {
    if (currentTypes[type] >= 2) {
      typeWeights[type as keyof typeof typeWeights] = 10;
    }
  });
  
  // Select message type based on weights
  const totalWeight = Object.values(typeWeights).reduce((sum, weight) => sum + weight, 0);
  let randomWeight = Math.random() * totalWeight;
  let selectedType = "info";
  
  for (const [type, weight] of Object.entries(typeWeights)) {
    if (randomWeight <= weight) {
      selectedType = type;
      break;
    }
    randomWeight -= weight;
  }
  
  // Filter messages by selected type
  const typeMessages = popupMessages.filter(msg => msg.type === selectedType);
  const randomMessage = typeMessages[Math.floor(Math.random() * typeMessages.length)];
  
  // Calculate position ensuring better distribution
  // Create a grid-based positioning system for better distribution
  const gridSize = 4; // 4x4 grid
  const gridCells = gridSize * gridSize;
  const usedCells = new Set(activePopups.value.map(p => 
    Math.floor(p.x / (100/gridSize)) + Math.floor(p.y / (100/gridSize)) * gridSize
  ));
  
  let cellIndex;
  let x, y;
  
  // Try to find an unused cell
  if (usedCells.size < gridCells) {
    do {
      cellIndex = Math.floor(Math.random() * gridCells);
    } while (usedCells.has(cellIndex));
    
    const cellX = cellIndex % gridSize;
    const cellY = Math.floor(cellIndex / gridSize);
    
    // Add some randomness within the cell
    x = (cellX * (100/gridSize)) + Math.random() * (100/gridSize - 15);
    y = (cellY * (100/gridSize)) + Math.random() * (100/gridSize - 15);
  } else {
    // If all cells are used, just pick a random position
    x = Math.random() * 70 + 15;
    y = Math.random() * 70 + 15;
  }
  
  // Random rotation for some popups
  const rotation = Math.random() > 0.7 ? `rotate(${Math.random() * 6 - 3}deg)` : '';
  
  const newPopup: Popup = {
    text: randomMessage.text,
    x,
    y,
    opacity: 0,
    scale: 0.5,
    type: randomMessage.type,
    animation: randomMessage.animation,
    transform: rotation,
    zIndex: Math.floor(Math.random() * 5) + 5 // Random z-index for layering effect
  };
  
  activePopups.value.push(newPopup);
  
  // Animate in
  setTimeout(() => {
    const index = activePopups.value.indexOf(newPopup);
    if (index !== -1) {
      activePopups.value[index].opacity = 1;
      activePopups.value[index].scale = 1;
    }
  }, 10);
  
  // Remove after display time with variable duration based on loading progress
  // Longer display time at the beginning, shorter as loading progresses
  const _displayMultiplier = Math.max(0.5, 1 - (progress.value / 100)); // 1.0 at start, 0.5 at end
  const displayTime = 4000 + Math.random() * 3000; // 4-7 seconds display time
  
  const removeTimer = setTimeout(() => {
    const index = activePopups.value.indexOf(newPopup);
    if (index !== -1) {
      activePopups.value[index].opacity = 0;
      activePopups.value[index].scale = 0.8;
      
      setTimeout(() => {
        activePopups.value = activePopups.value.filter(p => p !== newPopup);
      }, 500);
    }
  }, displayTime);
  
  // Store the timer for cleanup
  popupTimers.push(removeTimer);
};

// Speed up popups as loading progresses
const scheduleNextPopup = () => {
  if (isFadingOut.value) return;
  
  // Much longer interval between popups (2-3.5 seconds) for a calmer experience
  const baseInterval = 2000; // 2 seconds base
  const randomVariation = Math.random() * 1500; // 0-1.5 second random variation
  const interval = baseInterval + randomVariation;
  
  // Limit total active popups to a reasonable number
  const maxConcurrentPopups = 5; // Reduce maximum concurrent popups
  
  popupTimer = window.setTimeout(() => {
    // Only add a new popup if we're under the limit
    if (activePopups.value.length < maxConcurrentPopups) {
      addRandomPopup();
    }
    scheduleNextPopup();
  }, interval);
};

const emit = defineEmits(['complete']);

// Watch for loading progress to add effects
watch(progress, (newValue) => {
  // Adjust thresholds to have fewer bursts of popups
  if (newValue >= 30 && newValue < 31) {
    // Single burst at 30%
    setTimeout(() => addRandomPopup(), 100);
    setTimeout(() => addRandomPopup(), 300);
  } else if (newValue >= 60 && newValue < 61) {
    // Single burst at 60%
    setTimeout(() => addRandomPopup(), 100);
    setTimeout(() => addRandomPopup(), 300);
  } else if (newValue >= 90 && newValue < 91) {
    // Final burst near completion
    setTimeout(() => addRandomPopup(), 100);
    setTimeout(() => addRandomPopup(), 300);
    setTimeout(() => addRandomPopup(), 500);
  }
});

onMounted(() => {
  if (!canvas.value) return;
  
  // Initialize cursor position
  cursorPos.x = window.innerWidth / 2;
  cursorPos.y = window.innerHeight / 2;
  
  const ctx = canvas.value.getContext('2d');
  if (!ctx) return;
  
  // Canvas sizing
  const resizeCanvas = () => {
    if (!canvas.value || !ctx) return;
    canvas.value.width = window.innerWidth;
    canvas.value.height = window.innerHeight;
  };
  
  resizeCanvas();
  window.addEventListener('resize', resizeCanvas);
  
  // Blood Matrix effect
  const fontSize = 14;
  const columns = Math.floor(window.innerWidth / fontSize);
  const drops: number[] = [];
  const speeds: number[] = [];
  
  // Initialize drops
  for (let i = 0; i < columns; i++) {
    drops[i] = Math.floor(Math.random() * -100);
    speeds[i] = Math.random() * 0.5 + 0.5;
  }
  
  // Characters for blood matrix (similar but more ominous)
  const bloodMatrixChars = 
    'αβγδεζηθικλμνξοπρστυφχψωАБВГДЕЖЗИЙКЛМНОПРСТУФХЦЧШЩЪЫЬЭЮЯ01234567890†‡§¶';
  
  const draw = () => {
    if (!ctx || !canvas.value) return;
    
    // Semi-transparent black background for better trail effect
    ctx.fillStyle = 'rgba(0, 0, 0, 0.05)';
    ctx.fillRect(0, 0, canvas.value.width, canvas.value.height);
    
    // Draw each drop
    for (let i = 0; i < drops.length; i++) {
      // Random character
      const text = bloodMatrixChars[Math.floor(Math.random() * bloodMatrixChars.length)];
      
      // Coordinates
      const x = i * fontSize;
      const y = drops[i] * fontSize;
      
      // Random opacity for flickering effect
      const brightness = Math.random() * 0.7 + 0.3;
      
      // Blood colors with random variations
      const isHighlight = Math.random() > 0.85;
      const rValue = isHighlight ? 220 : 180; // Brighter or darker red
      const gValue = Math.floor(Math.random() * 20); // Very little green
      const bValue = Math.floor(Math.random() * 20); // Very little blue
      
      ctx.font = `${fontSize}px monospace`;
      ctx.fillStyle = `rgba(${rValue}, ${gValue}, ${bValue}, ${brightness})`;
      
      // Add glow to some characters
      if (isHighlight) {
        ctx.shadowColor = 'rgba(255, 0, 0, 0.7)';
        ctx.shadowBlur = 10;
      } else {
        ctx.shadowBlur = 0;
      }
      
      // Draw the character if it's visible
      if (y > 0 && y < canvas.value.height) {
        ctx.fillText(text, x, y);
      }
      
      // Reset shadow
      ctx.shadowBlur = 0;
      
      // Reset drop when it reaches bottom
      if (y > canvas.value.height || Math.random() > 0.995) {
        drops[i] = 0;
      }
      
      // Move the drop
      drops[i] += speeds[i];
    }
    
    // Continue animation
    animationId = requestAnimationFrame(draw);
  };
  
  // Start animation
  draw();
  
  // Start popup animation with less popups initially
  // Just show 2 popups at the beginning instead of 4
  for (let i = 0; i < 2; i++) {
    setTimeout(() => addRandomPopup(), i * 300);
  }
  
  // Schedule recurring popups with longer intervals
  setTimeout(() => {
    scheduleNextPopup();
  }, 1500); // Wait a bit longer before starting regular popups
  
  // Progress bar
  const progressStep = 100 / (loadingTime / progressInterval);
  progressTimer = window.setInterval(() => {
    progress.value += progressStep;
    
    if (progress.value >= 100) {
      // Clear all timers
      clearInterval(progressTimer!);
      if (popupTimer) clearTimeout(popupTimer);
      popupTimers.forEach(timer => clearTimeout(timer));
      
      // Don't immediately fade out - show all current popups for a moment
      setTimeout(() => {
        isFadingOut.value = true;
        
        // Signal completion after fade out animation
        setTimeout(() => {
          emit('complete');
        }, 1000); // Match fade-out duration
      }, 1000); // Pause before fade-out
    }
  }, progressInterval);
});

onUnmounted(() => {
  // Clean up
  if (animationId) {
    cancelAnimationFrame(animationId);
  }
  
  if (progressTimer) {
    clearInterval(progressTimer);
  }
  
  if (popupTimer) {
    clearTimeout(popupTimer);
  }
  
  // Clear all popup timers
  popupTimers.forEach(timer => clearTimeout(timer));
  
  window.removeEventListener('resize', () => {});
});
</script>

<style lang="scss" scoped>
.blood-matrix-loader {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 9999;
  background-color: #000;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  transition: opacity 1s ease;
  cursor: none;
  
  &.fade-out {
    opacity: 0;
  }
}

.blood-matrix-canvas {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: -1;
}

// Custom Matrix Cursor
.matrix-cursor-container {
  position: fixed;
  pointer-events: none;
  z-index: 10000;
  mix-blend-mode: difference;
  
  .matrix-cursor-inner {
    position: absolute;
    width: 8px;
    height: 8px;
    background-color: #ff0000;
    border-radius: 50%;
    transform: translate(-50%, -50%);
    box-shadow: 0 0 8px rgba(255, 0, 0, 0.8);
    opacity: 0.8;
    animation: pulse-cursor 1.5s infinite alternate;
  }
  
  .matrix-cursor-outer {
    position: absolute;
    width: 24px;
    height: 24px;
    border: 2px solid #ff0000;
    border-radius: 50%;
    transform: translate(-50%, -50%);
    opacity: 0.6;
    box-shadow: 0 0 15px rgba(255, 0, 0, 0.5);
    
    &::before, &::after {
      content: '';
      position: absolute;
      background-color: #ff0000;
      opacity: 0.7;
    }
    
    &::before {
      top: 50%;
      left: -8px;
      right: -8px;
      height: 1px;
      transform: translateY(-50%);
    }
    
    &::after {
      left: 50%;
      top: -8px;
      bottom: -8px;
      width: 1px;
      transform: translateX(-50%);
    }
  }
}

// Enhanced Random Popup Messages
.matrix-popup {
  position: absolute;
  padding: 0.75rem 1.5rem;
  border-radius: 6px;
  font-family: var(--font-matrix);
  font-size: 1rem;
  max-width: 300px;
  pointer-events: none;
  transition: all 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  box-shadow: 0 0 20px rgba(0, 0, 0, 0.6);
  text-shadow: 0 0 3px rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(3px);
  letter-spacing: 0.5px;
  line-height: 1.4;
  
  // Different popup types with distinct styling
  &.question {
    background-color: rgba(100, 0, 0, 0.85);
    border: 1px solid #ff3333;
    color: #ffdddd;
    transform-origin: left center;
    
    &::before {
      content: "?";
      position: absolute;
      top: -10px;
      left: -10px;
      background: #ff3333;
      color: #000;
      width: 24px;
      height: 24px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: bold;
      font-size: 16px;
    }
  }
  
  &.info {
    background-color: rgba(0, 60, 120, 0.85);
    border: 1px solid #3399ff;
    color: #d0e6ff;
    transform-origin: right center;
    
    &::before {
      content: "i";
      position: absolute;
      top: -10px;
      right: -10px;
      background: #3399ff;
      color: #000;
      width: 24px;
      height: 24px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: bold;
      font-style: italic;
      font-size: 16px;
    }
  }
  
  &.tech {
    background-color: rgba(0, 80, 40, 0.85);
    border: 1px solid #33cc99;
    color: #d0ffec;
    transform-origin: center bottom;
    
    &::before {
      content: "<>";
      position: absolute;
      top: -10px;
      left: 50%;
      transform: translateX(-50%);
      background: #33cc99;
      color: #000;
      width: 30px;
      height: 24px;
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: bold;
      font-size: 12px;
      font-family: monospace;
    }
  }
  
  &.project {
    background-color: rgba(80, 0, 100, 0.85);
    border: 1px solid #cc66ff;
    color: #f1d0ff;
    transform-origin: center top;
    
    &::before {
      content: "⚙";
      position: absolute;
      bottom: -10px;
      right: -10px;
      background: #cc66ff;
      color: #000;
      width: 24px;
      height: 24px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: bold;
      font-size: 12px;
    }
  }
  
  // Animation variations
  &.slide-right {
    animation: slide-in-right 0.5s forwards, float 3s ease-in-out infinite alternate;
  }
  
  &.slide-left {
    animation: slide-in-left 0.5s forwards, float 4s ease-in-out infinite alternate;
  }
  
  &.slide-top {
    animation: slide-in-top 0.5s forwards, float 3.5s ease-in-out infinite alternate;
  }
  
  &.slide-bottom {
    animation: slide-in-bottom 0.5s forwards, float 4.5s ease-in-out infinite alternate;
  }
  
  &.zoom {
    animation: zoom-in 0.5s forwards, pulse 3s ease-in-out infinite alternate;
  }
  
  &.fade {
    animation: fade-in 0.5s forwards, glow 4s ease-in-out infinite alternate;
  }
}

.loader-content {
  z-index: 1;
  text-align: center;
  padding: 2rem;
  position: relative;
  
  &::before {
    content: '';
    position: absolute;
    top: -30px;
    left: -30px;
    right: -30px;
    bottom: -30px;
    background: radial-gradient(circle, rgba(40, 0, 0, 0.6) 0%, transparent 70%);
    z-index: -1;
    filter: blur(20px);
  }
  
  .loader-text {
    font-size: 5rem;
    font-family: var(--font-heading);
    margin-bottom: 1rem;
    text-shadow: 0 0 10px rgba(255, 0, 0, 0.7);
    animation: pulse 2s infinite alternate;
    background: linear-gradient(135deg, #ff0000 0%, #aa0000 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    text-fill-color: transparent;
  }
  
  .loader-subtitle {
    font-size: 1.5rem;
    color: rgba(255, 255, 255, 0.7);
    margin-bottom: 1.5rem;
    font-family: var(--font-matrix);
    text-shadow: 0 0 8px rgba(255, 0, 0, 0.6);
  }
  
  .loader-tech {
    display: flex;
    justify-content: center;
    gap: 1rem;
    margin-bottom: 2rem;
    
    .tech-badge {
      padding: 0.5rem 1rem;
      background-color: rgba(100, 0, 0, 0.5);
      border: 1px solid #ff3333;
      border-radius: 4px;
      font-size: 0.9rem;
      font-family: var(--font-matrix);
      color: #ffcccc;
      box-shadow: 0 0 10px rgba(255, 0, 0, 0.4);
    }
  }
}

.progress-container {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;
  margin-top: 0.5rem;
}

.progress-text {
  color: #ffcccc;
  font-family: var(--font-matrix);
  margin-top: 0.5rem;
  font-size: 0.9rem;
  letter-spacing: 1px;
  text-shadow: 0 0 5px rgba(255, 0, 0, 0.7);
  text-align: center;
  width: 100%;
}

.progress-bar {
  width: 300px;
  margin: 0 auto;
  height: 6px;
  background-color: rgba(50, 0, 0, 0.5);
  border-radius: 3px;
  overflow: hidden;
  position: relative;
  
  &::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, 
      transparent 0%, 
      rgba(255, 255, 255, 0.1) 50%, 
      transparent 100%);
    animation: progress-shimmer 2s linear infinite;
    z-index: 2;
  }
  
  .progress {
    height: 100%;
    background: linear-gradient(to right, #aa0000, #ff0000);
    transition: width 0.3s ease;
    box-shadow: 0 0 10px rgba(255, 0, 0, 0.7);
  }
}

// Animation keyframes
@keyframes pulse {
  from {
    text-shadow: 0 0 10px rgba(255, 0, 0, 0.7);
  }
  to {
    text-shadow: 0 0 20px rgba(255, 0, 0, 1);
  }
}

@keyframes pulse-cursor {
  from {
    box-shadow: 0 0 5px rgba(255, 0, 0, 0.7);
    opacity: 0.6;
  }
  to {
    box-shadow: 0 0 15px rgba(255, 0, 0, 1);
    opacity: 1;
  }
}

@keyframes progress-shimmer {
  0% {
    transform: translateX(-100%);
  }
  100% {
    transform: translateX(100%);
  }
}

@keyframes float {
  0% {
    transform: translateY(0) scale(1);
  }
  100% {
    transform: translateY(-8px) scale(1.03);
  }
}

@keyframes glow {
  0% {
    box-shadow: 0 0 5px rgba(255, 255, 255, 0.5);
  }
  100% {
    box-shadow: 0 0 15px rgba(255, 255, 255, 0.8);
  }
}

@keyframes slide-in-right {
  from {
    transform: translateX(-30px) scale(0.8);
    opacity: 0;
  }
  to {
    transform: translateX(0) scale(1);
    opacity: 1;
  }
}

@keyframes slide-in-left {
  from {
    transform: translateX(30px) scale(0.8);
    opacity: 0;
  }
  to {
    transform: translateX(0) scale(1);
    opacity: 1;
  }
}

@keyframes slide-in-top {
  from {
    transform: translateY(30px) scale(0.8);
    opacity: 0;
  }
  to {
    transform: translateY(0) scale(1);
    opacity: 1;
  }
}

@keyframes slide-in-bottom {
  from {
    transform: translateY(-30px) scale(0.8);
    opacity: 0;
  }
  to {
    transform: translateY(0) scale(1);
    opacity: 1;
  }
}

@keyframes zoom-in {
  from {
    transform: scale(0.3);
    opacity: 0;
  }
  to {
    transform: scale(1);
    opacity: 1;
  }
}

@keyframes fade-in {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@media (max-width: 768px) {
  .loader-content {
    .loader-text {
      font-size: 3rem;
    }
    
    .loader-subtitle {
      font-size: 1.2rem;
    }
  }
  
  .progress-bar {
    width: 250px;
  }
  
  .matrix-popup {
    font-size: 0.9rem;
    max-width: 250px;
    padding: 0.6rem 1rem;
  }
}
</style>
