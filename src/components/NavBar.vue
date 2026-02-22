<template>
  <header
    class="navbar"
    :class="{ 'scrolled': hasScrolled }"
  >
    <div class="navbar-bg-elements">
      <div class="nav-glow left" />
      <div class="nav-glow right" />
      <div class="nav-circuit-lines" />
    </div>
    
    <div class="container">
      <router-link
        to="/"
        class="logo"
      >
        <div class="logo-container">
          <span class="logo-text">RJ</span>
          <div class="logo-glow" />
        </div>
        <div class="logo-details">
          <span class="logo-subtitle">System Developer</span>
          <span class="logo-tagline">Building Digital Realms</span>
        </div>
      </router-link>
      
      <button
        type="button"
        class="nav-toggle"
        :class="{ 'active': isMenuOpen }"
        :aria-expanded="isMenuOpen"
        aria-label="Toggle menu: Home, About, Projects"
        @click="isMenuOpen = !isMenuOpen"
      >
        <span />
        <span />
        <span />
      </button>
      
      <nav
        class="nav-links"
        :class="{ 'open': isMenuOpen }"
      >
        <!-- Desktop Menu Items -->
        <div
          v-for="link in desktopNavLinks"
          :key="link.path"
          class="nav-item desktop-only"
        >
          <router-link 
            :to="link.path"
            class="nav-link"
            @click="isMenuOpen = false"
          >
            <span class="nav-text">{{ link.name }}</span>
            <span class="nav-dot" />
          </router-link>
        </div>

        <!-- Mobile Menu Items - Only contains the dropdown with Home, About, Projects -->
        <div class="nav-item mobile-only">
          <div class="nav-dropdown">
            <div 
              class="nav-link dropdown-toggle" 
              :class="{ 'active': isMobileDropdownOpen }"
              @click="toggleMobileDropdown"
            >
              <span class="nav-text">Menu</span>
              <i
                class="fas fa-chevron-down dropdown-icon"
                :class="{ 'open': isMobileDropdownOpen }"
              />
            </div>
            <div
              class="dropdown-menu"
              :class="{ 'open': isMobileDropdownOpen }"
            >
              <router-link 
                v-for="item in mobileDropdownItems" 
                :key="item.path" 
                :to="item.path"
                class="dropdown-item"
                @click="isMenuOpen = false; isMobileDropdownOpen = false"
              >
                {{ item.name }}
              </router-link>
            </div>
          </div>
        </div>
      </nav>
    </div>
  </header>
</template>

<script lang="ts" setup>
import { ref, onMounted, onUnmounted, computed } from 'vue';

// All navigation links
const allNavLinks = [
  { name: 'Home', path: '/' },
  { name: 'About', path: '/about' },
  { name: 'Projects', path: '/projects' }
];

// Computed properties to filter links for desktop and mobile
const desktopNavLinks = computed(() => {
  return allNavLinks;
});

const _mobileOnlyLinks = computed(() => {
  // For mobile main menu, we'll return an empty array as we're using dropdown only
  return [];
});

// Mobile dropdown items - Home, About, Projects
const mobileDropdownItems = [
  { name: 'Home', path: '/' },
  { name: 'About', path: '/about' },
  { name: 'Projects', path: '/projects' }
];

const isMenuOpen = ref(false);
const hasScrolled = ref(false);
const isMobileDropdownOpen = ref(false);

const toggleMobileDropdown = () => {
  isMobileDropdownOpen.value = !isMobileDropdownOpen.value;
};

const handleScroll = () => {
  hasScrolled.value = window.scrollY > 50;
};

onMounted(() => {
  window.addEventListener('scroll', handleScroll);
  
  // Close dropdown when clicking outside (target may be text node → use Element)
  const handleClickOutside = (event: MouseEvent) => {
    const node = event.target as Node | null;
    const target = node instanceof Element ? node : node?.parentElement ?? null;
    if (!target) return;
    if (!target.closest('.nav-dropdown') && isMobileDropdownOpen.value) {
      isMobileDropdownOpen.value = false;
    }
  };
  
  window.addEventListener('click', handleClickOutside);
  
  return () => {
    window.removeEventListener('click', handleClickOutside);
  };
});

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll);
});
</script>

