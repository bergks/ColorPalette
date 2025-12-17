<template>
  <div id="app">
    <header class="app-header">
      <h1>Генератор цветовых палитр</h1>
      <p>Создавайте гармоничные цветовые схемы для ваших проектов</p>
    </header>

    <main class="main-content">
      <div class="controls">
        <div class="settings">
          <div class="setting-group">
            <label>Количество цветов:</label>
            <select v-model="colorsCount" class="setting-select">
              <option value="3">3</option>
              <option value="5" selected>5</option>
              <option value="7">7</option>
            </select>
          </div>

          <div class="setting-group">
            <label>Формат отображения:</label>
            <div class="format-toggle">
              <button 
                @click="colorFormat = 'hex'" 
                :class="{ active: colorFormat === 'hex' }"
                class="format-button"
              >
                HEX
              </button>
              <button 
                @click="colorFormat = 'rgb'" 
                :class="{ active: colorFormat === 'rgb' }"
                class="format-button"
              >
                RGB
              </button>
            </div>
          </div>

          <div class="setting-group">
            <label>Фон превью:</label>
            <div class="format-toggle">
              <button 
                @click="previewBg = 'light'" 
                :class="{ active: previewBg === 'light' }"
                class="format-button"
              >
                Светлый
              </button>
              <button 
                @click="previewBg = 'dark'" 
                :class="{ active: previewBg === 'dark' }"
                class="format-button"
              >
                Тёмный
              </button>
            </div>
          </div>
        </div>

        <button @click="generatePalette" class="generate-button">
          Сгенерировать новую палитру
        </button>
      </div>

      <ColorPalette 
        :colors="palette"
        :colorFormat="colorFormat"
        :lockedColors="lockedColors"
        @toggleLock="toggleColorLock"
        @copyColor="copyToClipboard"
      />

      <PalettePreview 
        :colors="palette"
        :backgroundColor="previewBg"
      />

      <div v-if="showNotification" class="notification">
        <span class="notification-icon">✓</span>
        <span>HEX скопирован в буфер обмена!</span>
      </div>

      <div v-if="palette.length === 0" class="empty-state">
        <p>Нажмите кнопку "Сгенерировать новую палитру" чтобы создать вашу первую палитру!</p>
      </div>
    </main>

    <footer class="app-footer">
      <p>Vue 3 + Vite • Генератор цветовых палитр • Практика 27</p>
    </footer>
  </div>
</template>

<script>
import { ref, onMounted, watch } from 'vue'
import ColorPalette from './components/ColorPalette.vue'
import PalettePreview from './components/PalettePreview.vue'

export default {
  name: 'App',
  components: {
    ColorPalette,
    PalettePreview
  },
  setup() {
    const colorsCount = ref(5)
    const colorFormat = ref('hex')
    const previewBg = ref('light')
    const palette = ref([])
    const lockedColors = ref([])
    const showNotification = ref(false)
    let notificationTimeout = null

    const generateRandomColor = () => {
      const letters = '0123456789ABCDEF'
      let color = '#'
      for (let i = 0; i < 6; i++) {
        color += letters[Math.floor(Math.random() * 16)]
      }
      return color
    }

    const generateHarmoniousPalette = () => {
      const count = parseInt(colorsCount.value)
      const newPalette = []
      
      const baseHue = Math.floor(Math.random() * 360)
      const baseSaturation = 60 + Math.random() * 30
      const baseLightness = 40 + Math.random() * 20

      for (let i = 0; i < count; i++) {
        if (lockedColors.value[i]) {
          newPalette.push(lockedColors.value[i])
          continue
        }

        const hueVariation = (i * 60) % 360 
        const hue = (baseHue + hueVariation) % 360
        const saturation = baseSaturation + (Math.random() * 20 - 10)
        const lightness = baseLightness + (Math.random() * 20 - 10)
        
        const color = hslToHex(
          Math.max(0, Math.min(360, hue)),
          Math.max(0, Math.min(100, saturation)),
          Math.max(0, Math.min(100, lightness))
        )
        
        newPalette.push(color)
      }
      
      return newPalette
    }

    const hslToHex = (h, s, l) => {
      s /= 100
      l /= 100

      const c = (1 - Math.abs(2 * l - 1)) * s
      const x = c * (1 - Math.abs((h / 60) % 2 - 1))
      const m = l - c / 2

      let r, g, b

      if (h >= 0 && h < 60) {
        r = c; g = x; b = 0
      } else if (h >= 60 && h < 120) {
        r = x; g = c; b = 0
      } else if (h >= 120 && h < 180) {
        r = 0; g = c; b = x
      } else if (h >= 180 && h < 240) {
        r = 0; g = x; b = c
      } else if (h >= 240 && h < 300) {
        r = x; g = 0; b = c
      } else {
        r = c; g = 0; b = x
      }

      r = Math.round((r + m) * 255)
      g = Math.round((g + m) * 255)
      b = Math.round((b + m) * 255)

      return `#${r.toString(16).padStart(2, '0')}${g.toString(16).padStart(2, '0')}${b.toString(16).padStart(2, '0')}`
    }

    const hexToRgb = (hex) => {
      const result = /^#?([a-f\d]{2})([a-f\d]{2})([a-f\d]{2})$/i.exec(hex)
      return result ? {
        r: parseInt(result[1], 16),
        g: parseInt(result[2], 16),
        b: parseInt(result[3], 16)
      } : { r: 0, g: 0, b: 0 }
    }

    const formatColor = (color) => {
      if (colorFormat.value === 'rgb') {
        const rgb = hexToRgb(color)
        return `rgb(${rgb.r}, ${rgb.g}, ${rgb.b})`
      }
      return color.toUpperCase()
    }

    const generatePalette = () => {
      palette.value = generateHarmoniousPalette()
    }

    const toggleColorLock = (index) => {
      const newLockedColors = [...lockedColors.value]
      
      if (newLockedColors[index]) {
        newLockedColors[index] = null
      } else {
        newLockedColors[index] = palette.value[index]
      }
      
      lockedColors.value = newLockedColors
      saveToLocalStorage()
    }

    const copyToClipboard = async (color) => {
      const formattedColor = formatColor(color)
      
      try {
        await navigator.clipboard.writeText(formattedColor)
        showNotification.value = true
        
        if (notificationTimeout) {
          clearTimeout(notificationTimeout)
        }
        notificationTimeout = setTimeout(() => {
          showNotification.value = false
        }, 2000)
      } catch (err) {
        console.error('Ошибка копирования: ', err)
        const textArea = document.createElement('textarea')
        textArea.value = formattedColor
        document.body.appendChild(textArea)
        textArea.select()
        document.execCommand('copy')
        document.body.removeChild(textArea)
        
        showNotification.value = true
        notificationTimeout = setTimeout(() => {
          showNotification.value = false
        }, 2000)
      }
    }

    const saveToLocalStorage = () => {
      const data = {
        palette: palette.value,
        lockedColors: lockedColors.value,
        colorsCount: colorsCount.value,
        colorFormat: colorFormat.value,
        previewBg: previewBg.value
      }
      localStorage.setItem('colorPaletteApp', JSON.stringify(data))
    }

    const loadFromLocalStorage = () => {
      const saved = localStorage.getItem('colorPaletteApp')
      if (saved) {
        const data = JSON.parse(saved)
        palette.value = data.palette || []
        lockedColors.value = data.lockedColors || []
        colorsCount.value = data.colorsCount || 5
        colorFormat.value = data.colorFormat || 'hex'
        previewBg.value = data.previewBg || 'light'
      }
    }

    onMounted(() => {
      loadFromLocalStorage()
      if (palette.value.length === 0) {
        generatePalette()
      }
    })

    watch([palette, lockedColors, colorsCount, colorFormat, previewBg], () => {
      saveToLocalStorage()
    }, { deep: true })

    return {
      colorsCount,
      colorFormat,
      previewBg,
      palette,
      lockedColors,
      showNotification,
      generatePalette,
      toggleColorLock,
      copyToClipboard,
      formatColor
    }
  }
}
</script>

