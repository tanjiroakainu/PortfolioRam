<template>
  <div class="about-page ice-theme">
    <IceParticles />
    
    <PageHeader 
      title="2026 Comms" 
      subtitle="Always open for Development. Accepting Commission. Kindly wait for my response."
    />
    
    <!-- Photos 4–6 from asset2, below commission text -->
    <section class="about-hero-slideshow container">
      <div class="about-slideshow-wrap">
        <img
          :key="aboutSlideIndex"
          :src="aboutSlideImage"
          alt="Raminder Jangao – Portfolio"
          class="about-slideshow-photo"
        >
        <div class="about-slideshow-glow" />
        <div class="about-slideshow-dots">
          <span
            v-for="(_, idx) in aboutSlides"
            :key="idx"
            :class="{ active: aboutSlideIndex === idx }"
            :aria-label="`Photo ${idx + 1} of 3`"
            @click="setAboutSlide(idx)"
          />
        </div>
      </div>
    </section>
    
    <section class="about-intro container">
      <div class="about-photo-wrap">
        <img
          src="@/assets/images/raminder-about.png"
          alt="Raminder Jangao - Full Stack Developer"
          class="about-photo"
        >
        <div class="image-ice-glow" />
      </div>
      <h2 class="about-name">Raminder Jangao</h2>
    </section>
    
    <section class="about-content container">
      <div class="about-text">
        <p class="lead-link">
          <a
            href="https://employee-farm-management-3-3.vercel.app/"
            target="_blank"
            rel="noopener noreferrer"
            class="ice-link"
          >
            Employee Farm Management <i class="fas fa-external-link-alt" />
          </a>
        </p>
        
        <h2>💻 Programming Languages &amp; Frameworks</h2>
        <div class="tech-stack-list">
          <p class="tech-category">
            💻 Windows and MacOS 💻
          </p>
          <p class="tech-line">
            ✨ Docker, Kubernetes · ✨ Python (Flask, Django) Vue/React · ✨ PHP (Native, Laravel)
          </p>
          <p class="tech-category">
            💻 Windows and MacOS 💻
          </p>
          <p class="tech-line">
            ✨ Vue (Python, PHP Laravel / Node.js)
          </p>
          <p class="tech-category">
            💻 Windows and MacOS 💻
          </p>
          <p class="tech-line">
            ✨ Angular (Python / Node.js) · ✨ React Native &gt; Laravel / Node.js / Python · ✨ TypeScript, JavaScript · ✨ JavaFX GUI or Console
          </p>
          <p class="tech-category">
            💻 Windows and MacOS 💻
          </p>
          <p class="tech-line">
            ✨ React Native / Supabase / Next.js · ✨ C# Console or GUI
          </p>
          <p class="tech-category">
            💻 Windows and MacOS 💻
          </p>
          <p class="tech-line">
            ✨ Flutter &gt; Dart (Web App &amp; Mobile) · ✨ Firebase · ✨ MySQL · ✨ MongoDB · ✨ Phone Android APK app
          </p>
          <p class="tech-line">
            ✨ React Native Expo &gt; Mobile development · ✨ MySQL · ✨ MongoDB · ✨ SQLite · ✨ APK app
          </p>
          <p class="tech-line">
            ✨ Java, Kotlin, Swift &gt; Mobile development · ✨ Phone Android APK app · ✨ Firebase &gt; CloudFunctions &gt; React
          </p>
          <p class="tech-line">
            ✨ Ruby, Perl, Lua · ✨ Git-Commands · ✨ CSS Framework &gt; Bootstrap, Tailwind CSS, Bulma CSS · ✨ MySQL, MongoDB, SQLite
          </p>
          <p class="tech-line">
            Vanilla HTML &amp; CSS – No dependencies, just clean, fast, and responsive. 🎯
          </p>
        </div>
        
        <div class="commission-section">
          <h2>💻 Accepting Commission</h2>
          <p>From one-time builds to long-term capstone system — frontend, backend, database, APIs — unlimited refactoring until it's perfect.</p>
          <p><strong>📩 Drop your price or project idea!</strong></p>
          <p>📌 Full transparency, flexible deals.<br>📁 Proof of legitimacy.</p>
          
          <div class="commission-highlights">
            <div class="highlight-item">
              <i class="fas fa-rocket" />
              <span>Full transparency, flexible deals</span>
            </div>
            <div class="highlight-item">
              <i class="fas fa-code" />
              <span>One-time builds to long-term systems</span>
            </div>
            <div class="highlight-item">
              <i class="fas fa-mobile-alt" />
              <span>Vanilla HTML &amp; CSS – Clean, fast, responsive</span>
            </div>
            <div class="highlight-item">
              <i class="fas fa-certificate" />
              <span>Proof of legitimacy</span>
            </div>
          </div>
          
          <div class="contact-cta">
            <p>📩 Drop your price or project idea!</p>
            <div class="social-contact-links">
              <a
                href="https://www.facebook.com/jangao2000"
                target="_blank"
                rel="noopener noreferrer"
                class="contact-link facebook"
              >
                <i class="fab fa-facebook-f" />
                <span>Facebook</span>
              </a>
              <a
                href="https://www.facebook.com/asunezoe100"
                target="_blank"
                rel="noopener noreferrer"
                class="contact-link facebook"
              >
                <i class="fab fa-facebook-f" />
                <span>Facebook</span>
              </a>
              <a
                href="https://www.facebook.com/profile.php?id=61577387592988"
                target="_blank"
                rel="noopener noreferrer"
                class="contact-link facebook"
                title="Raminder Jangao (Facebook)"
              >
                <i class="fab fa-facebook-f" />
                <span>Raminder Jangao</span>
              </a>
              <a
                href="https://www.youtube.com/@FullstackDeveloper2000"
                target="_blank"
                rel="noopener noreferrer"
                class="contact-link youtube"
                title="YouTube"
              >
                <i class="fab fa-youtube" />
                <span>YouTube</span>
              </a>
              <a
                href="mailto:contact@example.com"
                class="contact-link email"
              >
                <i class="fas fa-envelope" />
                <span>Email</span>
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="projects-showcase container">
      <div class="projects-header">
        <h2>Project links</h2>
        <p>Live demos and portfolios — full transparency, proof of legitimacy.</p>
      </div>
      
      <div class="project-links-grid">
        <a
          v-for="link in projectLinks"
          :key="link.url"
          :href="link.url"
          target="_blank"
          rel="noopener noreferrer"
          class="project-link-item"
          :class="{ 'drive-link': link.isDrive }"
        >
          <i :class="link.isDrive ? 'fas fa-folder-open' : 'fas fa-external-link-alt'" />
          <span>{{ link.label }}</span>
        </a>
      </div>
    </section>
  </div>
