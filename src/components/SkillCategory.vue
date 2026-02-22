<template>
  <div class="skill-category">
    <h3 class="category-title">
      {{ title }}
    </h3>
    <div class="skills">
      <div
        v-for="skill in skills"
        :key="skill.name"
        class="skill"
      >
        <div class="skill-info">
          <span class="skill-name">{{ skill.name }}</span>
          <!-- Removed the percentage display -->
        </div>
        <div class="skill-bar">
          <div
            class="skill-progress"
            :style="{ width: `${skill.level}%` }"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import type { Skill } from '@/types';

defineProps<{
  title: string;
  skills: Skill[];
}>();
</script>

<style lang="scss" scoped>
.skill-category {
  background-color: var(--color-background);
  border-radius: var(--border-radius);
  padding: 1.5rem;
  box-shadow: var(--shadow-md);
  margin-bottom: 2rem;
  
  .category-title {
    margin-bottom: 1.5rem;
    padding-bottom: 0.5rem;
    border-bottom: 1px solid var(--color-border);
  }
  
  .skill {
    margin-bottom: 1.25rem;
    
    &:last-child {
      margin-bottom: 0;
    }
    
    .skill-info {
      display: flex;
      justify-content: space-between;
      margin-bottom: 0.5rem;
      
      .skill-name {
        font-weight: 500;
      }
      
      .skill-level {
        color: var(--color-text-light);
      }
    }
    
    .skill-bar {
      height: 8px;
      background-color: var(--color-background-alt);
      border-radius: 4px;
      overflow: hidden;
      
      .skill-progress {
        height: 100%;
        background-color: var(--color-primary);
        border-radius: 4px;
      }
    }
  }
}
</style>
