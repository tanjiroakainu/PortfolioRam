<template>
  <div class="contact-page">
    <PageHeader 
      title="Contact Me" 
      subtitle="Let's discuss your project or job opportunity"
    />
    
    <section class="contact-content container">
      <div class="contact-info">
        <h2>💻 Accepting Commission</h2>
        <p>From one-time builds to long-term capstone system — frontend, backend, database, APIs — unlimited refactoring until it's perfect.</p>
        <p><strong>📩 Drop your price or project idea!</strong></p>
        <p>📌 Full transparency, flexible deals.<br>📁 Proof of legitimacy.</p>
        <p>Kindly wait for my response.</p>
        
        <div class="commission-details">
          <h3>🎯 Services Offered</h3>
          <ul>
            <li>Docker, Kubernetes · Python (Flask, Django) · Vue/React · PHP (Native, Laravel)</li>
            <li>Vue, Angular, React Native (Python / PHP Laravel / Node.js)</li>
            <li>Flutter, React Native Expo · TypeScript, JavaScript · Java, Kotlin, Swift</li>
            <li>MySQL, MongoDB, SQLite · Firebase · Supabase · Next.js</li>
            <li>Vanilla HTML &amp; CSS – Clean, fast, responsive</li>
          </ul>
        </div>
        
        <div class="contact-methods">
          <div class="contact-method">
            <div class="icon">
              <i class="fa-solid fa-envelope" />
            </div>
            <div class="details">
              <h3>Email</h3>
              <p><a href="mailto:contact@example.com">contact@example.com</a></p>
            </div>
          </div>
          
          <div class="contact-method">
            <div class="icon">
              <i class="fa-brands fa-facebook" />
            </div>
            <div class="details">
              <h3>Facebook</h3>
              <p>
                <a
                  href="https://www.facebook.com/jangao2000"
                  target="_blank"
                  rel="noopener noreferrer"
                >facebook.com/jangao2000</a><br>
                <a
                  href="https://www.facebook.com/asunezoe100"
                  target="_blank"
                  rel="noopener noreferrer"
                >facebook.com/asunezoe100</a><br>
                <a
                  href="https://www.facebook.com/profile.php?id=61577387592988"
                  target="_blank"
                  rel="noopener noreferrer"
                >Raminder Jangao (Facebook)</a>
              </p>
            </div>
          </div>
          
          <div class="contact-method">
            <div class="icon">
              <i class="fa-brands fa-youtube" />
            </div>
            <div class="details">
              <h3>YouTube</h3>
              <p>
                <a
                  href="https://www.youtube.com/@FullstackDeveloper2000"
                  target="_blank"
                  rel="noopener noreferrer"
                >@FullstackDeveloper2000</a>
              </p>
            </div>
          </div>
          
          <div class="contact-method">
            <div class="icon">
              <i class="fa-brands fa-github" />
            </div>
            <div class="details">
              <h3>GitHub</h3>
              <p>
                <a
                  href="https://github.com/raminderjangao"
                  target="_blank"
                >github.com/raminderjangao</a>
              </p>
            </div>
          </div>
        </div>
      </div>
      
      <div class="contact-form">
        <h2>💬 Drop Your Price or Project Idea</h2>
        <p class="form-intro">
          Share your project requirements or price range — full transparency, flexible deals.
        </p>
        <form @submit.prevent="submitForm">
          <div class="form-group">
            <label for="name">Name</label>
            <input 
              id="name" 
              v-model="formData.name" 
              type="text" 
              placeholder="Your full name"
              required
              :class="{ 'error': formErrors.name }"
            >
            <p
              v-if="formErrors.name"
              class="error-message"
            >
              {{ formErrors.name }}
            </p>
          </div>
          
          <div class="form-group">
            <label for="email">Email</label>
            <input 
              id="email" 
              v-model="formData.email" 
              type="email" 
              placeholder="your.email@example.com"
              required
              :class="{ 'error': formErrors.email }"
            >
            <p
              v-if="formErrors.email"
              class="error-message"
            >
              {{ formErrors.email }}
            </p>
          </div>
          
          <div class="form-group">
            <label for="subject">Project Type / Subject</label>
            <input 
              id="subject" 
              v-model="formData.subject" 
              type="text" 
              placeholder="e.g., E-commerce Website, Mobile App, API Development"
              required
              :class="{ 'error': formErrors.subject }"
            >
            <p
              v-if="formErrors.subject"
              class="error-message"
            >
              {{ formErrors.subject }}
            </p>
          </div>
          
          <div class="form-group">
            <label for="message">Project Details & Budget</label>
            <textarea 
              id="message" 
              v-model="formData.message" 
              rows="5" 
              required
              :class="{ 'error': formErrors.message }"
            />
            <p
              v-if="formErrors.message"
              class="error-message"
            >
              {{ formErrors.message }}
            </p>
          </div>
          
          <button
            type="submit"
            class="btn primary"
            :disabled="isSubmitting"
          >
            {{ isSubmitting ? 'Sending...' : 'Send Message' }}
          </button>
          
          <div
            v-if="formStatus"
            class="form-status"
          >
            <p :class="formStatus.type">
              {{ formStatus.message }}
            </p>
          </div>
        </form>
      </div>
    </section>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue';