<style scoped>
#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background-color: #f8f9fa;
}

.app-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 2rem;
  text-align: center;
}

.app-header h1 {
  margin-bottom: 0.5rem;
  font-size: 2.5rem;
}

.app-header p {
  opacity: 0.9;
  font-size: 1.1rem;
}

.main-content {
  flex: 1;
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
}

.controls {
  background: white;
  padding: 1.5rem;
  border-radius: 10px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  margin-bottom: 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}

.settings {
  display: flex;
  gap: 2rem;
  flex-wrap: wrap;
}

.setting-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.setting-group label {
  font-weight: 600;
  color: #333;
  font-size: 0.9rem;
}

.setting-select {
  padding: 0.5rem 1rem;
  border: 2px solid #e2e8f0;
  border-radius: 8px;
  background: white;
  font-size: 1rem;
  min-width: 100px;
  cursor: pointer;
  transition: border-color 0.3s ease;
}

.setting-select:focus {
  outline: none;
  border-color: #667eea;
}

.format-toggle {
  display: flex;
  gap: 0.5rem;
}

.format-button {
  padding: 0.5rem 1rem;
  border: 2px solid #e2e8f0;
  background: white;
  border-radius: 8px;
  cursor: pointer;
  font-size: 0.9rem;
  transition: all 0.3s ease;
}

.format-button:hover {
  border-color: #667eea;
}

.format-button.active {
  background-color: #667eea;
  color: white;
  border-color: #667eea;
}

.generate-button {
  padding: 0.75rem 1.5rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.generate-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 12px rgba(102, 126, 234, 0.3);
}

.notification {
  position: fixed;
  top: 20px;
  right: 20px;
  background: #10b981;
  color: white;
  padding: 1rem 1.5rem;
  border-radius: 8px;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  animation: slideIn 0.3s ease;
  z-index: 1000;
  box-shadow: 0 4px 12px rgba(16, 185, 129, 0.3);
}

.notification-icon {
  font-weight: bold;
  font-size: 1.2rem;
}

@keyframes slideIn {
  from {
    transform: translateX(100%);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

.empty-state {
  text-align: center;
  padding: 3rem;
  color: #666;
  background: white;
  border-radius: 10px;
  margin-top: 2rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.empty-state p {
  font-size: 1.2rem;
}

.app-footer {
  background-color: #333;
  color: white;
  text-align: center;
  padding: 1rem;
  margin-top: auto;
}

@media (max-width: 768px) {
  .controls {
    flex-direction: column;
    align-items: stretch;
  }
  
  .settings {
    flex-direction: column;
    gap: 1rem;
  }
  
  .generate-button {
    width: 100%;
  }
  
  .app-header h1 {
    font-size: 2rem;
  }
  
  .notification {
    left: 20px;
    right: 20px;
  }
}
</style>