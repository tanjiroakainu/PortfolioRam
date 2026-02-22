<template>
  <div class="project-card">
    <div class="project-image">
      <img
        :src="getImageUrl()"
        alt="Project"
      >
      <div class="project-overlay">
        <div class="project-actions">
          <a 
            v-if="project.demoUrl && project.demoUrl !== '#'" 
            :href="project.demoUrl" 
            target="_blank" 
            rel="noopener noreferrer"
            class="action-btn demo-btn"
          >
            <i class="fas fa-external-link-alt" />
            Live Demo
          </a>
          <a 
            v-if="project.repoUrl && project.repoUrl !== '#'" 
            :href="project.repoUrl" 
            target="_blank" 
            rel="noopener noreferrer"
            class="action-btn repo-btn"
          >
            <i class="fab fa-github" />
            Source Code
          </a>
        </div>
      </div>
    </div>
    
    <div class="project-info">
      <div class="project-footer">
        <span class="project-category">{{ project.category }}</span>
        <div class="project-links">
          <a 
            v-if="project.demoUrl && project.demoUrl !== '#'" 
            :href="project.demoUrl" 
            target="_blank" 
            rel="noopener noreferrer"
            class="project-link"
            title="View Live Demo"
          >
            <i class="fas fa-external-link-alt" />
          </a>
          <a 
            v-if="project.repoUrl && project.repoUrl !== '#'" 
            :href="project.repoUrl" 
            target="_blank" 
            rel="noopener noreferrer"
            class="project-link"
            title="View Source Code"
          >
            <i class="fab fa-github" />
          </a>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import type { Project } from '@/types';

const props = defineProps<{
  project: Project
}>();

const getImageUrl = (): string => {
  try {
    return new URL(`../assets/images/${props.project.image}`, import.meta.url).href;
  } catch {
    return 'data:image/svg+xml,' + encodeURIComponent('<svg xmlns="http://www.w3.org/2000/svg" width="400" height="300" viewBox="0 0 400 300"><rect fill="%231a1a2e" width="400" height="300"/><text x="50%" y="50%" dominant-baseline="middle" text-anchor="middle" fill="%23666" font-family="sans-serif" font-size="14">No image</text></svg>');
  }
};
</script>

<style lang="scss" scoped>
// Styles will be in main.scss
</style>
