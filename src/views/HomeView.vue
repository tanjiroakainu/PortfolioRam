<template>
  <div class="home">
    <section class="hero centered-hero">
      <div class="hero-content">
        <h1>
          <span class="greeting">2026 Comms</span>
          <span class="name">Raminder Jangao</span>
        </h1>
        <h2 class="title">
          Always open for Development.
        </h2>
        <p class="description">
          Accepting Commission. Kindly wait for my response.
        </p>

        <!-- Hero photos 1–3 from asset2 (slideshow) -->
        <div class="profile-image-container">
          <img
            :key="currentImageIndex"
            :src="currentImage"
            alt="Raminder Jangao – Portfolio"
            class="profile-image"
          >
          <div class="image-glow" />
          <div class="image-navigation">
            <span
              v-for="(_, index) in images"
              :key="index"
              :class="{ active: currentImageIndex === index }"
              :aria-label="`Photo ${index + 1} of 3`"
              @click="setCurrentImage(index)"
            />
          </div>
        </div>
        
        <!-- Social Media Links -->
        <div class="social-links">
          <a
            href="https://www.facebook.com/jangao2000"
            target="_blank"
            rel="noopener noreferrer"
            class="social-link facebook"
          >
            <i class="fab fa-facebook-f" />
            <div class="icon-pulse" />
          </a>
          <a
            href="https://www.facebook.com/asunezoe100"
            target="_blank"
            rel="noopener noreferrer"
            class="social-link facebook"
          >
            <i class="fab fa-facebook-f" />
            <div class="icon-pulse" />
          </a>
          <a
            href="https://www.facebook.com/profile.php?id=61577387592988"
            target="_blank"
            rel="noopener noreferrer"
            class="social-link facebook"
            title="Raminder Jangao (Facebook)"
          >
            <i class="fab fa-facebook-f" />
            <div class="icon-pulse" />
          </a>
          <a
            href="https://www.youtube.com/@FullstackDeveloper2000"
            target="_blank"
            rel="noopener noreferrer"
            class="social-link youtube"
            title="YouTube"
          >
            <i class="fab fa-youtube" />
            <div class="icon-pulse" />
          </a>
          <a
            href="https://github.com/raminderjangao"
            target="_blank"
            rel="noopener noreferrer"
            class="social-link github"
          >
            <i class="fab fa-github" />
            <div class="icon-pulse" />
          </a>
          <a
            href="mailto:contact@example.com"
            class="social-link email"
          >
            <i class="fas fa-envelope" />
            <div class="icon-pulse" />
          </a>
        </div>
        
        <!-- Tech Stack Icons -->
        <div class="tech-stack">
          <div class="tech-icons-large">
            <div class="tech-icon-wrapper vue">
              <i
                class="fab fa-vuejs tech-icon-large"
                title="Vue.js"
              />
              <div class="icon-glow vue" />
            </div>
            <div class="tech-icon-wrapper ts">
              <i
                class="fab fa-js-square tech-icon-large"
                title="TypeScript"
              />
              <div class="icon-glow ts" />
            </div>
          </div>
        </div>
      </div>
    </section>
    
    <!-- Quick Overview Section with Ice Theme -->
    <section class="overview ice-theme">
      <div class="container">
        <div class="overview-content">
          <h2 class="centered">
            💻 Programming Languages &amp; Frameworks
          </h2>
          <div class="overview-text ice-matrix-text programming-stack">
            <p class="ice-paragraph">
              <strong>💻 Windows and MacOS</strong><br>
              ✨ Docker, Kubernetes · ✨ Python (Flask, Django) Vue/React · ✨ PHP (Native, Laravel)
            </p>
            <p class="ice-paragraph">
              <strong>💻 Windows and MacOS</strong><br>
              ✨ Vue (Python, PHP Laravel / Node.js) · ✨ Angular (Python / Node.js) · ✨ React Native &gt; Laravel / Node.js / Python
            </p>
            <p class="ice-paragraph">
              ✨ TypeScript, JavaScript · ✨ JavaFX GUI or Console
            </p>
            <p class="ice-paragraph">
              <strong>💻 Windows and MacOS</strong><br>
              ✨ React Native / Supabase / Next.js · ✨ C# Console or GUI
            </p>
            <p class="ice-paragraph">
              <strong>💻 Windows and MacOS</strong><br>
              ✨ Flutter &gt; Dart (Web App &amp; Mobile) · ✨ Firebase · ✨ MySQL · ✨ MongoDB · ✨ Phone Android APK app
            </p>
            <p class="ice-paragraph">
              ✨ React Native Expo &gt; Mobile development · ✨ MySQL · ✨ MongoDB · ✨ SQLite · ✨ APK app
            </p>
            <p class="ice-paragraph">
              ✨ Java, Kotlin, Swift &gt; Mobile development · ✨ Phone Android APK app · ✨ Firebase &gt; CloudFunctions &gt; React
            </p>
            <p class="ice-paragraph">
              ✨ Ruby, Perl, Lua · ✨ Git-Commands · ✨ CSS Framework &gt; Bootstrap, Tailwind CSS, Bulma CSS · ✨ MySQL, MongoDB, SQLite
            </p>
            <p class="ice-paragraph">
              Vanilla HTML &amp; CSS – No dependencies, just clean, fast, and responsive. 🎯
            </p>
            <p class="ice-paragraph highlight-cta">
              From one-time builds to long-term capstone system — frontend, backend, database, APIs — unlimited refactoring until it's perfect.
            </p>
          </div>
          
          <div class="ice-cursor" />
        </div>
      </div>
    </section>
    
    <section class="skills">
      <h2 class="section-title centered">
        My Skills
      </h2>
      
      <!-- Skills Container -->
      <div class="skills-container">
        <!-- Frontend Skills -->
        <div class="skills-category">
          <h3 class="category-title">
            Frontend Frameworks
          </h3>
          <div class="skill-icons">
            <div class="skill-icon-item">
              <i
                class="fab fa-vuejs"
                title="Vue.js"
              />
              <span>Vue.js</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fab fa-react"
                title="React"
              />
              <span>React</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fab fa-angular"
                title="Angular"
              />
              <span>Angular</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fab fa-js-square"
                title="Next.js"
              />
              <span>Next.js</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fab fa-js-square"
                title="TypeScript"
              />
              <span>TypeScript</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fab fa-html5"
                title="HTML5"
              />
              <span>HTML5</span>
            </div>
          </div>
        </div>
        
        <!-- Backend Skills -->
        <div class="skills-category">
          <h3 class="category-title">
            Backend & Databases
          </h3>
          <div class="skill-icons">
            <div class="skill-icon-item">
              <i
                class="fab fa-python"
                title="Python"
              />
              <span>Python</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fas fa-fire"
                title="Flask"
              />
              <span>Flask</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fas fa-server"
                title="Django"
              />
              <span>Django</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fab fa-php"
                title="PHP"
              />
              <span>PHP</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fab fa-laravel"
                title="Laravel"
              />
              <span>Laravel</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fab fa-node-js"
                title="Node.js"
              />
              <span>Node.js</span>
            </div>
          </div>
        </div>
        
        <!-- Programming Languages -->
        <div class="skills-category">
          <h3 class="category-title">
            Languages & Mobile
          </h3>
          <div class="skill-icons">
            <div class="skill-icon-item">
              <i
                class="fab fa-js-square"
                title="JavaScript"
              />
              <span>JavaScript</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fab fa-java"
                title="Java"
              />
              <span>Java</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fas fa-hashtag"
                title="C#"
              />
              <span>C#</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fas fa-mobile-alt"
                title="Flutter"
              />
              <span>Flutter</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fas fa-mobile-alt"
                title="React Native"
              />
              <span>React Native</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fab fa-gem"
                title="Ruby"
              />
              <span>Ruby</span>
            </div>
          </div>
        </div>
        
        <!-- DevOps & Tools -->
        <div class="skills-category">
          <h3 class="category-title">
            DevOps & Cloud
          </h3>
          <div class="skill-icons">
            <div class="skill-icon-item">
              <i
                class="fab fa-docker"
                title="Docker"
              />
              <span>Docker</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fas fa-dharmachakra"
                title="Kubernetes"
              />
              <span>Kubernetes</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fas fa-fire"
                title="Firebase"
              />
              <span>Firebase</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fas fa-cloud"
                title="Supabase"
              />
              <span>Supabase</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fab fa-aws"
                title="AWS"
              />
              <span>AWS</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fab fa-github"
                title="GitHub"
              />
              <span>GitHub</span>
            </div>
          </div>
        </div>
        
        <!-- Frameworks & Others -->
        <div class="skills-category">
          <h3 class="category-title">
            Databases & Specialty
          </h3>
          <div class="skill-icons">
            <div class="skill-icon-item">
              <i
                class="fas fa-database"
                title="MySQL"
              />
              <span>MySQL</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fas fa-leaf"
                title="MongoDB"
              />
              <span>MongoDB</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fas fa-database"
                title="SQLite"
              />
              <span>SQLite</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fas fa-code"
                title="Perl"
              />
              <span>Perl</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fas fa-moon"
                title="Lua"
              />
              <span>Lua</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fas fa-window-restore"
                title="JavaFX"
              />
              <span>JavaFX</span>
            </div>
          </div>
        </div>
        
        <!-- APIs & Tools -->
        <div class="skills-category">
          <h3 class="category-title">
            APIs & Tools
          </h3>
          <div class="skill-icons">
            <div class="skill-icon-item">
              <i
                class="fas fa-terminal"
                title="CLI"
              />
              <span>CLI</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fas fa-sitemap"
                title="REST APIs"
              />
              <span>REST APIs</span>
            </div>
            <div class="skill-icon-item">
              <i
                class="fas fa-network-wired"
                title="Microservices"
              />
              <span>Microservices</span>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Original skills progress bars -->
      <div class="skill-categories">
        <SkillCategory 
          v-for="category in skillCategories" 
          :key="category.title" 
          :title="category.title" 
          :skills="category.skills" 
        />
      </div>
    </section>
    
    <!-- Three.js Projects Showcase (Added Below Social Links) -->
    <section class="threejs-showcase">
      <div class="container">
        <h2 class="section-title centered">
          <span class="text-gradient">3D Experiences</span>
        </h2>
        <p class="section-subtitle centered">
          Interactive 3D projects powered by Three.js
        </p>
        
        <div class="threejs-projects-home">
          <a
            href="https://react-house-weld.vercel.app/"
            target="_blank"
            class="project-icon-card threejs-card"
          >
            <div class="project-icon threejs-icon">
              <i class="fas fa-home" />
              <div class="threejs-glow" />
            </div>
            <h4>3D House Visualization</h4>
            <p>Interactive 3D house model with realistic lighting and material rendering</p>
            <span class="project-type">Three.js • Architecture</span>
          </a>
          
          <a
            href="https://3-dasdasdasd.vercel.app/"
            target="_blank"
            class="project-icon-card threejs-card"
          >
            <div class="project-icon threejs-icon">
              <i class="fas fa-gamepad" />
              <div class="threejs-glow" />
            </div>
            <h4>3D Interactive Experience</h4>
            <p>Immersive 3D environment with physics simulation and user interaction</p>
            <span class="project-type">Three.js • Interactive</span>
          </a>
          
          <a
            href="https://devram2.vercel.app/"
            target="_blank"
            class="project-icon-card threejs-card"
          >
            <div class="project-icon threejs-icon">
              <i class="fas fa-palette" />
              <div class="threejs-glow" />
            </div>
            <h4>3D Creative Showcase</h4>
            <p>Artistic 3D scene with dynamic animations and creative visual effects</p>
            <span class="project-type">Three.js • Creative</span>
          </a>
          
          <a
            href="https://3-d-simulation-iota.vercel.app/"
            target="_blank"
            rel="noopener noreferrer"
            class="project-icon-card threejs-card"
          >
            <div class="project-icon threejs-icon">
              <i class="fas fa-cube" />
              <div class="threejs-glow" />
            </div>
            <h4>Three.js Castle</h4>
            <p>Fullstack Developer — 3D simulation and interactive experience</p>
            <span class="project-type">Three.js • Simulation</span>
          </a>
        </div>
      </div>
    </section>
  </div>