<style lang="scss" scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
  padding: 1.25rem 0;
  transition: all 0.5s cubic-bezier(0.16, 1, 0.3, 1);
  overflow: hidden;
  background: transparent;
  
  .navbar-bg-elements {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: -1;
    
    .nav-glow {
      position: absolute;
      width: 40%;
      height: 100%;
      border-radius: 100%;
      filter: blur(70px);
      opacity: 0.1;
      
      &.left {
        top: -50%;
        left: -20%;
        background: var(--color-primary);
        animation: pulse-slow 8s infinite alternate;
      }
      
      &.right {
        top: -50%;
        right: -20%;
        background: var(--color-ice);
        animation: pulse-slow 8s infinite alternate-reverse;
      }
    }
    
    .nav-circuit-lines {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 1px;
      background-image: 
        linear-gradient(90deg, 
          transparent 0%, 
          transparent 5%, 
          var(--color-primary-dark) 5%, 
          var(--color-primary-dark) 10%,
          transparent 10%,
          transparent 15%,
          var(--color-ice-dark) 15%,
          var(--color-ice-dark) 20%,
          transparent 20%,
          transparent 100%
        );
      background-size: 100% 1px;
      opacity: 0.3;
    }
  }
  
  &.scrolled {
    background: rgba(15, 23, 42, 0.4);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    box-shadow: 0 4px 30px rgba(0, 0, 0, 0.1);
    padding: 0.8rem 0;
    
    .logo-text {
      font-size: 1.75rem;
    }
    
    .nav-circuit-lines {
      opacity: 0.5;
    }
  }
  
  .container {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  position: relative;
  padding: 0.5rem 0;
  
  &::after {
    display: none;
  }
  
  .logo-container {
    position: relative;
    
    .logo-text {
      font-family: var(--font-heading);
      font-weight: 700;
      font-size: 2.25rem;
      background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-ice) 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      text-fill-color: transparent;
      letter-spacing: 1px;
      line-height: 1;
      position: relative;
      z-index: 2;
      transition: all 0.5s cubic-bezier(0.16, 1, 0.3, 1);
    }
    
    .logo-glow {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      width: 40px;
      height: 40px;
      background: radial-gradient(circle, 
        rgba(16, 185, 129, 0.3) 0%, 
        rgba(59, 130, 246, 0.2) 60%, 
        transparent 80%
      );
      border-radius: 50%;
      filter: blur(10px);
      z-index: 1;
      animation: pulse-glow 4s infinite alternate;
    }
  }
  
  .logo-details {
    display: flex;
    flex-direction: column;
    
    .logo-subtitle {
      font-size: 0.85rem;
      font-weight: 600;
      color: var(--color-primary-light);
      margin-bottom: 0.15rem;
      letter-spacing: 0.5px;
    }
    
    .logo-tagline {
      font-size: 0.7rem;
      color: var(--color-ice-light);
      letter-spacing: 0.5px;
      opacity: 1;
      font-weight: 500;
      text-shadow: 0 0 5px rgba(59, 130, 246, 0.5);
    }
  }
  
  &:hover {
    .logo-glow {
      filter: blur(15px);
      animation: pulse-glow 2s infinite alternate;
    }
  }
}

.nav-links {
  display: flex;
  gap: 2.5rem;
  align-items: center;
  
  .nav-link {
    position: relative;
    color: var(--color-text-light);
    font-weight: 500;
    padding: 0.75rem 0;
    transition: all 0.3s ease;
    display: flex;
    flex-direction: column;
    align-items: center;
    
    .nav-text {
      position: relative;
      z-index: 2;
      transition: all 0.3s ease;
    }
    
    .nav-dot {
      position: absolute;
      bottom: 0;
      width: 5px;
      height: 5px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-ice) 100%);
      opacity: 0;
      transform: translateY(10px);
      transition: all 0.3s ease;
    }
    
    &::after {
      display: none;
    }
    
    &.router-link-active {
      color: #ffffff;
      
      .nav-dot {
        opacity: 1;
        transform: translateY(0);
      }
    }
    
    &:hover {
      color: #ffffff;
      transform: translateY(-2px);
      
      .nav-dot {
        opacity: 0.7;
        transform: translateY(0);
        box-shadow: 0 0 10px var(--color-primary-glow);
      }
    }
  }
  
  .dropdown {
    position: relative;
    width: 100%;
    
    .dropdown-toggle {
      display: flex;
      justify-content: space-between;
      align-items: center;
      width: 100%;
      padding: 0.75rem 0;
      color: var(--color-text-light);
      font-weight: 500;
      cursor: pointer;
      transition: all 0.3s ease;
      
      .nav-dot {
        position: relative;
        z-index: 2;
        transition: all 0.3s ease;
      }
    }
    
    .dropdown-menu {
      position: absolute;
      top: 100%;
      left: 0;
      width: 100%;
      background: rgba(15, 23, 42, 0.95);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      box-shadow: 0 4px 30px rgba(0, 0, 0, 0.1);
      border-radius: 0.5rem;
      overflow: hidden;
      z-index: 1000;
      
      .dropdown-item {
        display: block;
        width: 100%;
        padding: 0.75rem 1rem;
        color: var(--color-text-light);
        font-weight: 500;
        text-align: left;
        transition: all 0.3s ease;
        
        &:hover {
          background: rgba(255, 255, 255, 0.1);
        }
      }
    }
  }
}

.nav-item {
  position: relative;
}

