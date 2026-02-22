<template>
  <footer class="footer">
    <div class="footer-bg">
      <div class="footer-circuit" />
      <div class="footer-glow left" />
      <div class="footer-glow right" />
    </div>
    
    <div class="footer-wave">
      <svg
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 1440 320"
      >
        <path
          fill="transparent"
          fill-opacity="0"
          d="M0,224L40,213.3C80,203,160,181,240,181.3C320,181,400,203,480,229.3C560,256,640,288,720,277.3C800,267,880,213,960,197.3C1040,181,1120,203,1200,213.3C1280,224,1360,224,1400,224L1440,224L1440,320L1400,320C1360,320,1280,320,1200,320C1120,320,1040,320,960,320C880,320,800,320,720,320C640,320,560,320,480,320C400,320,320,320,240,320C160,320,80,320,40,320L0,320Z"
        />
      </svg>
    </div>
    
    <div class="container">
      <div class="footer-content">
        <div class="footer-manifesto">
          <div class="footer-logo-container">
            <router-link
              to="/"
              class="footer-logo"
            >
              <span class="logo-text">RJ</span>
              <div class="logo-orbit">
                <span class="orbit-dot" />
              </div>
            </router-link>
          </div>
          
          <div class="code-philosophy">
            <pre><code><span class="cm-keyword">function</span> <span class="cm-def">createSolution</span>(<span class="cm-variable">problem</span>) {
  <span class="cm-keyword">const</span> <span class="cm-def">understanding</span> = <span class="cm-variable">analyze</span>(<span class="cm-variable">problem</span>);
  <span class="cm-keyword">const</span> <span class="cm-def">approach</span> = <span class="cm-variable">design</span>(<span class="cm-variable">understanding</span>);
  <span class="cm-keyword">const</span> <span class="cm-def">implementation</span> = <span class="cm-variable">build</span>(<span class="cm-variable">approach</span>);
  <span class="cm-keyword">return</span> <span class="cm-variable">test</span>(<span class="cm-variable">implementation</span>);
}</code></pre>
          </div>
          
          <p class="code-quote">
            "Code is poetry written for machines but read by humans."
          </p>
          
          <div class="social-links">
            <a
              href="https://www.facebook.com/jangao2000"
              target="_blank"
              rel="noopener noreferrer"
              class="social-link facebook"
            >
              <i class="fab fa-facebook-f" />
            </a>
            <a
              href="https://www.facebook.com/asunezoe100"
              target="_blank"
              rel="noopener noreferrer"
              class="social-link facebook"
            >
              <i class="fab fa-facebook-f" />
            </a>
            <a
              href="https://www.facebook.com/profile.php?id=61577387592988"
              target="_blank"
              rel="noopener noreferrer"
              class="social-link facebook"
              title="Raminder Jangao (Facebook)"
            >
              <i class="fab fa-facebook-f" />
            </a>
            <a
              href="https://www.youtube.com/@FullstackDeveloper2000"
              target="_blank"
              rel="noopener noreferrer"
              class="social-link youtube"
              title="YouTube"
            >
              <i class="fab fa-youtube" />
            </a>
            <a
              href="https://github.com/raminderjangao"
              target="_blank"
              rel="noopener noreferrer"
              class="social-link github"
            >
              <i class="fab fa-github" />
            </a>
            <a
              href="mailto:contact@example.com"
              class="social-link email"
            >
              <i class="fas fa-envelope" />
            </a>
          </div>
        </div>
        
        <div class="footer-links">
          <div class="link-group">
            <h3>Navigation</h3>
            <ul>
              <li
                v-for="link in navLinks"
                :key="link.path"
              >
                <router-link :to="link.path">
                  <i class="fas fa-angle-right" />
                  {{ link.name }}
                </router-link>
              </li>
            </ul>
          </div>
          
          <div class="link-group">
            <h3>Digital Realm</h3>
            <ul>
              <li>
                <a
                  href="https://github.com/raminderjangao"
                  target="_blank"
                >
                  <i class="fab fa-github" /> Algorithm Repository
                </a>
              </li>
              <li>
                <a
                  href="https://linkedin.com/in/raminderjangao"
                  target="_blank"
                >
                  <i class="fab fa-linkedin" /> Professional Network
                </a>
              </li>
              <li>
                <a
                  href="https://twitter.com/raminderjangao"
                  target="_blank"
                >
                  <i class="fab fa-twitter" /> Thought Stream
                </a>
              </li>
              <li>
                <a
                  href="https://dev.to/raminderjangao"
                  target="_blank"
                >
                  <i class="fab fa-dev" /> Knowledge Base
                </a>
              </li>
            </ul>
          </div>
        </div>
      </div>
      
      <div class="footer-bottom">
        <div class="matrix-copyright">
          <span class="code-comment">// Algorithms crafted with passion</span>
          <span class="code-line">const year = <span class="code-number">{{ currentYear }}</span>;</span>
          <span class="code-line">const rights = <span class="code-string">"All rights reserved"</span>;</span>
          <span class="code-line">console.log(<span class="code-string">`© ${year} Raminder Jangao. ${rights}`</span>);</span>
        </div>
        
        <div class="tech-stack">
          <span>Compiled with:</span>
          <div class="tech-icons">
            <i
              class="fab fa-vuejs tech-icon vue"
              title="Vue.js"
            />
            <i
              class="fab fa-js-square tech-icon ts"
              title="TypeScript"
            />
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<script lang="ts" setup>
import { computed } from 'vue';