</template>

<script lang="ts" setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';
import SkillCategory from '@/components/SkillCategory.vue';

// Hero photos 1–3 from asset2 – connected to the hero slideshow
import image1 from '@/assets/asset2/1.jpg';
import image2 from '@/assets/asset2/2.jpg';
import image3 from '@/assets/asset2/3.jpg';

const images = [image1, image2, image3];
const currentImageIndex = ref(0);
const currentImage = computed(() => images[currentImageIndex.value] ?? images[0]);
let slideshowInterval: number | null = null;

const setCurrentImage = (index: number) => {
  currentImageIndex.value = index;
};

const startSlideshow = () => {
  slideshowInterval = window.setInterval(() => {
    currentImageIndex.value = (currentImageIndex.value + 1) % images.length;
  }, 3000);
};

const skillCategories = ref([
  {
    title: 'Frontend',
    skills: [
      { name: 'Vue.js', level: 90 },
      { name: 'TypeScript', level: 85 },
      { name: 'React', level: 80 },
      { name: 'HTML/CSS', level: 95 }
    ]
  },
  {
    title: 'Backend',
    skills: [
      { name: 'Node.js', level: 85 },
      { name: 'Express', level: 80 },
      { name: 'Java', level: 75 },
      { name: 'Spring Boot', level: 70 }
    ]
  },
  {
    title: 'DevOps',
    skills: [
      { name: 'Docker', level: 80 },
      { name: 'Kubernetes', level: 70 },
      { name: 'CI/CD', level: 75 },
      { name: 'AWS', level: 75 }
    ]
  }
]);