import PageHeader from '@/components/PageHeader.vue';

interface FormData {
  name: string;
  email: string;
  subject: string;
  message: string;
}

interface FormErrors {
  name?: string;
  email?: string;
  subject?: string;
  message?: string;
}

interface FormStatus {
  type: 'success' | 'error';
  message: string;
}

const formData = reactive<FormData>({
  name: '',
  email: '',
  subject: '',
  message: ''
});

const formErrors = reactive<FormErrors>({});
const formStatus = ref<FormStatus | null>(null);
const isSubmitting = ref(false);

const validateForm = (): boolean => {
  formErrors.name = formData.name ? undefined : 'Name is required';
  formErrors.email = formData.email ? undefined : 'Email is required';
  
  if (formData.email && !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.email)) {
    formErrors.email = 'Please enter a valid email address';
  }
  
  formErrors.subject = formData.subject ? undefined : 'Subject is required';
  formErrors.message = formData.message ? undefined : 'Message is required';
  
  return !Object.values(formErrors).some(error => error !== undefined);
};

const submitForm = async () => {
  if (!validateForm()) {
    return;
  }
  
  isSubmitting.value = true;
  
  try {
    // In a real application, you would send this data to your server
    // await axios.post('/api/contact', formData);
    
    // Simulate API call
    await new Promise(resolve => setTimeout(resolve, 1500));
    
    formStatus.value = {
      type: 'success',
      message: 'Your message has been sent successfully! I will get back to you soon.'
    };
    
    // Reset form
    Object.keys(formData).forEach(key => {
      formData[key as keyof FormData] = '';
    });
  } catch (error) {
    formStatus.value = {
      type: 'error',
      message: 'There was an error sending your message. Please try again later.'
    };
  } finally {
    isSubmitting.value = false;
  }
};
</script>

<style lang="scss" scoped>
.contact-content {
  display: flex;
  gap: 3rem;
  padding: 3rem 0;
}

.contact-info, .contact-form {
  flex: 1;
}

.contact-methods {
  margin-top: 2rem;
}

.contact-method {
  display: flex;
  align-items: flex-start;
  margin-bottom: 1.5rem;
  
  .icon {
    width: 40px;
    height: 40px;
    display: flex;
    align-items: center;
    justify-content: center;
    background-color: var(--color-primary-light);
    color: white;
    border-radius: 50%;
    margin-right: 1rem;
  }
  
  .details {
    h3 {
      margin-bottom: 0.25rem;
      font-size: 1.1rem;
    }
    
    p {
      margin-bottom: 0;
    }
  }
}

.form-group {
  margin-bottom: 1.5rem;
  
  label {
    display: block;
    margin-bottom: 0.5rem;
    font-weight: 500;
  }
  
  input, textarea {
    width: 100%;
    padding: 0.75rem;
    border: 1px solid var(--color-border);
    border-radius: var(--border-radius);
    font-family: var(--font-primary);
    font-size: 1rem;
    transition: var(--transition);
    
    &:focus {
      outline: none;
      border-color: var(--color-primary);
      box-shadow: 0 0 0 2px rgba(37, 99, 235, 0.2);
    }
    
    &.error {
      border-color: #ef4444;
    }
  }
  
  .error-message {
    color: #ef4444;
    margin-top: 0.5rem;
    font-size: 0.875rem;
  }
}

.form-status {
  margin-top: 1.5rem;
  
  .success {
    color: #10b981;
    padding: 0.75rem;
    background-color: rgba(16, 185, 129, 0.1);
    border-radius: var(--border-radius);
  }
  
  .error {
    color: #ef4444;
    padding: 0.75rem;
    background-color: rgba(239, 68, 68, 0.1);
    border-radius: var(--border-radius);
  }
}

@media (max-width: 768px) {
  .contact-content {
    flex-direction: column;
  }
}

@media (max-width: 480px) {
  .contact-page .contact-content {
    padding: 1.5rem 0;
    gap: 1.5rem;
  }
  
  .contact-info,
  .contact-form {
    min-width: 100%;
  }
  
  .commission-details {
    padding: 1rem;
  }
  
  .contact-method {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
  }
  
  .form-group input,
  .form-group textarea {
    font-size: 16px; // Prevents zoom on focus on iOS
  }
}
</style>
