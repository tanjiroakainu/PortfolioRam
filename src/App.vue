<template>
  <div class="app-container">
    <!-- Blood Matrix Loader -->
    <BloodMatrixLoader
      v-if="isLoading"
      @complete="isLoading = false"
    />
    
    <!-- Main App Content -->
    <template v-if="!isLoading">
      <MatrixRain />
      <MagicCursor />
      <NavBar />
      <main>
        <router-view v-slot="{ Component }">
          <transition
            name="fade"
            mode="out-in"
          >
            <component :is="Component" />
          </transition>
        </router-view>
      </main>
      <Footer />
    </template>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue';
import NavBar from '@/components/NavBar.vue';
import Footer from '@/components/Footer.vue';
import MatrixRain from '@/components/MatrixRain.vue';
import MagicCursor from '@/components/MagicCursor.vue';
import BloodMatrixLoader from '@/components/BloodMatrixLoader.vue';

const isLoading = ref(true);
</script>

<style lang="scss">
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

.app-container {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  position: relative; // Ensure proper positioning context
  
  main {
    flex: 1;
  }
}
</style>
