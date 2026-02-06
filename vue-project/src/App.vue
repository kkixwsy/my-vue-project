<script>
export default {
  name: 'App',
  data() {
    // Получаем текущую дату
    const today = new Date();
    const currentDay = today.getDate();
    const currentMonth = today.getMonth() + 1;
    const currentYear = today.getFullYear();
    
    return {
      // ... существующие данные остаются без изменений ...
      styles: {
        hidden: true
      },
      showStatus: 'скрыта',
      isValid: true,
      inputDisabled: true,
      contactInfoDisabled: true,
      contactInfo: '',
      bagQuantity: 1,
      checked: true,
      selectedFeatures: [],
      availableFeatures: [
        // ... массив features ...
      ],
      textareaText: '',
      wordsList: [],
      selectedLanguage: '',
      selectedCountry: '',
      // ... остальные данные ...
      
      // НОВЫЕ ДАННЫЕ ДЛЯ МОДИФИКАТОРОВ КЛАВИШ
      searchQuery: '',
      searchResults: [],
      ctrlClickText: '',
      mouseButtonText: '',
      selectedColor: '',
      bagMaterials: [
        { id: 'togo', name: 'Кожа Togo', color: 'Коричневый' },
        { id: 'clemence', name: 'Кожа Clemence', color: 'Бежевый' },
        { id: 'epsom', name: 'Кожа Epsom', color: 'Черный' },
        { id: 'swift', name: 'Кожа Swift', color: 'Бордовый' },
        { id: 'chevre', name: 'Кожа Chèvre', color: 'Синий' }
      ],
      shortcutsUsed: [],
      isShiftPressed: false,
      specialFeatures: [],
      specialFeaturesList: [
        'Ручная строчка',
        'Эксклюзивная фурнитура',
        'Индивидуальное клеймо',
        'Шелковая подкладка',
        'Дополнительный ремень',
        'Сменные замки',
        'Защитный чехол',
        'Сертификат подлинности'
      ]
    }
  },
  methods: {
    // ... существующие методы остаются без изменений ...
    toggleItem: function() {
      this.styles.hidden = !this.styles.hidden;
      this.showStatus = this.styles.hidden ? 'скрыта' : 'показана';
    },
    
    toggleInputDisabled: function() {
      this.inputDisabled = !this.inputDisabled;
    },
    
    increaseQuantity: function() {
      if (!this.inputDisabled && this.bagQuantity < 10) {
        this.bagQuantity++;
      }
    },
    
    decreaseQuantity: function() {
      if (!this.inputDisabled && this.bagQuantity > 1) {
        this.bagQuantity--;
      }
    },
    
    resetQuantity: function() {
      this.bagQuantity = 1;
    },
    
    submitContactRequest: function() {
      if (!this.contactInfoDisabled && this.contactInfo.trim() !== '') {
        alert(`Ваш запрос на консультацию отправлен!\nКонтакты: ${this.contactInfo}\n\nМы свяжемся с вами в ближайшее время для обсуждения доступности сумок Birkin.`);
        this.contactInfo = '';
      }
    },
    
    // НОВЫЕ МЕТОДЫ ДЛЯ МОДИФИКАТОРОВ КЛАВИШ
    
    // Задание 1: Поиск материалов по нажатию Enter
    handleSearch: function(event) {
      // Вызывается только при нажатии Enter
      if (this.searchQuery.trim()) {
        const query = this.searchQuery.toLowerCase();
        this.searchResults = this.bagMaterials.filter(material => 
          material.name.toLowerCase().includes(query) || 
          material.color.toLowerCase().includes(query)
        );
        
        if (this.searchResults.length === 0) {
          this.searchResults = [{ id: 'no-results', name: 'Материалы не найдены', color: 'Попробуйте другой запрос' }];
        }
        
        // Добавляем в историю использованных сочетаний
        this.addShortcut('Enter', 'Поиск материалов');
      } else {
        this.searchResults = [];
      }
    },
    
    clearSearch: function() {
      this.searchQuery = '';
      this.searchResults = [];
      this.addShortcut('Esc', 'Очистка поиска');
    },
    
    // Задание 2: Ctrl + клик для получения информации
    handleCtrlClick: function(event) {
      // Вызывается только при клике с зажатой клавишей Ctrl
      const features = [
        'Сумка изготавливается одним мастером от начала до конца',
        'На создание одной сумки уходит 18-25 часов работы',
        'Используются только натуральные материалы высшего качества',
        'Каждая сумка имеет уникальный серийный номер',
        'Ожидание в листе может достигать 6 лет'
      ];
      
      const randomFeature = features[Math.floor(Math.random() * features.length)];
      this.ctrlClickText = `💎 Эксклюзивная информация: ${randomFeature}`;
      
      this.addShortcut('Ctrl+Click', 'Показать эксклюзивную информацию');
    },
    
    handleRightClick: function(event) {
      event.preventDefault();
      this.ctrlClickText = 'Для получения эксклюзивной информации нажмите с зажатой клавишей Ctrl';
      this.addShortcut('Right Click', 'Показать подсказку');
    },
    
    // Задание 3: Определение кнопки мыши
    handleMouseClick: function(event) {
      let buttonText = '';
      
      if (event.button === 0) {
        buttonText = '🖱️ Левая кнопка: Добавлено в избранное';
        this.addShortcut('Left Click', 'Добавить в избранное');
      } else if (event.button === 1) {
        buttonText = '🖱️ Средняя кнопка: Показать подробности';
        this.addShortcut('Middle Click', 'Показать подробности');
      } else if (event.button === 2) {
        buttonText = '🖱️ Правая кнопка: Открыть меню настроек';
        this.addShortcut('Right Click', 'Открыть меню');
      }
      
      this.mouseButtonText = buttonText;
      
      // Для правой кнопки предотвращаем контекстное меню
      if (event.button === 2) {
        event.preventDefault();
      }
    },
    
    handleColorSelect: function(event) {
      this.selectedColor = event.target.value;
      this.addShortcut('Click', 'Выбор цвета');
    },
    
    // Вспомогательные методы
    addShortcut: function(shortcut, action) {
      const timestamp = new Date().toLocaleTimeString();
      this.shortcutsUsed.unshift({
        shortcut: shortcut,
        action: action,
        time: timestamp
      });
      
      // Ограничиваем историю 10 записями
      if (this.shortcutsUsed.length > 10) {
        this.shortcutsUsed = this.shortcutsUsed.slice(0, 10);
      }
    },
    
    // Обработка клавиши Shift
    handleKeyDown: function(event) {
      if (event.key === 'Shift') {
        this.isShiftPressed = true;
      }
      
      // Shift + S - быстрый поиск
      if (event.shiftKey && event.key === 'S') {
        event.preventDefault();
        document.getElementById('searchInput')?.focus();
        this.addShortcut('Shift+S', 'Быстрый поиск');
      }
      
      // Shift + A - добавить все особенности
      if (event.shiftKey && event.key === 'A') {
        event.preventDefault();
        this.specialFeatures = [...this.specialFeaturesList];
        this.addShortcut('Shift+A', 'Добавить все особенности');
      }
      
      // Shift + C - очистить особенности
      if (event.shiftKey && event.key === 'C') {
        event.preventDefault();
        this.specialFeatures = [];
        this.addShortcut('Shift+C', 'Очистить особенности');
      }
    },
    
    handleKeyUp: function(event) {
      if (event.key === 'Shift') {
        this.isShiftPressed = false;
      }
    },
    
    handleFeatureToggle: function(feature, event) {
      if (event.shiftKey) {
        // При зажатом Shift добавляем/удаляем все особенности
        if (this.specialFeatures.includes(feature)) {
          this.specialFeatures = [];
        } else {
          this.specialFeatures = [...this.specialFeaturesList];
        }
        this.addShortcut('Shift+Click', 'Переключить все особенности');
      } else if (event.ctrlKey) {
        // При зажатом Ctrl добавляем только эту особенность
        if (!this.specialFeatures.includes(feature)) {
          this.specialFeatures.push(feature);
        }
        this.addShortcut('Ctrl+Click', 'Добавить особенность');
      } else {
        // Обычный клик - переключаем одну особенность
        const index = this.specialFeatures.indexOf(feature);
        if (index > -1) {
          this.specialFeatures.splice(index, 1);
        } else {
          this.specialFeatures.push(feature);
        }
        this.addShortcut('Click', 'Переключить особенность');
      }
    },
    
    // ... остальные существующие методы ...
  },
  computed: {
    // ... существующие computed свойства ...
    
    // Новые computed свойства для модификаторов клавиш
    searchStatus: function() {
      if (!this.searchQuery) {
        return 'Введите текст для поиска материалов';
      }
      if (this.searchResults.length === 0) {
        return 'Результаты не найдены';
      }
      return `Найдено материалов: ${this.searchResults.length}`;
    },
    
    selectedColorInfo: function() {
      if (!this.selectedColor) {
        return { name: 'Не выбран', description: 'Выберите цвет материала' };
      }
      
      const material = this.bagMaterials.find(m => m.id === this.selectedColor);
      if (material) {
        return {
          name: material.name,
          description: `Эксклюзивная кожа цвета "${material.color}". Идеально подходит для сумок Birkin.`
        };
      }
      return { name: 'Неизвестный материал', description: '' };
    },
    
    featuresCount: function() {
      return this.specialFeatures.length;
    },
    
    shiftStatus: function() {
      return this.isShiftPressed ? 'Нажата' : 'Отпущена';
    },
    
    keyboardHint: function() {
      return this.isShiftPressed 
        ? '💡 Подсказка: Используйте сочетания клавиш Shift+S (поиск), Shift+A (добавить всё), Shift+C (очистить)'
        : '💡 Удерживайте Shift для быстрых сочетаний клавиш';
    }
  },
  mounted() {
    // Добавляем обработчики клавиш для всего документа
    window.addEventListener('keydown', this.handleKeyDown);
    window.addEventListener('keyup', this.handleKeyUp);
  },
  beforeUnmount() {
    // Удаляем обработчики при уничтожении компонента
    window.removeEventListener('keydown', this.handleKeyDown);
    window.removeEventListener('keyup', this.handleKeyUp);
  }
}
</script>