onMounted(() => {
  // Start the image slideshow
  startSlideshow();
  
  // Trigger the skill progress animations when in view
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        const element = entry.target as HTMLElement;
        element.style.animation = 'progressAnimation 1.5s ease-out forwards';
      }
    });
  }, { threshold: 0.2 });
  
  // Observe all skill progress bars
  document.querySelectorAll('.skill-progress').forEach(el => {
    observer.observe(el);
  });
  
  // Add interactive hover effects to tech icons
  document.querySelectorAll('.tech-icon, .skill-icon-item').forEach(el => {
    el.addEventListener('mouseenter', () => {
      el.classList.add('animate__animated', 'animate__pulse');
    });
    
    el.addEventListener('mouseleave', () => {
      el.classList.remove('animate__animated', 'animate__pulse');
    });
  });
});

onUnmounted(() => {
  // Clear the slideshow interval when component is unmounted
  if (slideshowInterval) {
    clearInterval(slideshowInterval);
  }
});
</script>

<style lang="scss" scoped>
.skills-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 2rem;
  margin-bottom: 3rem;
}

.skills-category {
  background: rgba(30, 41, 59, 0.5);
  backdrop-filter: blur(5px);
  -webkit-backdrop-filter: blur(5px);
  border-radius: var(--border-radius-lg);
  padding: 1.5rem;
  box-shadow: var(--shadow-md);
  transition: var(--transition);
  border: 1px solid rgba(51, 65, 85, 0.5);
  
  &:hover {
    transform: translateY(-5px);
    box-shadow: var(--shadow-lg), 0 0 15px rgba(16, 185, 129, 0.2);
  }
  
  .category-title {
    text-align: center;
    margin-bottom: 1.5rem;
    color: var(--color-primary-light);
    position: relative;
    
    &::after {
      content: '';
      position: absolute;
      bottom: -0.5rem;
      left: 50%;
      transform: translateX(-50%);
      width: 50px;
      height: 2px;
      background: var(--gradient-emerald);
      border-radius: 2px;
    }
  }
}