.nav-dropdown {
  position: relative;
  
  .dropdown-toggle {
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 0.5rem;
    
    .dropdown-icon {
      font-size: 0.7rem;
      transition: transform 0.3s ease;
      
      &.open {
        transform: rotate(180deg);
      }
    }
    
    &.active {
      color: #ffffff;
      
      .nav-dot {
        opacity: 1;
        transform: translateY(0);
      }
    }
  }
  
  .dropdown-menu {
    position: absolute;
    top: 100%;
    left: 50%;
    transform: translateX(-50%) translateY(10px);
    min-width: 180px;
    background: rgba(15, 23, 42, 0.95);
    backdrop-filter: blur(10px);
    border-radius: var(--border-radius);
    padding: 0.5rem 0;
    opacity: 0;
    visibility: hidden;
    transition: all 0.3s ease;
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
    z-index: 100;
    border: 1px solid rgba(59, 130, 246, 0.2);
    
    &.open {
      opacity: 1;
      visibility: visible;
      transform: translateX(-50%) translateY(0);
    }
    
    .dropdown-item {
      display: block;
      padding: 0.75rem 1.25rem;
      color: var(--color-text-light);
      transition: all 0.2s ease;
      text-align: center;
      
      &:hover {
        background: rgba(59, 130, 246, 0.1);
        color: var(--color-ice-light);
        transform: translateX(5px);
      }
      
      &::after {
        display: none;
      }
    }
  }
}

.nav-toggle {
  display: none;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 6px;
  cursor: pointer;
  width: 30px;
  height: 22px;
  min-width: 44px;
  min-height: 44px;
  margin: -11px -7px;
  padding: 11px 7px;
  position: relative;
  z-index: 1001;
  flex-shrink: 0;
  -webkit-tap-highlight-color: transparent;
  border: none;
  margin: 0;
  background: transparent;
  color: inherit;
  
  span {
    display: block;
    width: 100%;
    height: 2px;
    background: linear-gradient(to right, var(--color-primary) 0%, var(--color-ice) 100%);
    border-radius: 4px;
    transition: all 0.3s cubic-bezier(0.68, -0.6, 0.32, 1.6);
    
    &:nth-child(1) {
      width: 50%;
      align-self: flex-end;
    }
    
    &:nth-child(3) {
      width: 75%;
    }
  }
  
  &.active {
    span {
      &:nth-child(1) {
        transform: rotate(45deg) translate(5px, 5px);
        width: 100%;
      }
      
      &:nth-child(2) {
        opacity: 0;
        transform: translateX(20px);
      }
      
      &:nth-child(3) {
        transform: rotate(-45deg) translate(5px, -5px);
        width: 100%;
      }
    }
  }
}

@keyframes pulse-glow {
  0% {
    opacity: 0.6;
    filter: blur(10px);
  }
  100% {
    opacity: 1;
    filter: blur(15px);
  }
}

@keyframes pulse-slow {
  0% {
    opacity: 0.1;
    transform: scale(1);
  }
  100% {
    opacity: 0.3;
    transform: scale(1.3);
  }
}

// Tablet and below: show hamburger menu and slide-out panel with Home, About, Projects
@media (max-width: 992px) {
  .navbar {
    padding: 1rem 0;
    overflow: visible;

    &.scrolled {
      padding: 0.75rem 0;
    }
  }

  .nav-toggle {
    display: flex;
  }

  .nav-links {
    position: fixed;
    top: 0;
    right: 0;
    width: 85%;
    max-width: 320px;
    height: 100vh;
    flex-direction: column;
    justify-content: center;
    gap: 0.5rem;
    background: rgba(15, 23, 42, 0.98);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    box-shadow: -5px 0 30px rgba(0, 0, 0, 0.3);
    transform: translateX(100%);
    opacity: 0;
    visibility: hidden;
    transition: transform 0.35s cubic-bezier(0.16, 1, 0.3, 1),
                opacity 0.35s ease,
                visibility 0.35s;
    z-index: 1000;
    padding: 4rem 2rem 2rem;

    &.open {
      transform: translateX(0);
      opacity: 1;
      visibility: visible;
    }

    .nav-item.desktop-only {
      display: block;
      width: 100%;
    }

    .nav-item.mobile-only {
      display: none;
    }

    .nav-link {
      font-size: 1.25rem;
      width: 100%;
      text-align: center;
      padding: 1rem 1.25rem;
      min-height: 48px;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: var(--border-radius);

      .nav-dot {
        width: 8px;
        height: 8px;
      }

      &:hover {
        background: rgba(59, 130, 246, 0.15);
      }
    }
  }

  .desktop-only {
    display: none;
  }

  .navbar .container .desktop-only {
    display: none;
  }
}

@media (max-width: 768px) {
  .navbar .container {
    padding-left: 1rem;
    padding-right: 1rem;
  }
  
  .logo {
    .logo-details {
      display: none;
    }
  }
  
  .nav-links {
    width: 80%;
    max-width: 300px;
  }
}

// Hide/show classes for mobile/desktop elements
.mobile-only {
  display: none;
}

.desktop-only {
  display: block;
}
</style>