<template>
  <div class="birkin-container">
    <h1>Сумка Birkin от Hermès</h1>
    
    <!-- Существующие секции -->
    <div class="disabled-section">
      <!-- ... существующие задания по блокировке ... -->
    </div>
    
    <!-- НОВАЯ СЕКЦИЯ: МОДИФИКАТОРЫ КЛАВИШ -->
    <div class="key-modifiers-section">
      <h2>Модификаторы клавиш в Vue</h2>
      <p class="section-description">
        Изучите работу модификаторов клавиш на примере конфигуратора сумки Birkin.
      </p>
      
      <!-- Индикатор состояния Shift -->
      <div class="shift-indicator" :class="{ 'shift-active': isShiftPressed }">
        <p>Состояние клавиши Shift: <strong>{{ shiftStatus }}</strong></p>
        <p class="keyboard-hint">{{ keyboardHint }}</p>
      </div>
      
      <!-- Задание 1: Поиск по нажатию Enter -->
      <div class="key-modifier-task">
        <h3>Задание 1: Поиск материалов по нажатию Enter</h3>
        
        <div class="task-description">
          <p>Введите название материала или цвет для поиска в коллекции Hermès.</p>
          <p>Для выполнения поиска нажмите клавишу <kbd>Enter</kbd>.</p>
          <p>Для очистки результатов нажмите клавишу <kbd>Esc</kbd> или используйте кнопку "Очистить".</p>
        </div>
        
        <div class="search-controls">
          <div class="search-input-group">
            <label class="search-label">
              <span class="label-text">Поиск материалов Birkin:</span>
              <input 
                type="text" 
                v-model="searchQuery"
                @keyup.enter="handleSearch"
                @keyup.esc="clearSearch"
                placeholder="Введите материал или цвет..."
                class="search-input"
                id="searchInput"
              >
            </label>
            
            <div class="search-buttons">
              <button 
                @click="handleSearch"
                class="search-btn"
                :disabled="!searchQuery.trim()"
              >
                Найти (Enter)
              </button>
              <button 
                @click="clearSearch"
                class="clear-btn"
              >
                Очистить (Esc)
              </button>
            </div>
          </div>
          
          <div class="search-status">
            <p>{{ searchStatus }}</p>
            <p>Используйте <kbd>Shift + S</kbd> для быстрого перехода к поиску</p>
          </div>
        </div>
        
        <!-- Результаты поиска -->
        <div v-if="searchResults.length > 0" class="search-results">
          <h4>Найденные материалы:</h4>
          <div class="results-grid">
            <div 
              v-for="material in searchResults" 
              :key="material.id"
              class="material-card"
              :class="{ 'no-results': material.id === 'no-results' }"
            >
              <h5>{{ material.name }}</h5>
              <p>Цвет: {{ material.color }}</p>
              <p v-if="material.id !== 'no-results'">Эксклюзивный материал для сумок Birkin</p>
            </div>
          </div>
        </div>
        
        <div class="explanation">
          <h4>Как это работает:</h4>
          <p>Модификатор <code>@keyup.enter</code> вызывает метод только при нажатии клавиши Enter.</p>
          <p>Модификатор <code>@keyup.esc</code> реагирует на клавишу Escape.</p>
          <p>Привязка <code>v-model="searchQuery"</code> обеспечивает реактивность ввода.</p>
        </div>
      </div>
      
      <!-- Задание 2: Ctrl + клик -->
      <div class="key-modifier-task">
        <h3>Задание 2: Эксклюзивная информация по Ctrl + клик</h3>
        
        <div class="task-description">
          <p>Нажмите на ссылку с зажатой клавишей <kbd>Ctrl</kbd>, чтобы получить эксклюзивную информацию.</p>
          <p>Попробуйте нажать правой кнопкой мыши для получения подсказки.</p>
        </div>
        
        <div class="ctrl-click-demo">
          <div class="clickable-area">
            <a 
              href="#" 
              @click.ctrl="handleCtrlClick"
              @contextmenu="handleRightClick"
              class="exclusive-link"
            >
              ✨ Получить эксклюзивную информацию о сумках Birkin
              <span class="hint">(Ctrl + клик или правая кнопка мыши)</span>
            </a>
          </div>
          
          <div class="result-display">
            <div v-if="ctrlClickText" class="ctrl-result">
              <p>{{ ctrlClickText }}</p>
              <p class="timestamp">Информация получена с использованием модификатора <code>.ctrl</code></p>
            </div>
            <div v-else class="no-result">
              <p>Информация еще не получена. Нажмите на ссылку с зажатой клавишей Ctrl.</p>
            </div>
          </div>
        </div>
        
        <div class="explanation">
          <h4>Как это работает:</h4>
          <p>Модификатор <code>@click.ctrl</code> вызывает обработчик только если клик был сделан с зажатой клавишей Ctrl.</p>
          <p>Событие <code>@contextmenu</code> обрабатывает клик правой кнопкой мыши.</p>
          <p>Метод <code>event.preventDefault()</code> предотвращает появление контекстного меню браузера.</p>
        </div>
      </div>
      
      <!-- Задание 3: Определение кнопки мыши -->
      <div class="key-modifier-task">
        <h3>Задание 3: Выбор цвета с определением кнопки мыши</h3>
        
        <div class="task-description">
          <p>Кликните на цвет материала разными кнопками мыши для выполнения разных действий.</p>
          <p>Попробуйте также использовать клавиши-модификаторы (Shift, Ctrl) при клике.</p>
        </div>
        
        <div class="mouse-buttons-demo">
          <div class="color-selector">
            <h4>Выберите цвет материала:</h4>
            <div class="color-options">
              <div 
                v-for="material in bagMaterials" 
                :key="material.id"
                @click="handleColorSelect"
                @mousedown="handleMouseClick"
                :data-value="material.id"
                class="color-option"
                :style="{ backgroundColor: getColorCode(material.color) }"
                :title="`${material.name} (${material.color})`"
              >
                <span class="color-name">{{ material.color }}</span>
                <span class="material-name">{{ material.name }}</span>
              </div>
            </div>
            
            <div class="selected-color-info">
              <h4>Выбранный материал:</h4>
              <div v-if="selectedColor" class="color-details">
                <p><strong>Название:</strong> {{ selectedColorInfo.name }}</p>
                <p><strong>Описание:</strong> {{ selectedColorInfo.description }}</p>
              </div>
              <p v-else>Выберите цвет материала кликом мыши</p>
            </div>
          </div>
          
          <div class="mouse-result">
            <h4>Результат клика мыши:</h4>
            <div v-if="mouseButtonText" class="button-result">
              <p>{{ mouseButtonText }}</p>
              <p class="instruction">
                Левая кнопка: добавить в избранное<br>
                Средняя кнопка: показать подробности<br>
                Правая кнопка: открыть меню
              </p>
            </div>
            <div v-else class="no-button-result">
              <p>Кликните на любой цвет разными кнопками мыши</p>
            </div>
          </div>
        </div>
        
        <!-- Дополнительная демонстрация с модификаторами -->
        <div class="modifiers-demo">
          <h4>Дополнительно: Выбор особенностей с модификаторами</h4>
          <p>Кликните на особенности с разными модификаторами:</p>
          <ul class="features-modifiers-list">
            <li 
              v-for="feature in specialFeaturesList" 
              :key="feature"
              @click="handleFeatureToggle(feature, $event)"
              :class="{ 'feature-selected': specialFeatures.includes(feature) }"
              class="feature-item"
            >
              {{ feature }}
              <span class="modifier-hint">
                (клик: переключить, Ctrl+клик: добавить, Shift+клик: все)
              </span>
            </li>
          </ul>
          
          <div class="features-summary">
            <p>Выбрано особенностей: <strong>{{ featuresCount }}</strong> из {{ specialFeaturesList.length }}</p>
            <p>Используйте <kbd>Shift + A</kbd> для добавления всех особенностей</p>
            <p>Используйте <kbd>Shift + C</kbd> для очистки выбора</p>
          </div>
        </div>
        
        <div class="explanation">
          <h4>Как это работает:</h4>
          <p>Событие <code>@mousedown</code> определяет какая кнопка мыши была нажата.</p>
          <p>Свойство <code>event.button</code> содержит код кнопки мыши (0 - левая, 1 - средняя, 2 - правая).</p>
          <p>Можно комбинировать модификаторы: <code>@click.shift.ctrl</code> или проверять в методе через <code>event.shiftKey</code> и <code>event.ctrlKey</code>.</p>
        </div>
      </div>
      
      <!-- История использованных сочетаний клавиш -->
      <div class="shortcuts-history">
        <h3>История использованных сочетаний клавиш</h3>
        <div v-if="shortcutsUsed.length > 0" class="history-list">
          <div 
            v-for="(item, index) in shortcutsUsed" 
            :key="index"
            class="history-item"
          >
            <span class="shortcut">{{ item.shortcut }}</span>
            <span class="action">{{ item.action }}</span>
            <span class="time">{{ item.time }}</span>
          </div>
        </div>
        <div v-else class="no-history">
          <p>Сочетания клавиш еще не использовались</p>
        </div>
        <button @click="shortcutsUsed = []" class="clear-history-btn">
          Очистить историю
        </button>
      </div>
    </div>
    
    <!-- Остальные существующие секции -->
    <!-- ... -->
  </div>
