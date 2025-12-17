<template>
  <div class="color-palette">
    <div class="palette-header">
      <h2>Ваша палитра</h2>
      <p class="palette-description">
        Кликните на цвет, чтобы скопировать его значение. Нажмите на значок 🔒 чтобы закрепить цвет.
      </p>
    </div>
    
    <div class="colors-grid">
      <div 
        v-for="(color, index) in colors" 
        :key="index"
        class="color-card"
        :class="{ locked: isColorLocked(index) }"
        :style="{ backgroundColor: color }"
        @click="$emit('copyColor', color)"
      >
        <div class="color-info" :class="{ light: isLightColor(color) }">
          <div class="color-value">
            {{ formatColorValue(color) }}
          </div>
          <button 
            class="lock-button"
            :class="{ locked: isColorLocked(index) }"
            @click.stop="$emit('toggleLock', index)"
            :title="isColorLocked(index) ? 'Разблокировать цвет' : 'Закрепить цвет'"
          >
            {{ isColorLocked(index) ? '🔓' : '🔒' }}
          </button>
        </div>
        <div class="color-index">{{ index + 1 }}</div>
      </div>
    </div>
  </div>
</template>

<script>
import { computed } from 'vue'

export default {
  name: 'ColorPalette',
  props: {
    colors: {
      type: Array,
      required: true,
      default: () => []
    },
    colorFormat: {
      type: String,
      default: 'hex'
    },
    lockedColors: {
      type: Array,
      default: () => []
    }
  },
  emits: ['toggleLock', 'copyColor'],
  setup(props) {
    const isLightColor = (hexColor) => {
      const hex = hexColor.replace('#', '')
      const r = parseInt(hex.substr(0, 2), 16)
      const g = parseInt(hex.substr(2, 2), 16)
      const b = parseInt(hex.substr(4, 2), 16)
      
      const brightness = (r * 299 + g * 587 + b * 114) / 1000
      return brightness > 128
    }

    const hexToRgb = (hex) => {
      const result = /^#?([a-f\d]{2})([a-f\d]{2})([a-f\d]{2})$/i.exec(hex)
      return result ? {
        r: parseInt(result[1], 16),
        g: parseInt(result[2], 16),
        b: parseInt(result[3], 16)
      } : { r: 0, g: 0, b: 0 }
    }

    const formatColorValue = (color) => {
      if (props.colorFormat === 'rgb') {
        const rgb = hexToRgb(color)
        return `rgb(${rgb.r}, ${rgb.g}, ${rgb.b})`
      }
      return color.toUpperCase()
    }

    const isColorLocked = (index) => {
      return !!props.lockedColors[index]
    }

    return {
      isLightColor,
      formatColorValue,
      isColorLocked
    }
  }
}
</script>

<style scoped>
.color-palette {
  background: white;
  padding: 2rem;
  border-radius: 10px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  margin-bottom: 2rem;
}

.palette-header {
  margin-bottom: 1.5rem;
}

.palette-header h2 {
  color: #333;
  margin-bottom: 0.5rem;
  font-size: 1.8rem;
}

.palette-description {
  color: #666;
  font-size: 0.95rem;
}

.colors-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 1rem;
}

.color-card {
  height: 160px;
  border-radius: 10px;
  position: relative;
  cursor: pointer;
  overflow: hidden;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  border: 2px solid transparent;
}

.color-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
}

.color-card.locked {
  border: 2px solid #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.color-info {
  padding: 0.75rem;
  background: rgba(0, 0, 0, 0.7);
  color: white;
  border-radius: 10px 10px 0 0;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.color-info.light {
  background: rgba(255, 255, 255, 0.9);
  color: #333;
}

.color-value {
  font-family: 'Courier New', monospace;
  font-size: 0.85rem;
  font-weight: 600;
  user-select: none;
}

.lock-button {
  background: rgba(255, 255, 255, 0.2);
  border: none;
  border-radius: 50%;
  width: 30px;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  font-size: 1rem;
  transition: all 0.3s ease;
}

.lock-button:hover {
  transform: scale(1.1);
}

.lock-button.locked {
  background: #667eea;
  color: white;
}

.color-index {
  padding: 0.5rem;
  text-align: center;
  font-weight: bold;
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.9);
  background: rgba(0, 0, 0, 0.4);
  border-radius: 0 0 10px 10px;
}

@media (max-width: 768px) {
  .colors-grid {
    grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
  }
  
  .color-card {
    height: 140px;
  }
}
</style>