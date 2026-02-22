<template>
  <div class="not-found">
    <div class="container">
      <div class="not-found-content">
        <h1>404</h1>
        <h2>Page Not Found</h2>
        <p>The page you are looking for doesn't exist or has been moved.</p>
        <router-link
          to="/"
          class="btn primary"
        >
          Go Home
        </router-link>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
// No script needed for this component
</script>

<style lang="scss" scoped>
.not-found {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 80vh;
  text-align: center;
  
  .not-found-content {
    h1 {
      font-size: 6rem;
      color: var(--color-primary);
      margin-bottom: 0.5rem;
    }
    
    h2 {
      font-size: 2rem;
      margin-bottom: 1rem;
    }
    
    p {
      margin-bottom: 2rem;
      max-width: 500px;
      margin-left: auto;
      margin-right: auto;
    }
  }
}
</style>