</template>

<style>
/* Стили для новой секции модификаторов клавиш */
.key-modifiers-section {
  margin-top: 40px;
  padding: 25px;
  background-color: #fffefb;
  border-radius: 12px;
  border: 1px solid #e8d4b2;
  border-left: 4px solid #2196f3;
}

.section-description {
  text-align: center;
  font-style: italic;
  color: #5d4037;
  margin-bottom: 30px;
  padding: 15px !important;
  background-color: #e3f2fd !important;
  border-left: 4px solid #2196f3 !important;
}

.shift-indicator {
  padding: 15px 25px;
  margin-bottom: 25px;
  background-color: #f0f9eb;
  border-radius: 8px;
  border: 2px solid #c2e7b0;
  transition: all 0.3s;
}

.shift-active {
  background-color: #fff3cd !important;
  border-color: #ffc107 !important;
  animation: pulse 1.5s infinite;
}

@keyframes pulse {
  0% { box-shadow: 0 0 0 0 rgba(255, 193, 7, 0.4); }
  70% { box-shadow: 0 0 0 10px rgba(255, 193, 7, 0); }
  100% { box-shadow: 0 0 0 0 rgba(255, 193, 7, 0); }
}

.keyboard-hint {
  margin-top: 10px !important;
  padding: 10px !important;
  background-color: rgba(255, 255, 255, 0.8) !important;
  border-radius: 6px;
  font-size: 14px !important;
  color: #5d4037 !important;
}