.skill-icons {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
  
  .skill-icon-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    transition: transform 0.3s ease;
    
    i {
      font-size: 2rem;
      margin-bottom: 0.5rem;
      color: var(--color-primary-light);
      transition: var(--transition);
    }
    
    span {
      font-size: 0.85rem;
      color: var(--color-text-light);
    }
    
    &:hover {
      transform: translateY(-5px);
      
      i {
        color: var(--color-primary);
        text-shadow: 0 0 10px var(--color-primary-glow);
      }
    }
  }
}

.centered-hero {
  flex-direction: column;
  text-align: center;
  
  .hero-content {
    max-width: 800px;
    margin: 0 auto;
    
    .description {
      margin-left: auto;
      margin-right: auto;
    }
    
    .cta-buttons {
      justify-content: center;
    }
    
    .tech-stack {
      justify-content: center;
    }
  }
}

// Enhanced Tech Stack Icons
.tech-stack {
  margin-top: 3rem;
  display: flex;
  justify-content: center;
  align-items: center;
  
  .tech-icons-large {
    display: flex;
    gap: 2.5rem;
    margin-top: 1rem;
  }
  
  .tech-icon-wrapper {
    position: relative;
    transition: transform 0.3s ease;
    
    &:hover {
      transform: translateY(-8px) scale(1.1);
      
      .icon-glow {
        opacity: 0.8;
        transform: scale(1.2);
      }
    }
    
    .tech-icon-large {
      font-size: 4rem;
      position: relative;
      z-index: 2;
      
      &.fa-vuejs {
        color: #42b883;
      }
      
      &.fa-js-square {
        color: #3178c6;
      }
    }
    
    .icon-glow {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      width: 70px;
      height: 70px;
      border-radius: 50%;
      filter: blur(15px);
      z-index: 1;
      opacity: 0.5;
      transition: all 0.5s ease;
      
      &.vue {
        background-color: #42b883;
      }
      
      &.ts {
        background-color: #3178c6;
      }
    }
  }
}