</template>

<script lang="ts" setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';
import PageHeader from '@/components/PageHeader.vue';
import IceParticles from '@/components/IceParticles.vue';
import aboutImg4 from '@/assets/asset2/4.jpg';
import aboutImg5 from '@/assets/asset2/5.jpg';
import aboutImg6 from '@/assets/asset2/6.jpg';

const aboutSlides = [aboutImg4, aboutImg5, aboutImg6];
const aboutSlideIndex = ref(0);
const aboutSlideImage = computed(() => aboutSlides[aboutSlideIndex.value] ?? aboutSlides[0]);
let aboutSlideshowInterval: number | null = null;

const setAboutSlide = (index: number) => {
  aboutSlideIndex.value = index;
};

const startAboutSlideshow = () => {
  aboutSlideshowInterval = window.setInterval(() => {
    aboutSlideIndex.value = (aboutSlideIndex.value + 1) % aboutSlides.length;
  }, 3000);
};

onMounted(() => {
  startAboutSlideshow();
});

onUnmounted(() => {
  if (aboutSlideshowInterval) {
    window.clearInterval(aboutSlideshowInterval);
  }
});

const projectLinks = ref([
  { url: 'https://employee-farm-management-3-3.vercel.app/', label: 'Employee Farm Management', isDrive: false },
  { url: 'https://hospital-management-system-4-4.vercel.app/', label: 'Hospital Management System', isDrive: false },
  { url: 'https://bus-reservation-dusky.vercel.app/', label: 'Bus Reservation', isDrive: false },
  { url: 'https://facility-reservation-system-beta.vercel.app/client', label: 'Facility Reservation System', isDrive: false },
  { url: 'https://teeth-layout-system.vercel.app/', label: 'Teeth Layout System', isDrive: false },
  { url: 'https://parking-area-mapping.vercel.app/', label: 'Parking Area Mapping', isDrive: false },
  { url: 'https://lot-visualization-customize-abqw.vercel.app/', label: 'Lot Visualization', isDrive: false },
  { url: 'https://quiz-system-lovat.vercel.app/home', label: 'Quiz System', isDrive: false },
  { url: 'https://class-system-xi.vercel.app/', label: 'Class System', isDrive: false },
  { url: 'https://books-three-nu.vercel.app/', label: 'Books Three', isDrive: false },
  { url: 'https://voting-system123.vercel.app/home', label: 'Voting System', isDrive: false },
  { url: 'https://ai-charts-assistant.vercel.app/', label: 'AI Charts Assistant', isDrive: false },
  { url: 'https://portfolio123-pink.vercel.app/', label: 'Portfolio', isDrive: false },
  { url: 'https://system-ai-guide.vercel.app/home', label: 'System AI Guide', isDrive: false },
  { url: 'https://ai-system123.vercel.app/', label: 'AI System', isDrive: false },
  { url: 'https://labtestsystem.vercel.app/', label: 'Lab Test System', isDrive: false },
  { url: 'https://8-roles-base-system.vercel.app/', label: '8 Roles Base System', isDrive: false },
  { url: 'https://enter-the-blood-harvest.vercel.app/', label: 'Enter the Blood Harvest', isDrive: false },
  { url: 'https://cultural-map-journeyv1.vercel.app/', label: 'Cultural Map Journey', isDrive: false },
  { url: 'https://scaling23456.vercel.app/', label: 'Scaling', isDrive: false },
  { url: 'https://dev-ram-portfolio.vercel.app/', label: 'Dev-Ram Portfolio', isDrive: false },
  { url: 'https://raminder-services.vercel.app/about', label: 'Raminder Services', isDrive: false },
  { url: 'https://raminderjangao.vercel.app', label: 'Raminder Jangao', isDrive: false },
  { url: 'https://fire-incident-system-7gkj.vercel.app/', label: 'Fire Incident System', isDrive: false },
  { url: 'https://crimesystem123.vercel.app/', label: 'Crime System', isDrive: false },
  { url: 'https://tales-web-wpjg.vercel.app/', label: 'Tales Web', isDrive: false },
  { url: 'https://galaxy-nutrition-system.vercel.app/', label: 'Galaxy Nutrition System', isDrive: false },
  { url: 'https://vue-dev-ram.vercel.app/customer', label: 'Vue Dev-Ram Customer', isDrive: false },
  { url: 'https://react-house-weld.vercel.app/', label: 'React Three.js Night House', isDrive: false },
  { url: 'https://3-dasdasdasd.vercel.app/', label: 'Haunted Cemetery (Three.js)', isDrive: false },
  { url: 'https://3-d-simulation-iota.vercel.app/', label: 'Three.js Castle (3D Simulation)', isDrive: false },
  { url: 'https://drive.google.com/drive/folders/1yrZKgxOqadGXe-R_N3rnvlGPvXk3Djl_', label: 'Google Drive folder', isDrive: true }
]);