.key-modifier-task {
  margin: 30px 0;
  padding: 25px;
  background-color: #f9f7f3;
  border-radius: 10px;
  border-left: 4px solid #8b7355;
}

.key-modifier-task h3 {
  color: #2196f3;
  margin-top: 0;
}

.task-description {
  margin-bottom: 25px;
}

.task-description p {
  padding: 10px 15px;
  margin: 5px 0;
  background-color: white;
  border-radius: 6px;
  border: 1px solid #e8d4b2;
  color: #5d4037 !important;
}

kbd {
  background-color: #f5f5f5;
  border: 1px solid #ccc;
  border-radius: 3px;
  box-shadow: 0 1px 0 rgba(0,0,0,0.2);
  color: #333;
  display: inline-block;
  font-size: 0.85em;
  font-weight: 700;
  line-height: 1;
  padding: 2px 6px;
  white-space: nowrap;
  margin: 0 3px;
}

/* Стили для задания 1: Поиск */
.search-controls {
  margin: 25px 0;
  padding: 25px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
}

.search-input-group {
  margin-bottom: 20px;
}

.search-label {
  display: flex;
  flex-direction: column;
  margin-bottom: 20px;
}

.search-input {
  padding: 14px 16px;
  border: 2px solid #d4c5a8;
  border-radius: 8px;
  font-size: 18px;
  font-family: 'Arial', sans-serif;
  background-color: white;
  color: #5d4037;
  width: 100%;
  transition: all 0.3s;
}