// Profile Image Styling
.profile-image-container {
  position: relative;
  margin: 2rem auto;
  width: 300px;
  height: 300px;
  max-width: 100%; // Ensure the container doesn't overflow on mobile
  border-radius: var(--border-radius-lg);
  overflow: hidden;
  border: 4px solid var(--color-primary);
  box-shadow: 0 0 30px var(--color-primary-glow);
  animation: fadeInUp 0.8s forwards 0.9s;
  opacity: 0;
  transform: translateY(20px);
  
  .profile-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.5s ease;
    
    &:hover {
      transform: scale(1.05);
    }
  }
  
  .image-glow {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    border-radius: var(--border-radius-lg); // Changed from inherited to match container
    background: radial-gradient(circle at center, rgba(16, 185, 129, 0.2) 0%, transparent 70%);
    pointer-events: none;
    z-index: 2;
  }
  
  &::after {
    content: '';
    position: absolute;
    top: -5px;
    left: -5px;
    right: -5px;
    bottom: -5px;
    border-radius: var(--border-radius-lg); // Changed from 50% to match container
    background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-ice-dark) 100%);
    z-index: -1;
    opacity: 0.5;
    animation: rotate 10s linear infinite;
  }
  
  // Image slideshow navigation dots
  .image-navigation {
    position: absolute;
    bottom: 15px;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    gap: 8px;
    z-index: 3;
    
    span {
      width: 10px;
      height: 10px;
      background-color: rgba(255, 255, 255, 0.5);
      border-radius: 50%;
      cursor: pointer;
      transition: all 0.3s ease;
      
      &.active {
        background-color: var(--color-primary);
        transform: scale(1.2);
      }
      
      &:hover {
        background-color: var(--color-primary-light);
      }
    }
  }
}

// Social Media Links
.social-links {
  display: flex;
  justify-content: center;
  gap: 1.5rem;
  margin: 2rem 0;
  
  .social-link {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
    width: 50px;
    height: 50px;
    border-radius: 50%;
    font-size: 1.5rem;
    transition: all 0.3s ease;
    
    &::after {
      display: none;
    }
    
    &.facebook {
      background-color: #1877f2;
      color: white;
      
      &:hover {
        transform: translateY(-5px);
        box-shadow: 0 0 20px rgba(24, 119, 242, 0.7);
      }
    }
    
    .icon-pulse {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      border-radius: 50%;
      background: rgba(24, 119, 242, 0.8);
      z-index: -1;
      transform: scale(0.8);
      opacity: 0;
      animation: socialPulse 2s infinite;
    }
  }
}

