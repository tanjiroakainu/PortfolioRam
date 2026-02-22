<template>
  <header class="page-header">
    <div class="container">
      <h1 class="page-title">
        {{ title }}
      </h1>
      <p
        v-if="subtitle"
        class="page-subtitle"
      >
        {{ subtitle }}
      </p>
    </div>
  </header>
</template>

<script lang="ts" setup>
defineProps<{
  title: string;
  subtitle?: string;
}>();
</script>

<style lang="scss" scoped>
.page-header {
  background-color: transparent;
  padding: 6rem 0 3rem;
  text-align: center;
  margin-bottom: 3rem;
  
  .page-title {
    margin-bottom: 0.5rem;
  }
  
  .page-subtitle {
    font-size: 1.25rem;
    max-width: 700px;
    margin-left: auto;
    margin-right: auto;
    color: var(--color-text-light);
    padding: 0 1rem;
  }
}

@media (max-width: 768px) {
  .page-header {
    padding: 4rem 0 2rem;
    margin-bottom: 2rem;
    
    .page-title {
      font-size: 2rem;
    }
    
    .page-subtitle {
      font-size: 1.1rem;
      max-width: 95%;
    }
  }
}

@media (max-width: 480px) {
  .page-header {
    padding: 3rem 0 1.5rem;
    margin-bottom: 1.5rem;
    
    .page-title {
      font-size: 1.75rem;
      line-height: 1.2;
    }
    
    .page-subtitle {
      font-size: 1rem;
      padding: 0 0.5rem;
    }
  }
}
</style>