.search-input:focus {
  outline: none;
  border-color: #2196f3;
  box-shadow: 0 0 0 3px rgba(33, 150, 243, 0.1);
}

.search-buttons {
  display: flex;
  gap: 15px;
  margin-top: 20px;
}

.search-btn, .clear-btn {
  padding: 12px 24px;
  border-radius: 8px;
  border: none;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s;
}

.search-btn {
  background-color: #2196f3;
  color: white;
}

.search-btn:hover:not(:disabled) {
  background-color: #0d8bf2;
  transform: translateY(-2px);
}

.search-btn:disabled {
  background-color: #ddd;
  cursor: not-allowed;
  opacity: 0.6;
}

.clear-btn {
  background-color: #f5f5f5;
  color: #5d4037;
  border: 1px solid #ddd;
}

.clear-btn:hover {
  background-color: #e0e0e0;
  transform: translateY(-2px);
}

.search-status {
  padding: 15px;
  background-color: #e3f2fd;
  border-radius: 6px;
  border-left: 4px solid #2196f3;
}

.search-status p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  color: #0d47a1 !important;
}

.search-results {
  margin-top: 25px;
}

.results-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.material-card {
  padding: 20px;
  background-color: white;
  border-radius: 8px;
  border: 2px solid #e8d4b2;
  transition: all 0.3s;
}