@keyframes socialPulse {
  0% {
    transform: scale(0.8);
    opacity: 0.5;
  }
  50% {
    transform: scale(1.2);
    opacity: 0;
  }
  100% {
    transform: scale(0.8);
    opacity: 0.5;
  }
}

// Enhanced Ice Theme Matrix-style Overview Section Styling
.overview.ice-theme {
  padding: 5rem 0;
  background-color: transparent;
  position: relative;
  
  &::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: radial-gradient(circle at top right, rgba(59, 130, 246, 0.05), transparent 60%);
    z-index: 0;
    pointer-events: none;
  }
  
  .overview-content {
    position: relative;
    z-index: 1;
    max-width: 900px;
    margin: 0 auto;
    
    h2 {
      text-align: center;
      margin-bottom: 2.5rem;
      
      &::after {
        background: var(--gradient-ice);
      }
    }
  }
  
  .overview-text {
    font-family: var(--font-matrix);
    background: rgba(15, 23, 42, 0.7);
    padding: 2rem;
    border-radius: var(--border-radius-lg);
    border: 1px solid rgba(59, 130, 246, 0.3);
    box-shadow: 0 0 30px rgba(59, 130, 246, 0.2);
    position: relative;
    overflow: hidden;
    
    &::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: 
        linear-gradient(90deg, transparent 0%, rgba(59, 130, 246, 0.05) 50%, transparent 100%);
      animation: ice-matrix-scan 3s linear infinite;
      pointer-events: none;
    }
  }
  
  .ice-keyword {
    color: #bd93f9; // Purple for keywords
    font-weight: bold;
    text-shadow: 0 0 8px rgba(189, 147, 249, 0.6);
  }
  
  .ice-class {
    color: #8be9fd; // Cyan for class names
    font-weight: bold;
    text-shadow: 0 0 8px rgba(139, 233, 253, 0.6);
  }
  
  .ice-bracket {
    color: #f8f8f2; // White for brackets
    font-weight: bold;
    font-size: 1.2rem;
    text-shadow: 0 0 8px rgba(248, 248, 242, 0.6);
  }
  
  .ice-highlight {
    background: linear-gradient(90deg, var(--color-ice-dark) 0%, var(--color-ice) 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    text-fill-color: transparent;
    font-weight: bold;
    text-shadow: 0 0 15px var(--color-ice-glow);
  }
  
  .ice-function {
    color: #8be9fd; // Cyan for functions
    font-weight: bold;
    text-shadow: 0 0 8px rgba(139, 233, 253, 0.6);
  }
  
  .ice-variable {
    color: #9cd1ff; // Light blue for variables
    font-weight: bold;
    text-shadow: 0 0 8px rgba(156, 209, 255, 0.6);
  }
  
  .ice-string {
    color: #6bb9ff; // Blue for strings
    font-style: italic;
    text-shadow: 0 0 8px rgba(107, 185, 255, 0.6);
  }
  
  .overview-lead.ice-glitch-text {
    font-size: 1.4rem;
    color: var(--color-ice-light);
    margin: 1.5rem 0;
    line-height: 1.6;
    font-weight: 500;
    text-shadow: 0 0 15px var(--color-ice-glow);
    animation: ice-pulse-text 2s infinite alternate;
  }
  
  .ice-paragraph {
    margin-bottom: 1.5rem;
    font-size: 1.1rem;
    line-height: 1.8;
    color: var(--color-text-light);
    letter-spacing: 0.5px;
  }
  
  .programming-stack .ice-paragraph {
    margin-bottom: 0.75rem;
  }
  
  .programming-stack .highlight-cta {
    margin-top: 1rem;
    font-weight: 600;
    color: var(--color-primary-light);
  }
  
  .ice-cursor {
    display: inline-block;
    width: 10px;
    height: 20px;
    background-color: var(--color-ice);
    margin-left: 5px;
    animation: blink 1s step-end infinite;
  }
}