const navLinks = [
  { name: 'Home', path: '/' },
  { name: 'About', path: '/about' },
  { name: 'Projects', path: '/projects' }
];

const currentYear = computed(() => new Date().getFullYear());
</script>

<style lang="scss" scoped>
.footer {
  position: relative;
  background-color: transparent;
  padding: 7rem 0 1.5rem;
  margin-top: 5rem;
  overflow: hidden;
  
  .footer-bg {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: 0;
    
    .footer-circuit {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background-image: 
        radial-gradient(circle at 25% 30%, rgba(16, 185, 129, 0.05) 0%, transparent 15%),
        radial-gradient(circle at 75% 70%, rgba(59, 130, 246, 0.05) 0%, transparent 15%);
      opacity: 0.5;
    }
    
    .footer-glow {
      position: absolute;
      width: 300px;
      height: 300px;
      border-radius: 50%;
      filter: blur(100px);
      
      &.left {
        bottom: -150px;
        left: -150px;
        background: rgba(16, 185, 129, 0.05);
      }
      
      &.right {
        top: -150px;
        right: -150px;
        background: rgba(59, 130, 246, 0.05);
      }
    }
  }
  
  .footer-wave {
    position: absolute;
    top: -100px;
    left: 0;
    width: 100%;
    z-index: -1;
    overflow: hidden;
    
    svg {
      display: block;
      width: 100%;
      height: auto;
    }
  }
  
  .footer-content {
    position: relative;
    z-index: 1;
    display: flex;
    justify-content: space-between;
    margin-bottom: 3rem;
    
    .footer-manifesto {
      max-width: 400px;
      
      .footer-logo-container {
        margin-bottom: 1.5rem;
        position: relative;
        width: fit-content;
      }
      
      .footer-logo {
        position: relative;
        display: inline-block;
        font-family: var(--font-heading);
        font-weight: 700;
        font-size: 2.5rem;
        background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-ice) 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        text-fill-color: transparent;
        text-shadow: 0 0 10px rgba(59, 130, 246, 0.3);
        
        .logo-orbit {
          position: absolute;
          top: 50%;
          left: 50%;
          transform: translate(-50%, -50%);
          width: 50px;
          height: 50px;
          border: 1px dashed rgba(59, 130, 246, 0.3);
          border-radius: 50%;
          animation: rotate 10s linear infinite;
          
          .orbit-dot {
            position: absolute;
            top: -4px;
            left: 50%;
            transform: translateX(-50%);
            width: 8px;
            height: 8px;
            background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-ice) 100%);
            border-radius: 50%;
            box-shadow: 0 0 10px rgba(59, 130, 246, 0.5);
          }
        }
        
        &::after {
          display: none;
        }
      }
      
      .code-philosophy {
        background: transparent;
        border-radius: var(--border-radius);
        padding: 1.25rem;
        margin-bottom: 1.5rem;
        border-left: 3px solid;
        border-image: linear-gradient(to bottom, var(--color-primary), var(--color-ice)) 1;
        overflow-x: auto;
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
            rgba(59, 130, 246, 0.05) 50%, 
            transparent 100%);
          background-size: 200% 100%;
          animation: shimmer 3s linear infinite;
          pointer-events: none;
        }
        
        pre {
          margin: 0;
          
          code {
            font-family: var(--font-matrix);
            color: #e2e8f0;
            font-size: 0.9rem;
            line-height: 1.5;
            
            .cm-keyword {
              color: #bd93f9; // purple
            }
            
            .cm-def {
              color: #8be9fd; // cyan
            }
            
            .cm-variable {
              color: #f8f8f2; // white
            }
          }
        }
      }
      
      .code-quote {
        font-style: italic;
        color: var(--color-ice-light);
        border-left: 3px solid;
        border-image: linear-gradient(to bottom, var(--color-ice), transparent) 1;
        padding-left: 1rem;
        margin-bottom: 1.5rem;
      }
      
      .social-links {
        display: flex;
        gap: 1rem;
        
        .social-link {
          display: flex;
          align-items: center;
          justify-content: center;
          width: 36px;
          height: 36px;
          border-radius: 50%;
          background: transparent;
          color: var(--color-text-light);
          font-size: 1rem;
          transition: all 0.3s ease;
          border: 1px solid rgba(59, 130, 246, 0.35);
          position: relative;
          overflow: hidden;
          
          &::after {
            display: none;
          }
          
          &::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-ice) 100%);
            opacity: 0;
            transition: all 0.3s ease;
            z-index: -1;
          }
          
          &:hover {
            transform: translateY(-5px);
            color: white;
            border-color: transparent;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
            
            &::before {
              opacity: 1;
            }
            
            &.github {
              background: #333;
            }
            
            &.linkedin {
              background: #0077b5;
            }
            
            &.twitter {
              background: #1da1f2;
            }
            
            &.email {
              background: #ea4335;
            }
            
            &.youtube {
              background: #ff0000;
            }
          }
        }
      }
    }
    
    .footer-links {
      display: flex;
      gap: 3rem;
      
      .link-group {
        h3 {
          font-size: 1.1rem;
          margin-bottom: 1.2rem;
          color: var(--color-ice);
          position: relative;
          
          &::after {
            content: '';
            position: absolute;
            bottom: -0.5rem;
            left: 0;
            width: 30px;
            height: 2px;
            background: linear-gradient(90deg, var(--color-primary) 0%, var(--color-ice) 100%);
            border-radius: 1px;
          }
        }
        
        ul {
          list-style: none;
          
          li {
            margin-bottom: 0.8rem;
            
            a {
              color: var(--color-text-light);
              transition: var(--transition);
              display: flex;
              align-items: center;
              gap: 0.5rem;
              
              i {
                color: var(--color-primary-dark);
                font-size: 0.8rem;
                transition: var(--transition);
              }
              
              &:hover {
                color: var(--color-ice-light);
                transform: translateX(5px);
                
                i {
                  color: var(--color-ice);
                }
              }
            }
          }
        }
      }
    }
  }
  
  .footer-bottom {
    position: relative;
    z-index: 1;
    padding-top: 1.5rem;
    border-top: 1px solid rgba(59, 130, 246, 0.2);
    text-align: center;
    
    .matrix-copyright {
      display: flex;
      flex-direction: column;
      align-items: center;
      font-family: var(--font-matrix);
      margin-bottom: 1rem;
      
      .code-comment {
        color: #64748b;
        margin-bottom: 0.25rem;
      }
      
      .code-line {
        color: #e2e8f0;
        font-size: 0.9rem;
        margin-bottom: 0.25rem;
      }
      
      .code-number {
        color: #f472b6;
      }
      
      .code-string {
        color: #a3e635;
      }
    }
    
    .tech-stack {
      margin-top: 0.5rem;
      font-size: 0.875rem;
      color: var(--color-text-light);
      
      span {
        margin-right: 0.5rem;
      }
      
      .tech-icons {
        display: inline-flex;
        gap: 0.5rem;
        
        .tech-icon {
          font-size: 1.2rem;
          transition: var(--transition);
          
          &.vue {
            color: #42b883;
          }
          
          &.ts {
            color: #3178c6;
          }
          
          &:hover {
            transform: scale(1.2) translateY(-2px);
            filter: drop-shadow(0 0 5px currentColor);
          }
        }
      }
    }
  }
}