.material-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
  border-color: #a0522d;
}

.material-card h5 {
  margin-top: 0;
  color: #8b7355;
  font-size: 16px;
}

.material-card p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  font-size: 14px !important;
  color: #5d4037 !important;
}

.no-results {
  grid-column: 1 / -1;
  text-align: center;
  background-color: #fff3cd !important;
  border-color: #ffc107 !important;
}

/* Стили для задания 2: Ctrl + клик */
.ctrl-click-demo {
  margin: 25px 0;
}

.clickable-area {
  margin-bottom: 25px;
}

.exclusive-link {
  display: inline-block;
  padding: 20px 30px;
  background: linear-gradient(135deg, #8b7355, #a0522d);
  color: white;
  text-decoration: none;
  border-radius: 10px;
  font-size: 18px;
  font-weight: 500;
  transition: all 0.3s;
  text-align: center;
  box-shadow: 0 4px 15px rgba(139, 115, 85, 0.3);
}

.exclusive-link:hover {
  transform: translateY(-3px);
  box-shadow: 0 6px 20px rgba(139, 115, 85, 0.4);
  background: linear-gradient(135deg, #a0522d, #8b7355);
}

.hint {
  display: block;
  font-size: 14px;
  margin-top: 10px;
  opacity: 0.9;
  font-style: italic;
}

.result-display {
  min-height: 120px;
}

.ctrl-result {
  padding: 25px;
  background-color: #f0f9eb;
  border-radius: 8px;
  border-left: 4px solid #67c23a;
  animation: fadeIn 0.5s;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.ctrl-result p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  color: #3c763d !important;
}

.timestamp {
  font-size: 14px !important;
  color: #8b7355 !important;
  font-style: italic;
  margin-top: 10px !important;
}

.no-result {
  padding: 30px;
  background-color: #f5f5f5;
  border-radius: 8px;
  text-align: center;
  border: 2px dashed #ddd;
}

.no-result p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  color: #999 !important;
  font-style: italic;
}

/* Стили для задания 3: Кнопки мыши */
.mouse-buttons-demo {
  margin: 25px 0;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
}

@media (max-width: 768px) {
  .mouse-buttons-demo {
    grid-template-columns: 1fr;
  }
}

.color-selector, .mouse-result {
  padding: 25px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
}

.color-options {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
  gap: 15px;
  margin: 20px 0;
}

.color-option {
  height: 120px;
  border-radius: 8px;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  padding: 10px;
  cursor: pointer;
  transition: all 0.3s;
  border: 3px solid transparent;
  position: relative;
  overflow: hidden;
}

.color-option:hover {
  transform: scale(1.05);
  border-color: #a0522d;
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
}

.color-option:active {
  transform: scale(0.98);
}

.color-name {
  font-weight: bold;
  color: white;
  text-shadow: 1px 1px 2px rgba(0,0,0,0.5);
  font-size: 14px;
}

.material-name {
  font-size: 12px;
  color: rgba(255,255,255,0.9);
  margin-top: 5px;
}

.selected-color-info {
  margin-top: 25px;
  padding: 20px;
  background-color: #f5f0e6;
  border-radius: 8px;
}

.color-details p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  color: #5d4037 !important;
}

