<template>
  <div class="palette-preview" :class="backgroundColorClass">
    <h2>Превью палитры</h2>
    
    <div class="preview-content">
      <div class="ui-mockup">
        <div class="mockup-header" :style="{ backgroundColor: colors[0] || '#667eea' }">
          <div class="mockup-title" :style="{ color: getContrastColor(colors[0] || '#667eea') }">
            Заголовок сайта
          </div>
          <button 
            class="mockup-button"
            :style="{ 
              backgroundColor: colors[1] || '#764ba2',
              color: getContrastColor(colors[1] || '#764ba2')
            }"
          >
            Кнопка
          </button>
        </div>
        
        <div class="mockup-body">
          <div 
            class="mockup-card"
            :style="{ 
              backgroundColor: colors[2] || '#ffffff',
              borderColor: colors[3] || '#e2e8f0',
              color: getContrastColor(colors[2] || '#ffffff')
            }"
          >
            <h3 class="mockup-card-title" :style="{ color: colors[0] || '#667eea' }">
              Карточка контента
            </h3>
            <p>Это пример того, как будут выглядеть ваши цвета в реальном интерфейсе.</p>
            <div class="mockup-tags">
              <span 
                v-for="(color, index) in colors.slice(3, 6)" 
                :key="index"
                class="mockup-tag"
                :style="{ 
                  backgroundColor: color || '#e2e8f0',
                  color: getContrastColor(color || '#e2e8f0')
                }"
              >
                Тег {{ index + 1 }}
              </span>
            </div>
          </div>
        </div>
        
        <div class="mockup-footer" :style="{ backgroundColor: colors[1] || '#764ba2' }">
          <div class="footer-text" :style="{ color: getContrastColor(colors[1] || '#764ba2') }">
            Footer © 2024
          </div>
        </div>
      </div>
      
      <div class="color-info">
        <h3>Используемые цвета:</h3>
        <div class="color-breakdown">
          <div 
            v-for="(color, index) in colors.slice(0, 5)" 
            :key="index"
            class="breakdown-item"
          >
            <div 
              class="breakdown-color" 
              :style="{ backgroundColor: color }"
            ></div>
            <div class="breakdown-details">
              <div class="breakdown-hex">{{ color.toUpperCase() }}</div>
              <div class="breakdown-role">{{ getColorRole(index) }}</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { computed } from 'vue'

export default {
  name: 'PalettePreview',
  props: {
    colors: {
      type: Array,
      required: true,
      default: () => []
    },
    backgroundColor: {
      type: String,
      default: 'light'
    }
  },
  setup(props) {
    const getContrastColor = (hexColor) => {
      if (!hexColor) return '#000000'
      
      const hex = hexColor.replace('#', '')
      const r = parseInt(hex.substr(0, 2), 16)
      const g = parseInt(hex.substr(2, 2), 16)
      const b = parseInt(hex.substr(4, 2), 16)
      
      const brightness = (r * 299 + g * 587 + b * 114) / 1000
      return brightness > 128 ? '#000000' : '#ffffff'
    }

    const getColorRole = (index) => {
      const roles = [
        'Основной цвет',
        'Вторичный цвет',
        'Фон',
        'Обводка',
        'Акцент'
      ]
      return roles[index] || 'Дополнительный цвет'
    }

    const backgroundColorClass = computed(() => {
      return props.backgroundColor === 'dark' ? 'dark-bg' : 'light-bg'
    })

    return {
      getContrastColor,
      getColorRole,
      backgroundColorClass
    }
  }
}
</script>

<style scoped>
.palette-preview {
  background: white;
  padding: 2rem;
  border-radius: 10px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  margin-bottom: 2rem;
}

.palette-preview h2 {
  color: #333;
  margin-bottom: 1.5rem;
  font-size: 1.8rem;
}

.preview-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
}

.ui-mockup {
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
  height: 300px;
  display: flex;
  flex-direction: column;
}

.mockup-header {
  padding: 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.mockup-title {
  font-weight: bold;
  font-size: 1.2rem;
}

.mockup-button {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 5px;
  font-weight: 600;
  cursor: pointer;
  transition: opacity 0.3s ease;
}

.mockup-button:hover {
  opacity: 0.9;
}

.mockup-body {
  flex: 1;
  padding: 1rem;
  background-color: #f8f9fa;
}

.mockup-card {
  padding: 1rem;
  border: 2px solid;
  border-radius: 8px;
  height: 100%;
}

.mockup-card-title {
  margin-bottom: 0.5rem;
  font-size: 1.1rem;
}

.mockup-tags {
  display: flex;
  gap: 0.5rem;
  margin-top: 1rem;
  flex-wrap: wrap;
}

.mockup-tag {
  padding: 0.25rem 0.75rem;
  border-radius: 15px;
  font-size: 0.8rem;
  font-weight: 500;
}

.mockup-footer {
  padding: 0.75rem;
  text-align: center;
}

.footer-text {
  font-size: 0.9rem;
}

.color-info {
  padding: 1rem;
  background: #f8f9fa;
  border-radius: 10px;
}

.color-info h3 {
  margin-bottom: 1rem;
  color: #333;
}

.color-breakdown {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.breakdown-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.5rem;
  background: white;
  border-radius: 8px;
  transition: transform 0.3s ease;
}

.breakdown-item:hover {
  transform: translateX(5px);
}

.breakdown-color {
  width: 40px;
  height: 40px;
  border-radius: 6px;
  flex-shrink: 0;
}

.breakdown-details {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.breakdown-hex {
  font-family: 'Courier New', monospace;
  font-weight: 600;
  font-size: 0.9rem;
}

.breakdown-role {
  font-size: 0.8rem;
  color: #666;
}

.dark-bg {
  background-color: #1a202c;
}

.dark-bg h2,
.dark-bg .color-info h3 {
  color: #e2e8f0;
}

.dark-bg .color-info {
  background-color: #2d3748;
}

.dark-bg .breakdown-item {
  background-color: #2d3748;
}

.dark-bg .breakdown-role {
  color: #a0aec0;
}

@media (max-width: 1024px) {
  .preview-content {
    grid-template-columns: 1fr;
  }
  
  .ui-mockup {
    height: 250px;
  }
}
</style>