.ice-glitch-text {
  position: relative;
  animation: ice-glitch 5s infinite;
  
  &::before,
  &::after {
    content: attr(data-text);
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    opacity: 0.8;
  }
  
  &::before {
    animation: ice-glitch-effect 3s infinite;
    clip-path: polygon(0 0, 100% 0, 100% 45%, 0 45%);
    transform: translate(-0.025em, -0.0125em);
    opacity: 0.8;
  }
  
  &::after {
    animation: ice-glitch-effect 2s infinite;
    clip-path: polygon(0 80%, 100% 20%, 100% 100%, 0 100%);
    transform: translate(0.025em, 0.0125em);
    opacity: 0.8;
  }
}

@keyframes ice-matrix-scan {
  0% {
    background-position: -100% 0;
  }
  100% {
    background-position: 200% 0;
  }
}

@keyframes ice-pulse-text {
  0% {
    text-shadow: 0 0 5px var(--color-ice-glow);
  }
  100% {
    text-shadow: 0 0 15px var(--color-ice-glow), 0 0 20px var(--color-ice-glow);
  }
}

@keyframes ice-glitch-effect {
  0% {
    transform: translate(0);
  }
  20% {
    transform: translate(-3px, 3px);
  }
  40% {
    transform: translate(-3px, -3px);
  }
  60% {
    transform: translate(3px, 3px);
  }
  80% {
    transform: translate(3px, -3px);
  }
  100% {
    transform: translate(0);
  }
}

// Add responsive styling for the ice overview section
@media (max-width: 768px) {
  .overview.ice-theme {
    padding: 4rem 0;
    
    .overview-text {
      padding: 1.5rem;
    }
    
    .code-line {
      font-size: 1rem;
    }
    
    .overview-lead.ice-glitch-text {
      font-size: 1.2rem;
    }
    
    .ice-paragraph {
      font-size: 0.95rem;
    }
  }
}

// Add responsive styling for the overview section
@media (max-width: 768px) {
  .overview {
    padding: 4rem 0;
    
    .overview-text {
      padding: 1.5rem;
    }
    
    .code-line {
      font-size: 1rem;
    }
    
    .overview-lead {
      font-size: 1.2rem;
    }
    
    .matrix-paragraph {
      font-size: 0.95rem;
    }
  }
}

@media (max-width: 768px) {
  .profile-image-container {
    width: 250px; // Slightly smaller on mobile
    height: 250px;
  }
}