const getImageUrl = (name: string) => {
  return new URL(`../assets/images/${name}`, import.meta.url).href;
};

const _featuredProjects = ref([
  {
    id: 1,
    title: 'Project 1',
    description: 'Description for project 1',
    imageUrl: getImageUrl('4.jpg'),
    technologies: ['JavaScript', 'HTML', 'CSS']
  },
  {
    id: 2,
    title: 'Project 2',
    description: 'Description for project 2',
    imageUrl: getImageUrl('5.jpg'),
    technologies: ['Vue.js', 'TypeScript', 'SCSS']
  },
  {
    id: 3,
    title: 'Project 3',
    description: 'Description for project 3',
    imageUrl: getImageUrl('6.jpg'),
    technologies: ['React', 'Node.js', 'MongoDB']
  },
  {
    id: 10,
    title: '',
    description: '',
    imageUrl: getImageUrl('13.jpg'),
    technologies: []
  },
  {
    id: 11,
    title: '',
    description: '',
    imageUrl: getImageUrl('14.jpg'),
    technologies: []
  },
  {
    id: 12,
    title: '',
    description: '',
    imageUrl: getImageUrl('15.jpg'),
    technologies: []
  },
  {
    id: 13,
    title: '',
    description: '',
    imageUrl: getImageUrl('16.jpg'),
    technologies: []
  },
  {
    id: 14,
    title: '',
    description: '',
    imageUrl: getImageUrl('17.jpg'),
    technologies: []
  },
  {
    id: 15,
    title: '',
    description: '',
    imageUrl: getImageUrl('18.jpg'),
    technologies: []
  },
  {
    id: 16,
    title: '',
    description: '',
    imageUrl: getImageUrl('19.jpg'),
    technologies: []
  },
  {
    id: 17,
    title: '',
    description: '',
    imageUrl: getImageUrl('20.jpg'),
    technologies: []
  }
]);
</script>

