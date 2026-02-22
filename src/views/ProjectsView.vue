<template>
  <div class="projects-page">
    <PageHeader 
      title="My Projects" 
      subtitle="A showcase of my technical skills and creative solutions"
    />
    
    <!-- Photos 7–9 from asset2 -->
    <section class="projects-hero-slideshow container">
      <div class="projects-slideshow-wrap">
        <img
          :key="projectSlideIndex"
          :src="projectSlideImage"
          alt="Raminder Jangao – Portfolio"
          class="projects-slideshow-photo"
        >
        <div class="projects-slideshow-glow" />
        <div class="projects-slideshow-dots">
          <span
            v-for="(_, idx) in projectSlides"
            :key="idx"
            :class="{ active: projectSlideIndex === idx }"
            :aria-label="`Photo ${idx + 1} of 3`"
            @click="setProjectSlide(idx)"
          />
        </div>
      </div>
    </section>
    
    <section class="projects-showcase-hero container">
      <h2 class="showcase-title">Projects Showcase</h2>
      <div class="showcase-photo-wrap">
        <img
          :src="showcaseImage"
          alt="Projects showcase - Raminder Jangao"
          class="showcase-photo"
        >
        <div class="showcase-glow" />
      </div>
    </section>
    
    <div class="container">
      <div class="filters">
        <button 
          v-for="filter in filters" 
          :key="filter"
          :class="{ active: activeFilter === filter }"
          class="filter-btn"
          @click="activeFilter = filter"
        >
          {{ filter }}
        </button>
      </div>
      
      <div class="projects-grid">
        <ProjectCard 
          v-for="project in filteredProjects" 
          :key="project.id" 
          :project="project" 
        />
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';
import PageHeader from '@/components/PageHeader.vue';
import ProjectCard from '@/components/ProjectCard.vue';
import type { Project } from '@/types';
import showcaseImage from '@/assets/images/raminder-about.png';
import projectImg7 from '@/assets/asset2/7.jpg';
import projectImg8 from '@/assets/asset2/8.jpg';
import projectImg9 from '@/assets/asset2/9.jpg';

const projectSlides = [projectImg7, projectImg8, projectImg9];
const projectSlideIndex = ref(0);
const projectSlideImage = computed(() => projectSlides[projectSlideIndex.value] ?? projectSlides[0]);
let projectSlideshowInterval: number | null = null;

const setProjectSlide = (index: number) => {
  projectSlideIndex.value = index;
};

const startProjectSlideshow = () => {
  projectSlideshowInterval = window.setInterval(() => {
    projectSlideIndex.value = (projectSlideIndex.value + 1) % projectSlides.length;
  }, 3000);
};

onMounted(() => {
  startProjectSlideshow();
});

onUnmounted(() => {
  if (projectSlideshowInterval) {
    window.clearInterval(projectSlideshowInterval);
  }
});

const filters = ['All', 'Web Apps', 'Mobile', 'Enterprise', 'DevOps'];
const activeFilter = ref('All');

const projects = ref<Project[]>([
  { id: 1, title: '', description: '', image: '4.jpg', technologies: [], category: 'Web Apps', demoUrl: 'https://facility-reservation-system-beta.vercel.app/client', repoUrl: '#' },
  { id: 2, title: '', description: '', image: '5.jpg', technologies: [], category: 'Web Apps', demoUrl: 'https://teeth-layout-system.vercel.app/', repoUrl: '#' },
  { id: 3, title: '', description: '', image: '6.jpg', technologies: [], category: 'Web Apps', demoUrl: 'https://parking-area-mapping.vercel.app/', repoUrl: '#' },
  { id: 4, title: '', description: '', image: '7.jpg', technologies: [], category: 'Web Apps', demoUrl: 'https://lot-visualization-customize-abqw.vercel.app/', repoUrl: '#' },
  { id: 5, title: '', description: '', image: '8.jpg', technologies: [], category: 'Web Apps', demoUrl: 'https://quiz-system-lovat.vercel.app/home', repoUrl: '#' },
  { id: 6, title: '', description: '', image: '9.jpg', technologies: [], category: 'Web Apps', demoUrl: 'https://class-system-xi.vercel.app/', repoUrl: '#' },
  { id: 7, title: '', description: '', image: '10.jpg', technologies: [], category: 'Web Apps', demoUrl: 'https://books-three-nu.vercel.app/', repoUrl: '#' },
  { id: 8, title: '', description: '', image: '11.jpg', technologies: [], category: 'Web Apps', demoUrl: 'https://voting-system123.vercel.app/home', repoUrl: '#' },
  { id: 9, title: '', description: '', image: '12.jpg', technologies: [], category: 'Web Apps', demoUrl: 'https://ai-charts-assistant.vercel.app/', repoUrl: '#' },
  { id: 10, title: '', description: '', image: '13.jpg', technologies: [], category: 'Web Apps', demoUrl: 'https://portfolio123-pink.vercel.app/', repoUrl: '#' },
  { id: 11, title: '', description: '', image: '14.jpg', technologies: [], category: 'Web Apps', demoUrl: 'https://system-ai-guide.vercel.app/home', repoUrl: '#' },
  { id: 12, title: '', description: '', image: '15.jpg', technologies: [], category: 'Web Apps', demoUrl: 'https://ai-system123.vercel.app/', repoUrl: '#' },
  { id: 13, title: '', description: '', image: '16.jpg', technologies: [], category: 'Enterprise', demoUrl: 'https://labtestsystem.vercel.app/', repoUrl: '#' },
  { id: 14, title: '', description: '', image: '17.jpg', technologies: [], category: 'Enterprise', demoUrl: 'https://8-roles-base-system.vercel.app/', repoUrl: '#' },
  { id: 15, title: '', description: '', image: '18.jpg', technologies: [], category: 'Web Apps', demoUrl: 'https://enter-the-blood-harvest.vercel.app/', repoUrl: '#' },
  { id: 16, title: '', description: '', image: '19.jpg', technologies: [], category: 'Web Apps', demoUrl: 'https://cultural-map-journeyv1.vercel.app/', repoUrl: '#' },
  { id: 17, title: '', description: '', image: '20.jpg', technologies: [], category: 'Web Apps', demoUrl: 'https://scaling23456.vercel.app/', repoUrl: '#' },
  { id: 21, title: '', description: '', image: '4.jpg', technologies: [], category: 'Enterprise', demoUrl: 'https://fire-incident-system-7gkj.vercel.app/', repoUrl: '#' },
  { id: 22, title: '', description: '', image: '5.jpg', technologies: [], category: 'Enterprise', demoUrl: 'https://crimesystem123.vercel.app/', repoUrl: '#' },
  { id: 23, title: '', description: '', image: '6.jpg', technologies: [], category: 'Web Apps', demoUrl: 'https://tales-web-wpjg.vercel.app/', repoUrl: '#' },
  { id: 24, title: '', description: '', image: '7.jpg', technologies: [], category: 'Enterprise', demoUrl: 'https://galaxy-nutrition-system.vercel.app/', repoUrl: '#' },
  { id: 25, title: '', description: '', image: '8.jpg', technologies: [], category: 'Web Apps', demoUrl: 'https://vue-dev-ram.vercel.app/customer', repoUrl: '#' }
]);