// Three.js Projects Showcase Styles
.threejs-showcase {
  padding: 4rem 0;
  position: relative;
  background: linear-gradient(180deg, rgba(15, 23, 42, 0) 0%, rgba(59, 130, 246, 0.05) 100%);
  
  .section-title {
    font-size: 2.2rem;
    margin-bottom: 0.5rem;
    
    .text-gradient {
      background: linear-gradient(to right, var(--color-ice-dark), var(--color-ice-light));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      text-fill-color: transparent;
    }
  }
  
  .section-subtitle {
    color: var(--color-text-light);
    font-size: 1.1rem;
    margin-bottom: 3rem;
    max-width: 600px;
    margin-left: auto;
    margin-right: auto;
  }
  
  .threejs-projects-home {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
    max-width: 1200px;
    margin: 0 auto;
    
    .project-icon-card {
      background: rgba(15, 23, 42, 0.7);
      border-radius: var(--border-radius);
      padding: 2rem 1.5rem;
      text-align: center;
      transition: all 0.4s ease;
      display: flex;
      flex-direction: column;
      align-items: center;
      box-shadow: var(--shadow-md);
      border: 1px solid rgba(59, 130, 246, 0.3);
      text-decoration: none;
      position: relative;
      overflow: hidden;
      
      /* Enhanced for touch devices */
      @media (hover: none) {
        /* Create a larger invisible tap target for better mobile UX */
        &::after {
          content: '';
          position: absolute;
          top: -10px;
          left: -10px;
          right: -10px;
          bottom: -10px;
          z-index: -1;
        }
        
        /* Add slight visual feedback on touch */
        &:active {
          transform: translateY(-3px);
          background: rgba(25, 38, 58, 0.8);
        }
      }
      
      &::before {
        content: '';
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 3px;
        background: var(--gradient-ice);
        transform: scaleX(0);
        transform-origin: left;
        transition: transform 0.5s ease;
      }
      
      &:hover {
        transform: translateY(-8px);
        box-shadow: var(--shadow-lg), 0 10px 20px rgba(59, 130, 246, 0.2);
        
        &::before {
          transform: scaleX(1);
        }
        
        .project-icon.threejs-icon {
          transform: scale(1.1);
          box-shadow: 0 0 25px var(--color-ice-glow);
        }
      }
      
      .project-icon.threejs-icon {
        width: 70px;
        height: 70px;
        background: var(--gradient-ice);
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        margin-bottom: 1.5rem;
        transition: all 0.4s ease;
        box-shadow: 0 0 15px var(--color-ice-glow);
        position: relative;
        
        i {
          font-size: 1.75rem;
          color: rgba(255, 255, 255, 0.9);
          transition: all 0.3s ease;
        }
        
        .threejs-glow {
          position: absolute;
          top: 0;
          left: 0;
          right: 0;
          bottom: 0;
          border-radius: 50%;
          background: radial-gradient(circle at center, rgba(59, 130, 246, 0.3) 0%, transparent 70%);
          z-index: 1;
          pointer-events: none;
          animation: pulse 3s ease-in-out infinite alternate;
        }
      }
      
      h4 {
        font-size: 1.25rem;
        margin-bottom: 0.75rem;
        color: var(--color-ice-light);
        font-weight: 600;
      }
      
      p {
        font-size: 0.95rem;
        line-height: 1.5;
        color: var(--color-text-light);
        margin-bottom: 1rem;
        flex-grow: 1;
      }
      
      .project-type {
        font-size: 0.85rem;
        color: var(--color-text-muted);
        background: rgba(51, 65, 85, 0.3);
        padding: 0.35rem 0.8rem;
        border-radius: 20px;
        display: inline-block;
      }
    }
  }
}

@media (max-width: 992px) {
  .threejs-showcase {
    padding: 3rem 0;
    
    .threejs-projects-home {
      grid-template-columns: repeat(3, 1fr);
      gap: 1rem;
    }
  }
}

@media (max-width: 768px) {
  .threejs-showcase {
    padding: 2.5rem 0;
    
    .section-title {
      font-size: 1.8rem;
    }
    
    .section-subtitle {
      font-size: 1rem;
      margin-bottom: 2rem;
    }
    
    .threejs-projects-home {
      grid-template-columns: repeat(2, 1fr);
      gap: 1rem;
      
      .project-icon-card {
        padding: 1.5rem 1rem;
        
        .project-icon.threejs-icon {
          width: 60px;
          height: 60px;
          margin-bottom: 1rem;
          
          i {
            font-size: 1.5rem;
          }
        }
        
        h4 {
          font-size: 1.1rem;
          margin-bottom: 0.5rem;
        }
        
        p {
          font-size: 0.9rem;
          margin-bottom: 0.75rem;
        }
        
        .project-type {
          font-size: 0.8rem;
          padding: 0.25rem 0.6rem;
        }
      }
    }
  }
}

@media (max-width: 480px) {
  .threejs-showcase {
    padding: 2rem 0;
    
    .section-title {
      font-size: 1.6rem;
    }
    
    .section-subtitle {
      font-size: 0.9rem;
      margin-bottom: 1.5rem;
    }
    
    .threejs-projects-home {
      grid-template-columns: 1fr;
      gap: 1.25rem;
      
      .project-icon-card {
        max-width: 100%;
        padding: 1.75rem 1.25rem;
        
        .project-icon.threejs-icon {
          width: 65px;
          height: 65px;
          margin-bottom: 1.25rem;
          
          i {
            font-size: 1.6rem;
          }
        }
        
        h4 {
          font-size: 1.2rem;
          margin-bottom: 0.75rem;
        }
        
        p {
          font-size: 0.95rem;
          margin-bottom: 1rem;
        }
      }
    }
  }
}
</style>