<style lang="scss" scoped>
.about-page.ice-theme {
  position: relative;
  
  // Add a subtle blue tint to the page background
  &::before {
    content: '';
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: radial-gradient(circle at top right, rgba(59, 130, 246, 0.08), transparent 70%),
                radial-gradient(circle at bottom left, rgba(147, 197, 253, 0.08), transparent 70%);
    z-index: -2;
    pointer-events: none;
  }
}

.about-hero-slideshow {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 0 0 2rem;
  text-align: center;
  background-color: transparent !important;

  &::before {
    display: none;
  }

  .about-slideshow-wrap {
    position: relative;
    width: 680px;
    max-width: 100%;
    height: 440px;
    border-radius: 20px;
    overflow: hidden;

    .about-slideshow-photo {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center center;
      border-radius: 20px;
      border: 3px solid rgba(59, 130, 246, 0.4);
      box-shadow: var(--shadow-md), 0 0 24px rgba(59, 130, 246, 0.35);
    }

    .about-slideshow-glow {
      position: absolute;
      inset: 0;
      border-radius: 20px;
      background: radial-gradient(ellipse at center, rgba(59, 130, 246, 0.12) 0%, transparent 70%);
      pointer-events: none;
    }

    .about-slideshow-dots {
      position: absolute;
      bottom: 1rem;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      gap: 0.5rem;

      span {
        width: 10px;
        height: 10px;
        border-radius: 50%;
        background: rgba(255, 255, 255, 0.4);
        cursor: pointer;
        transition: background 0.2s;

        &.active {
          background: var(--color-ice-light);
          box-shadow: 0 0 8px rgba(59, 130, 246, 0.6);
        }

        &:hover {
          background: rgba(255, 255, 255, 0.7);
        }
      }
    }
  }
}

@media (max-width: 768px) {
  .about-hero-slideshow .about-slideshow-wrap {
    width: 540px;
    max-width: 100%;
    height: 360px;
  }
}

@media (max-width: 480px) {
  .about-hero-slideshow {
    padding: 0 0 1.5rem;

    .about-slideshow-wrap {
      width: min(100%, 400px);
      height: 280px;
    }
  }
}

.about-intro {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 0 0 2rem;
  text-align: center;
  background-color: transparent !important;
  
  &::before {
    display: none;
  }
  
  .about-photo-wrap {
    position: relative;
    width: 680px;
    max-width: 100%;
    height: 440px;
    margin-bottom: 1.25rem;
    border-radius: 20px;
    overflow: hidden;
    
    .about-photo {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center center;
      border-radius: 20px;
      border: 3px solid rgba(59, 130, 246, 0.4);
      box-shadow: var(--shadow-md), 0 0 24px rgba(59, 130, 246, 0.35);
    }
    
    .image-ice-glow {
      position: absolute;
      inset: 0;
      border-radius: 20px;
      background: radial-gradient(ellipse at center, rgba(59, 130, 246, 0.15) 0%, transparent 70%);
      pointer-events: none;
    }
  }
  
  .about-name {
    margin: 0;
    font-size: 1.75rem;
    color: var(--color-ice-light);
    font-family: var(--font-heading);
    
    &::after {
      display: none;
    }
  }
}