@keyframes rotate {
  from {
    transform: translate(-50%, -50%) rotate(0deg);
  }
  to {
    transform: translate(-50%, -50%) rotate(360deg);
  }
}

@keyframes shimmer {
  0% {
    background-position: -200% 0;
  }
  100% {
    background-position: 200% 0;
  }
}

@media (max-width: 992px) {
  .footer {
    .footer-content {
      flex-direction: column;
      gap: 3rem;
      
      .footer-manifesto {
        max-width: 100%;
      }
    }
  }
}

@media (max-width: 768px) {
  .footer {
    padding: 4rem 0 1.5rem;
    margin-top: 3rem;
    
    .footer-content {
      flex-direction: column;
      gap: 2rem;
      margin-bottom: 2rem;
      
      .footer-links {
        flex-direction: column;
        gap: 2rem;
      }
      
      .footer-manifesto {
        .code-philosophy {
          padding: 1rem;
          pre code {
            font-size: 0.8rem;
          }
        }
        .social-links {
          flex-wrap: wrap;
          gap: 0.75rem;
        }
      }
    }
    
    .footer-bottom {
      .matrix-copyright {
        .code-line {
          font-size: 0.8rem;
        }
      }
    }
  }
}

@media (max-width: 480px) {
  .footer {
    padding: 3rem 0 1.25rem;
    margin-top: 2rem;
    
    .footer-content {
      gap: 1.5rem;
      margin-bottom: 1.5rem;
      
      .footer-manifesto {
        .footer-logo {
          font-size: 1.75rem;
        }
        .code-philosophy {
          padding: 0.75rem;
          pre code {
            font-size: 0.75rem;
            line-height: 1.4;
          }
        }
        .code-quote {
          font-size: 0.9rem;
          padding-left: 0.75rem;
        }
        .social-links {
          justify-content: center;
          gap: 0.5rem;
          .social-link {
            width: 32px;
            height: 32px;
            font-size: 0.9rem;
          }
        }
      }
      
      .footer-links {
        gap: 1.5rem;
        .link-group {
          h3 {
            font-size: 1rem;
          }
          ul li {
            margin-bottom: 0.5rem;
            a {
              font-size: 0.9rem;
            }
          }
        }
      }
    }
    
    .footer-bottom {
      padding-top: 1.25rem;
      .matrix-copyright {
        .code-comment,
        .code-line {
          font-size: 0.75rem;
          text-align: center;
        }
      }
      .tech-stack {
        font-size: 0.8rem;
        .tech-icons .tech-icon {
          font-size: 1rem;
        }
      }
    }
  }
}
</style>