const filteredProjects = computed(() => {
  if (activeFilter.value === 'All') {
    return projects.value;
  }
  return projects.value.filter(project => project.category === activeFilter.value);
});
</script>

<style lang="scss" scoped>
.projects-hero-slideshow {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 0 0 2rem;
  text-align: center;
  background-color: transparent !important;

  &::before {
    display: none;
  }

  .projects-slideshow-wrap {
    position: relative;
    width: 680px;
    max-width: 100%;
    height: 440px;
    border-radius: 20px;
    overflow: hidden;

    .projects-slideshow-photo {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center center;
      border-radius: 20px;
      border: 3px solid rgba(59, 130, 246, 0.4);
      box-shadow: var(--shadow-md), 0 0 24px rgba(59, 130, 246, 0.35);
    }

    .projects-slideshow-glow {
      position: absolute;
      inset: 0;
      border-radius: 20px;
      background: radial-gradient(ellipse at center, rgba(59, 130, 246, 0.12) 0%, transparent 70%);
      pointer-events: none;
    }

    .projects-slideshow-dots {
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
  .projects-hero-slideshow .projects-slideshow-wrap {
    width: 540px;
    max-width: 100%;
    height: 360px;
  }
}

@media (max-width: 480px) {
  .projects-hero-slideshow {
    padding: 0 0 1.5rem;

    .projects-slideshow-wrap {
      width: min(100%, 400px);
      height: 280px;
    }
  }
}

.projects-showcase-hero {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 0 0 3rem;
  text-align: center;
  background-color: transparent !important;

  &::before {
    display: none;
  }

  .showcase-title {
    margin: 0 0 1.5rem;
    font-size: 1.75rem;
    color: var(--color-ice-light);
    font-family: var(--font-heading);

    &::after {
      display: none;
    }
  }

  .showcase-photo-wrap {
    position: relative;
    width: 680px;
    max-width: 100%;
    height: 440px;
    border-radius: 20px;
    overflow: hidden;

    .showcase-photo {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center center;
      border-radius: 20px;
      border: 3px solid rgba(59, 130, 246, 0.4);
      box-shadow: var(--shadow-md), 0 0 24px rgba(59, 130, 246, 0.35);
    }

    .showcase-glow {
      position: absolute;
      inset: 0;
      border-radius: 20px;
      background: radial-gradient(ellipse at center, rgba(59, 130, 246, 0.12) 0%, transparent 70%);
      pointer-events: none;
    }
  }
}

@media (max-width: 768px) {
  .projects-showcase-hero {
    padding: 0 0 2rem;

    .showcase-title {
      font-size: 1.5rem;
      margin-bottom: 1.25rem;
    }

    .showcase-photo-wrap {
      width: 540px;
      max-width: 100%;
      height: 360px;
    }
  }
}

@media (max-width: 480px) {
  .projects-showcase-hero {
    padding: 0 0 1.5rem;

    .showcase-title {
      font-size: 1.35rem;
    }

    .showcase-photo-wrap {
      width: min(100%, 400px);
      height: 280px;
    }
  }
}
</style>
