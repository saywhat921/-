<script setup>
import { ref, computed } from 'vue';

// File state management
const file = ref(null);
const isDragging = ref(false);

// Computed properties
const fileName = computed(() => file.value ? file.value.name : '');
const fileSize = computed(() => {
  if (!file.value) return '';
  const size = file.value.size;
  if (size < 1024) return `${size} B`;
  if (size < 1024 * 1024) return `${(size / 1024).toFixed(2)} KB`;
  return `${(size / (1024 * 1024)).toFixed(2)} MB`;
});

// Handle file drag and drop
const handleDragOver = (e) => {
  e.preventDefault();
  isDragging.value = true;
};

const handleDragLeave = () => {
  isDragging.value = false;
};

const handleDrop = (e) => {
  e.preventDefault();
  isDragging.value = false;
  if (e.dataTransfer.files.length) {
    file.value = e.dataTransfer.files[0];
  }
};

// Handle file selection
const handleFileSelect = (e) => {
  if (e.target.files.length) {
    file.value = e.target.files[0];
  }
};

// Navigation buttons
const handleLastStep = () => {
  console.log('Go to last step');
  // In a real application, this would navigate to the previous step
};

const handleFinish = () => {
  if (!file.value) {
    alert('Please upload your resume first');
    return;
  }
  console.log('Finish with file:', file.value.name);
  // In a real application, this would submit the form or proceed to completion
};
</script>

<template>
  <div class="container">
    <div class="upload-wrapper">
      <!-- Left section with title and illustration -->
      <div class="left-section">
        <h1 class="main-title">Finish!</h1>
        <h2 class="sub-title">Upload Your Resume</h2>
        
        <div class="step-indicator">
          <div class="step-circle active">
            <span class="step-number">1</span>
          </div>
          <div class="step-text">
            <p>Upload your resume, the platform will help you parse and optimize, you're this step!</p>
          </div>
        </div>
        
        <!-- Cat and phone illustration -->
        <div class="illustration">
          <img src="/1.png" alt="Cat and phone illustration" style="max-width: 100%; height: auto;">
        </div>
      </div>
      
      <!-- Right section with upload area -->
      <div class="right-section">
        <h3 class="section-title">Upload file</h3>
        
        <!-- Upload area -->
        <div 
          class="upload-area" 
          :class="{ 'dragging': isDragging, 'has-file': file }"
          @dragover="handleDragOver"
          @dragleave="handleDragLeave"
          @drop="handleDrop"
          @click="() => document.getElementById('fileInput').click()"
        >
          <input 
            id="fileInput" 
            type="file" 
            class="file-input" 
            accept=".pdf,.doc,.docx"
            @change="handleFileSelect"
          />
          
          <div class="upload-content">
            <svg width="48" height="48" viewBox="0 0 24 24" fill="#4285F4">
              <path d="M12 2L2 7L12 12L22 7L12 2Z"/>
              <path d="M2 17L12 22L22 17M2 12L12 17L22 12" stroke="#4285F4" stroke-width="2"/>
            </svg>
            <p class="upload-text">Drag your resume to the upload area, or click to browse files</p>
            <div v-if="file" class="file-info">
              <p class="selected-file">{{ fileName }}</p>
              <p class="file-size-text">{{ fileSize }}</p>
            </div>
          </div>
          

        </div>
        
        <!-- Buttons -->
        <div class="buttons-container">
          <button type="button" class="secondary-btn" @click="handleLastStep">Last step</button>
          <button type="button" class="primary-btn" @click="handleFinish">Finish</button>
        </div>
        
        <!-- Progress indicator -->
        <div class="progress-indicator">
          <div class="step-line"></div>
          <div class="step-dot active"></div>
          <div class="step-line"></div>
          <div class="step-dot active"></div>
          <div class="step-line"></div>
          <div class="step-dot"></div>
        </div>
      </div>
    </div>
  </div>
</template>

<style>
/* Global styles */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  background-color: #ffffff;
  color: #202124;
  line-height: 1.5;
}

.container {
  width: 100%;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 2rem;
}

.upload-wrapper {
  display: flex;
  gap: 4rem;
  max-width: 1200px;
  width: 100%;
  align-items: center;
}

/* Left section */
.left-section {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  max-width:400px;
}