.button-result {
  padding: 20px;
  background-color: #e3f2fd;
  border-radius: 8px;
  border-left: 4px solid #2196f3;
  animation: fadeIn 0.5s;
}

.button-result p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  color: #0d47a1 !important;
}

.instruction {
  font-size: 14px !important;
  color: #5d4037 !important;
  margin-top: 15px !important;
  padding-top: 15px !important;
  border-top: 1px solid #90caf9 !important;
}

.no-button-result {
  padding: 30px;
  background-color: #f5f5f5;
  border-radius: 8px;
  text-align: center;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.no-button-result p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  color: #999 !important;
  font-style: italic;
}

/* Стили для демонстрации модификаторов */
.modifiers-demo {
  margin-top: 30px;
  padding: 25px;
  background-color: #f5f0e6;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
}

.features-modifiers-list {
  list-style: none;
  padding: 0;
  margin: 20px 0;
}

.feature-item {
  padding: 15px 20px;
  margin: 10px 0;
  background-color: white;
  border-radius: 6px;
  border: 2px solid #e8d4b2;
  cursor: pointer;
  transition: all 0.3s;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.feature-item:hover {
  border-color: #2196f3;
  background-color: #e3f2fd;
  transform: translateX(5px);
}

.feature-selected {
  background-color: #f0f9eb !important;
  border-color: #67c23a !important;
}

.modifier-hint {
  font-size: 12px;
  color: #8b7355;
  font-style: italic;
}

.features-summary {
  padding: 20px;
  background-color: white;
  border-radius: 8px;
  margin-top: 20px;
}

.features-summary p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  color: #5d4037 !important;
}