.about-content {
  display: flex;
  gap: 3rem;
  padding: 2rem 0 3rem;
  flex-wrap: wrap;
  background-color: transparent !important;
  
  &::before {
    display: none;
  }
  
  .about-text {
    flex: 1;
    min-width: 0;
    max-width: 100%;
    
    h2 {
      margin-top: 1.5rem;
      margin-bottom: 1rem;
      color: var(--color-ice-dark);
      
      &:first-child {
        margin-top: 0;
      }
      
      &::after {
        background: var(--gradient-ice);
        box-shadow: 0 0 10px var(--color-ice-glow);
      }
    }
    
    p {
      position: relative;
      z-index: 1;
      line-height: 1.7;
      margin-bottom: 1.5rem;
    }
    
    .ice-highlight {
      color: var(--color-ice-dark);
      font-weight: 600;
    }
    
    .lead-link {
      margin-bottom: 1.5rem;
      
      .ice-link {
        color: var(--color-ice);
        font-weight: 600;
        display: inline-flex;
        align-items: center;
        gap: 0.5rem;
        
        &:hover {
          color: var(--color-ice-light);
        }
        
        i {
          font-size: 0.85em;
        }
      }
    }
    
    .tech-stack-list {
      display: flex;
      flex-direction: column;
      gap: 0.35rem;
      margin-bottom: 1.5rem;
      font-size: 0.95rem;
      line-height: 1.6;
      word-wrap: break-word;
      overflow-wrap: break-word;
      
      .tech-category {
        color: var(--color-ice-light);
        font-weight: 600;
        font-size: 1rem;
        margin: 0.5rem 0 0.25rem;
        display: block;
        border-bottom: 1px solid rgba(59, 130, 246, 0.3);
        padding-bottom: 0.35rem;
        
        &:first-child {
          margin-top: 0;
        }
      }
      
      .tech-line {
        margin: 0;
        padding-left: 0.5rem;
        color: var(--color-text-light);
      }
      
      .tech-item {
        display: block;
        padding-left: 1.5rem;
        position: relative;
        color: var(--color-text-light);
        
        &:hover {
          color: white;
          transform: translateX(3px);
        }
      }
    }
    
    .commission-section {
      margin: 2rem 0;
      padding: 2rem;
      background: transparent;
      border-radius: var(--border-radius-lg);
      border: 1px solid rgba(16, 185, 129, 0.25);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      
      h2 {
        color: var(--color-primary-light);
        margin-top: 0;
        margin-bottom: 1rem;
      }
      
      p {
        margin-bottom: 1.5rem;
        color: var(--color-text-light);
      }
      
      .commission-highlights {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
        gap: 1rem;
        margin-bottom: 2rem;
        
        .highlight-item {
          display: flex;
          align-items: center;
          gap: 0.75rem;
          padding: 0.75rem;
          background: transparent;
          border-radius: var(--border-radius);
          border: 1px solid rgba(16, 185, 129, 0.15);
          transition: var(--transition);
          
          i {
            color: var(--color-primary-light);
            font-size: 1.2rem;
          }
          
          span {
            color: var(--color-text-light);
            font-size: 0.9rem;
          }
          
          &:hover {
            background: rgba(16, 185, 129, 0.06);
            border-color: rgba(16, 185, 129, 0.3);
            transform: translateY(-2px);
          }
        }
      }
      
      .contact-cta {
        text-align: center;
        
        p {
          font-size: 1.1rem;
          font-weight: 600;
          color: var(--color-primary-light);
          margin-bottom: 1.5rem;
        }
        
        .social-contact-links {
          display: flex;
          justify-content: center;
          gap: 1rem;
          flex-wrap: wrap;
          
          .contact-link {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            padding: 0.75rem 1.5rem;
            background: var(--gradient-emerald);
            color: white;
            text-decoration: none;
            border-radius: var(--border-radius);
            transition: var(--transition);
            font-weight: 500;
            
            &.facebook {
              background: linear-gradient(135deg, #1877f2, #42a5f5);
            }
            
            &.email {
              background: linear-gradient(135deg, #ea4335, #fbbc05);
            }
            
            &.youtube {
              background: linear-gradient(135deg, #ff0000, #cc0000);
            }
            
            i {
              font-size: 1.1rem;
            }
            
            &:hover {
              transform: translateY(-3px);
              box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
            }
          }
        }
      }
    }
  }
}

@keyframes float {
  0% {
    transform: translateY(0) scale(1);
  }
  100% {
    transform: translateY(-10px) scale(1.05);
  }
}

.projects-showcase {
  padding: 4rem 0;
  margin-top: 3rem;
  border-top: 1px solid rgba(59, 130, 246, 0.2);
  background-color: transparent !important;
  
  &::before {
    display: none;
  }
  
  .projects-header {
    text-align: center;
    margin-bottom: 3rem;
    
    h2 {
      color: var(--color-ice-dark);
      margin-bottom: 1rem;
      font-size: 2.5rem;
      
      &::after {
        content: '';
        display: block;
        width: 80px;
        height: 3px;
        background: var(--gradient-ice);
        margin: 1rem auto;
      }
    }
    
    p {
      max-width: 700px;
      margin: 0 auto;
      color: var(--color-text-light);
      font-size: 1.1rem;
    }
  }
  
  .project-category {
    margin-bottom: 4rem;
    
    &.threejs-section {
      background: transparent;
      padding: 3rem 2rem;
      border-radius: var(--border-radius-lg);
      border: 1px solid rgba(59, 130, 246, 0.3);
      box-shadow: none;
      
      .category-title {
        color: var(--color-ice);
      }
    }
    
    .category-title {
      font-size: 1.8rem;
      margin-bottom: 0.5rem;
      color: var(--color-primary-light);
      display: flex;
      align-items: center;
      
      i {
        margin-right: 0.75rem;
        font-size: 1.5rem;
      }
    }
    
    .category-description {
      margin-bottom: 2rem;
      color: var(--color-text-light);
      font-size: 1.1rem;
    }
  }
  
  .project-links-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 0.75rem;
  }
  
  .project-link-item {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.6rem 1rem;
    background: transparent;
    border: 1px solid rgba(59, 130, 246, 0.35);
    border-radius: var(--border-radius);
    color: var(--color-text-light);
    text-decoration: none;
    font-size: 0.9rem;
    transition: var(--transition);
    
    i {
      flex-shrink: 0;
      color: var(--color-ice);
      font-size: 0.85rem;
    }
    
    span {
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
    
    &:hover {
      background: rgba(59, 130, 246, 0.1);
      border-color: var(--color-ice);
      color: var(--color-ice-light);
    }
    
    &.drive-link {
      border-color: rgba(16, 185, 129, 0.4);
      
      i {
        color: var(--color-primary-light);
      }
      
      &:hover {
        background: rgba(16, 185, 129, 0.08);
        border-color: var(--color-primary);
      }
    }
  }
  
  .project-icon-card {
    background: transparent;
    border-radius: var(--border-radius);
    padding: 2rem 1.5rem;
    text-align: center;
    transition: all 0.4s ease;
    display: flex;
    flex-direction: column;
    align-items: center;
    box-shadow: none;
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
        background: rgba(59, 130, 246, 0.08);
      }
    }
    
    &::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 3px;
      background: var(--gradient-emerald);
      transform: scaleX(0);
      transform-origin: left;
      transition: transform 0.5s ease;
    }
    
    &:hover {
      transform: translateY(-8px);
      box-shadow: var(--shadow-lg), 0 10px 20px rgba(16, 185, 129, 0.2);
      
      &::before {
        transform: scaleX(1);
      }
      
      .project-icon {
        transform: scale(1.1);
        box-shadow: 0 0 25px var(--color-primary-glow);
        
        i {
          color: white;
        }
        
        &.threejs-icon {
          box-shadow: 0 0 25px var(--color-ice-glow);
        }
      }
    }
    
    &.threejs-card {
      background: transparent;
      border: 1px solid rgba(59, 130, 246, 0.35);
      
      &::before {
        background: var(--gradient-ice);
      }
      
      h4 {
        color: var(--color-ice-light);
      }
    }
    
    .project-icon {
      width: 70px;
      height: 70px;
      background: var(--gradient-emerald);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 1.5rem;
      transition: all 0.4s ease;
      box-shadow: 0 0 15px var(--color-primary-glow);
      position: relative;
      
      i {
        font-size: 1.75rem;
        color: rgba(255, 255, 255, 0.9);
        transition: all 0.3s ease;
      }
      
      &.threejs-icon {
        background: var(--gradient-ice);
        box-shadow: 0 0 15px var(--color-ice-glow);
        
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
    }
    
    h4 {
      font-size: 1.25rem;
      margin-bottom: 0.75rem;
      color: var(--color-primary-light);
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
      background: transparent;
      border: 1px solid rgba(51, 65, 85, 0.5);
      padding: 0.35rem 0.8rem;
      border-radius: 20px;
      display: inline-block;
    }
  }
}

@media (max-width: 992px) {
  .about-content {
    gap: 2rem;
    padding: 2.5rem 0;
    
    .about-text {
      flex: 1 1 100%;
    }
    
  }
  
  .projects-showcase {
    padding: 3.5rem 0;
    
    .projects-header h2 {
      font-size: 2.2rem;
    }
    
    .project-links-grid {
      grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    }
    
    .project-link-item span {
      white-space: normal;
    }
    
    .projects-gallery,
    .web-projects,
    .threejs-projects {
      grid-template-columns: repeat(2, 1fr);
      gap: 1.25rem;
    }
    
    .project-category.threejs-section {
      padding: 2.5rem 1.5rem;
    }
  }
  
  .project-icon-card {
    padding: 1.75rem 1.25rem;
    
    .project-icon {
      width: 65px;
      height: 65px;
      margin-bottom: 1.25rem;
      
      i {
        font-size: 1.6rem;
      }
    }
    
    h4 {
      font-size: 1.15rem;
    }
    
    p {
      font-size: 0.9rem;
    }
  }
}

@media (max-width: 768px) {
  .about-intro {
    padding: 0 0 1.5rem;
    .about-photo-wrap {
      width: 540px;
      max-width: 100%;
      height: 360px;
      margin-bottom: 1rem;
    }
    .about-name {
      font-size: 1.35rem;
    }
  }
  
  .about-content {
    flex-direction: column;
    padding: 2rem 0;
    gap: 1.5rem;
    
    .about-text {
      h2 {
        font-size: 1.75rem;
      }
      
      p {
        font-size: 0.95rem;
      }
      
      .tech-stack-list {
        font-size: 0.9rem;
        
        .tech-category {
          font-size: 1rem;
        }
        
        .tech-item {
          padding-left: 1rem;
        }
      }
      
      .commission-section {
        margin: 1.5rem 0;
        padding: 1.25rem;
        
        .commission-highlights {
          grid-template-columns: 1fr;
          gap: 0.75rem;
          
          .highlight-item {
            padding: 0.6rem;
            
            span {
              font-size: 0.85rem;
            }
          }
        }
        
        .contact-cta {
          .social-contact-links {
            gap: 0.75rem;
            
            .contact-link {
              padding: 0.6rem 1.25rem;
              font-size: 0.9rem;
              
              span {
                display: none;
              }
              
              i {
                font-size: 1.2rem;
              }
            }
          }
        }
      }
    }
  }
  
  .projects-showcase {
    padding: 2.5rem 0;
    margin-top: 2rem;
    
    .projects-header {
      margin-bottom: 2rem;
      
      h2 {
        font-size: 1.85rem;
      }
      
      p {
        font-size: 0.95rem;
        padding: 0 0.5rem;
      }
    }
    
    .project-links-grid {
      grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
      gap: 0.6rem;
    }
    
    .project-link-item {
      padding: 0.5rem 0.75rem;
      font-size: 0.85rem;
    }
    
    .project-category {
      margin-bottom: 2.5rem;
      
      .category-title {
        font-size: 1.4rem;
      }
      
      .category-description {
        font-size: 0.9rem;
      }
      
      &.threejs-section {
        padding: 2rem 1.25rem;
      }
    }
    
    .projects-gallery {
      grid-template-columns: repeat(2, 1fr);
      gap: 1rem;
    }
    
    .web-projects, .threejs-projects {
      grid-template-columns: repeat(2, 1fr);
    }
  }
  
  .project-icon-card {
    padding: 1.5rem 1rem;
    
    .project-icon {
      width: 60px;
      height: 60px;
      margin-bottom: 1rem;
      
      i {
        font-size: 1.5rem;
      }
    }
    
    h4 {
      font-size: 1rem;
      margin-bottom: 0.5rem;
    }
    
    p {
      font-size: 0.85rem;
      margin-bottom: 0.75rem;
    }
    
    .project-type {
      font-size: 0.75rem;
      padding: 0.25rem 0.6rem;
    }
    
    &:active {
      transform: scale(0.98);
      background-color: transparent;
    }
  }
}

@media (max-width: 480px) {
  .about-page.ice-theme .container {
    padding-left: 0.75rem;
    padding-right: 0.75rem;
  }
  
  .about-intro {
    padding: 0 0 1.25rem;
    .about-photo-wrap {
      width: min(100%, 400px);
      height: 280px;
      margin-bottom: 0.75rem;
    }
    .about-name {
      font-size: 1.2rem;
    }
  }
  
  .about-content {
    padding: 1.5rem 0;
    gap: 1.25rem;
    
    .about-text {
      h2 {
        font-size: 1.5rem;
      }
      
      p {
        font-size: 0.9rem;
      }
      
      .tech-stack-list {
        font-size: 0.85rem;
        
        .tech-category {
          font-size: 0.95rem;
        }
        
        .tech-item {
          padding-left: 0.75rem;
        }
      }
      
      .commission-section {
        margin: 1rem 0;
        padding: 1rem;
        
        h2 {
          font-size: 1.2rem;
        }
        
        p {
          font-size: 0.9rem;
        }
        
        .commission-highlights {
          gap: 0.5rem;
          
          .highlight-item {
            flex-direction: column;
            text-align: center;
            gap: 0.5rem;
            padding: 0.75rem 0.5rem;
            
            i {
              font-size: 1.5rem;
            }
            
            span {
              font-size: 0.8rem;
              line-height: 1.3;
            }
          }
        }
        
        .contact-cta {
          p {
            font-size: 0.95rem;
          }
          
          .social-contact-links {
            justify-content: center;
            gap: 0.5rem;
            
            .contact-link {
              padding: 0.5rem;
              border-radius: 8px;
              min-width: 44px;
              min-height: 44px;
              justify-content: center;
              align-items: center;
              
              span {
                display: none;
              }
              
              i {
                font-size: 1.3rem;
              }
            }
          }
        }
      }
    }
  }
  
  .projects-showcase {
    padding: 1.5rem 0;
    margin-top: 1.5rem;
    
    .projects-header {
      margin-bottom: 1.25rem;
      
      h2 {
        font-size: 1.4rem;
      }
      
      p {
        font-size: 0.85rem;
        padding: 0 0.25rem;
      }
    }
    
    .project-links-grid {
      grid-template-columns: 1fr;
      gap: 0.5rem;
    }
    
    .project-link-item {
      padding: 0.6rem 0.75rem;
      font-size: 0.85rem;
      
      span {
        white-space: normal;
        line-height: 1.3;
      }
    }
    
    .project-category {
      margin-bottom: 2rem;
      
      &.threejs-section {
        padding: 1.25rem 1rem;
      }
      
      .category-title {
        font-size: 1.2rem;
        flex-wrap: wrap;
        
        i {
          margin-right: 0.5rem;
          font-size: 1.2rem;
        }
      }
      
      .category-description {
        font-size: 0.85rem;
      }
    }
    
    .projects-gallery,
    .web-projects,
    .threejs-projects {
      grid-template-columns: 1fr;
      gap: 1rem;
    }
  }
  
  .project-icon-card {
    max-width: 100%;
    padding: 1.5rem 1rem;
    
    .project-icon {
      width: 60px;
      height: 60px;
      margin-bottom: 1rem;
      
      i {
        font-size: 1.5rem;
      }
    }
    
    h4 {
      font-size: 1.05rem;
      margin-bottom: 0.5rem;
    }
    
    p {
      font-size: 0.85rem;
      margin-bottom: 0.75rem;
      line-height: 1.4;
    }
    
    .project-type {
      font-size: 0.75rem;
      padding: 0.2rem 0.5rem;
    }
    
    &:active {
      transform: scale(0.98);
    }
  }
}
</style>