.main-title {
  font-size: 2.5rem;
  font-weight: 700;
  color: #202124;
  margin-bottom: 0.5rem;
}

.sub-title {
  font-size: 1.8rem;
  font-weight: 500;
  color: #4285F4;
  margin-bottom: 2rem;
}

.step-indicator {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 2rem;
}

.step-circle {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background-color: #4285F4;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 1.2rem;
}

.step-circle.active {
  background-color: #4285F4;
}

.step-text p {
  color: #5f6368;
  font-size: 0.9rem;
  line-height: 1.4;
}

.illustration {
  margin-top: 2rem;
  align-self: center;
}

/* Right section */
.right-section {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 2rem;
  max-width: 700px;
  background-color: #f8f9fa;
}

.section-title {
  font-size: 1.5rem;
  font-weight: 600;
  color: #202124;
  margin-bottom: 1rem;
  margin-left: calc(50% - 250px);
}

.upload-area {
  border: 2px dashed #dadce0;
  border-radius: 8px;
  padding: 1.5rem;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  width: 100%;
  max-width: 500px;
  height: 300px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #f8f9fa;
  margin: 0 auto;
}

.upload-area:hover, .upload-area.dragging {
  border-color: #4285F4;
  background-color: #e8f0fe;
}

.upload-area.has-file {
  border-style: solid;
  border-color: #34a853;
  background-color: #e6f4ea;
}

.file-input {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  opacity: 0;
  cursor: pointer;
}

.upload-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
  text-align: center;
}

.upload-text {
  color: #5f6368;
  font-size: 0.95rem;
  line-height: 1.4;
}

.file-info {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #dadce0;
  width: 100%;
}

.selected-file {
  font-weight: 500;
  color: #202124;
  word-break: break-all;
}

.file-size-text {
  color: #5f6368;
  font-size: 0.85rem;
}

.size-indicator {
  position: absolute;
  bottom: 1rem;
  right: 1rem;
  color: #5f6368;
  font-size: 0.8rem;
  opacity: 0.7;
}

/* Buttons */
  .buttons-container {
    display: flex;
    gap: 1rem;
    justify-content: center;
    margin-top: 1.5rem;
    margin-left: auto;
    margin-right: auto;
  }

.primary-btn, .secondary-btn {
  padding: 0.75rem 2rem;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
  min-width: 150px;
  color: white;
}

.secondary-btn {
  background-color: #5a95ff;
}

.primary-btn {
  background-color: #1967d2;
  color: white;
}

.primary-btn:hover {
  background-color: #3367d6;
  box-shadow: 0 1px 2px 0 rgba(66, 133, 244, 0.3), 0 1px 3px 1px rgba(66, 133, 244, 0.15);
}

.secondary-btn {
  background-color: white;
  color: #4285F4;
  border: 1px solid #dadce0;
}

.secondary-btn:hover {
  background-color: #f8f9fa;
  border-color: #dadce0;
  box-shadow: 0 1px 2px 0 rgba(60, 64, 67, 0.3), 0 1px 3px 1px rgba(60, 64, 67, 0.15);
}

/* Progress indicator */
.progress-indicator {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-top: 2rem;
  width: 100%;
  position: static;
}

.step-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background-color: #dadce0;
  z-index: 2;
}

.step-dot.active {
  background-color: #4285F4;
}

.step-line {
  width: 20px;
  height: 2px;
  background-color: #dadce0;
  position: relative;
  z-index: 1;
}

.step-line:nth-child(1) {
  background-color: #4285F4;
}

.step-line:nth-child(3) {
  background-color: #4285F4;
}

/* Responsive design */
@media (max-width: 992px) {
  .upload-wrapper {
    flex-direction: column;
    gap: 2rem;
  }

  .section-title{
    margin-left: 0;
  }
  
  .left-section,
  .right-section {
    max-width: 100%;
  }
  
  .illustration {
    margin-top: 1rem;
  }
}

@media (max-width: 480px) {
  .container {
    padding: 1rem;
  }
  
  .main-title {
    font-size: 2rem;
  }
  
  .sub-title {
    font-size: 1.5rem;
  }
  
  .upload-area {
    padding: 1.5rem;
    min-height: 180px;
  }
  
  .buttons-container {
    flex-direction: column;
  }
  
  .primary-btn, .secondary-btn {
    width: 100%;
  }
}
</style>