/* История сочетаний клавиш */
.shortcuts-history {
  margin-top: 40px;
  padding: 25px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
}

.history-list {
  margin: 20px 0;
  max-height: 300px;
  overflow-y: auto;
}

.history-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 20px;
  margin: 8px 0;
  background-color: #f9f9f9;
  border-radius: 6px;
  border-left: 4px solid #a0522d;
  transition: all 0.3s;
}

.history-item:hover {
  background-color: #f5f0e6;
  transform: translateX(5px);
}

.shortcut {
  font-weight: bold;
  color: #a0522d;
  font-family: 'Courier New', monospace;
  background-color: #f5f5f5;
  padding: 2px 8px;
  border-radius: 4px;
  border: 1px solid #ddd;
}

.action {
  color: #5d4037;
  flex-grow: 1;
  margin: 0 20px;
}

.time {
  font-size: 12px;
  color: #8b7355;
  font-style: italic;
}

.no-history {
  padding: 30px;
  text-align: center;
  background-color: #f5f5f5;
  border-radius: 8px;
  border: 2px dashed #ddd;
}

.no-history p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  color: #999 !important;
  font-style: italic;
}

.clear-history-btn {
  background-color: #f5f5f5;
  color: #5d4037;
  padding: 10px 20px;
  border: 1px solid #ddd;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.3s;
  margin-top: 15px;
}

.clear-history-btn:hover {
  background-color: #e0e0e0;
  transform: translateY(-2px);
}

/* Вспомогательные методы */
.getColorCode: function(color) {
  const colorMap = {
    'Коричневый': '#8B4513',
    'Бежевый': '#F5F5DC',
    'Черный': '#000000',
    'Бордовый': '#800000',
    'Синий': '#0000FF'
  };
  return colorMap[color] || '#CCCCCC';
}

/* Общие стили для explanation */
.explanation {
  margin-top: 25px;
  padding: 25px;
  background-color: #e3f2fd;
  border-radius: 8px;
  border-left: 4px solid #2196f3;
}

.explanation h4 {
  color: #0d47a1;
  margin-top: 0;
}

.explanation p {
  background-color: white !important;
  padding: 10px 15px !important;
  margin: 8px 0 !important;
  border-radius: 6px;
  font-family: 'Courier New', monospace;
  color: #5d4037 !important;
  border: 1px solid #bbdefb !important;
}
</style>