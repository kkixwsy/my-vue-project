<script>
export default {
  name: 'App',
  data() {
    return {
      styles: {
        hidden: true
      },
      showStatus: 'скрыта',
      isValid: true,
      isDisabled: true,
      // Новые данные для предыдущих заданий
      inputText: '',
      number: 0,
      // Данные для новых заданий
      num1: 0,
      sqrtResult: 0,
      num2: 0,
      sumResult: 0,
      text1: '',
      text2: '',
      fio: '',
      surname: '',
      name: '',
      patronymic: '',
      // Данные для заданий с textarea
      textareaText: '',
      wordsList: [],
      // Данные для задания с checkbox
      checked: true
    }
  },
  methods: {
    toggleItem: function() {
      this.styles.hidden = !this.styles.hidden;
      this.showStatus = this.styles.hidden ? 'скрыта' : 'показана';
    },
    // Задание 1: Квадратный корень
    calculateSqrt: function() {
      this.sqrtResult = Math.sqrt(this.num1);
    },
    // Задание 2: Сумма чисел
    calculateSum: function() {
      this.sumResult = Number(this.num1) + Number(this.num2);
    },
    // Задание 3: Обмен текстом
    swapTexts: function() {
      const temp = this.text1;
      this.text1 = this.text2;
      this.text2 = temp;
    },
    // Задание 4: Разделение ФИО
    splitFIO: function() {
      const parts = this.fio.trim().split(' ');
      if (parts.length >= 1) this.surname = parts[0];
      if (parts.length >= 2) this.name = parts[1];
      if (parts.length >= 3) this.patronymic = parts[2];
    },
    // Задание с textarea: получение массива слов
    getWords: function() {
      this.wordsList = this.textareaText.trim().split(/\s+/).filter(word => word.length > 0);
    }
  }
}
</script>

<template>
  <div class="birkin-container">
    <h1>Сумка Birkin от Hermès</h1>
    
    <p :class="{luxury: true, basic: false}">
      Birkin - это роскошный аксессуар, созданный для ценителей изысканного стиля.
    </p>
    
    <p :class="{valid: isValid, disabled: isDisabled}">
      Сумка Birkin: валидный объект коллекционирования с ограниченной доступностью.
    </p>
    
    <p :style="{fontWeight: 'bold', fontStyle: 'italic'}">
      Эксклюзивная коллекция сумок Birkin доступна только избранным клиентам.
    </p>
    
    <!-- Задание с checkbox -->
    <div class="checkbox-section">
      <h2>Управление отображением информации</h2>
      
      <div class="checkbox-task">
        <h3>Задание: Управление видимостью</h3>
        
        <div class="checkbox-control">
          <label class="checkbox-label">
            <input type="checkbox" v-model="checked">
            Показать эксклюзивную информацию о Birkin
          </label>
          
          <div class="checkbox-status">
            <p>Статус: {{ checked ? 'Информация будет показана' : 'Информация будет скрыта' }}</p>
            <p>Значение checkbox: {{ checked }}</p>
          </div>
        </div>
        
        <!-- Элемент, который показывается/скрывается в зависимости от состояния checkbox -->
        <div v-if="checked" class="exclusive-info">
          <h4>Эксклюзивная информация:</h4>
          <p>Каждая сумка Birkin изготавливается вручную одним мастером, что занимает от 18 до 25 часов работы.</p>
          <p>Используются только самые качественные материалы: крокодиловая кожа, страусовая кожа, телячья кожа.</p>
          <p>Ожидание в листе может составлять от 6 месяцев до 6 лет в зависимости от модели.</p>
        </div>
        
        <p v-else class="hidden-message">
          Информация скрыта. Отметьте checkbox, чтобы увидеть эксклюзивные детали о сумке Birkin.
        </p>
      </div>
    </div>
    
    <p :class="styles">
      Эксклюзивная информация о коллекционных сумках Birkin
    </p>
    
    <button @click="toggleItem" class="toggle-btn">
      {{ styles.hidden ? 'Показать' : 'Скрыть' }} информацию
    </button>
    
    <p class="status">Статус: {{ showStatus }}</p>
    
    <!-- Раздел с заданиями по textarea -->
    <div class="textarea-section">
      <h2>Описание коллекции Birkin</h2>
      
      <div class="textarea-task">
        <h3>Задание 1: Редактор описания</h3>
        <p>Введите подробное описание сумки Birkin:</p>
        <textarea v-model="textareaText" placeholder="Опишите особенности, материалы и историю сумки..."></textarea>
        <p class="output">Ваше описание: {{ textareaText }}</p>
      </div>
    </div>
  </div>
</template>

<style>
.birkin-container {
  max-width: 900px;
  margin: 40px auto;
  padding: 30px;
  background-color: #faf8f5;
  border-radius: 15px;
  box-shadow: 0 5px 20px rgba(139, 115, 85, 0.1);
}

h1, h2, h3, h4 {
  color: #8b7355;
  font-family: 'Georgia', serif;
  margin-bottom: 20px;
}

h1 {
  text-align: center;
  font-size: 32px;
  margin-bottom: 30px;
}

h2 {
  margin-top: 40px;
  padding-bottom: 10px;
  border-bottom: 2px solid #e8d4b2;
}

h3 {
  color: #a0522d;
  font-size: 20px;
  margin-top: 0;
}

h4 {
  color: #8b7355;
  font-size: 18px;
  margin-top: 20px;
}

p {
  padding: 20px;
  margin: 15px 0;
  border-radius: 8px;
  background-color: white;
  font-family: 'Arial', sans-serif;
  line-height: 1.6;
  color: #5d4037;
  box-shadow: 0 2px 8px rgba(139, 115, 85, 0.08);
  border: 1px solid #e8d4b2;
}

.luxury {
  background-color: #f5f0e6 !important;
  border-left: 4px solid #a0522d !important;
  color: #5d4037 !important;
}

.valid {
  background-color: #f0f9eb !important;
  border-left: 4px solid #67c23a !important;
  color: #3c763d !important;
}

.disabled {
  background-color: #fef0f0 !important;
  border-left: 4px solid #f56c6c !important;
  color: #a94442 !important;
  opacity: 0.8;
}

.hidden {
  display: none !important;
}

.toggle-btn {
  background-color: #a0522d;
  color: white;
  padding: 12px 25px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 16px;
  font-weight: 500;
  transition: background-color 0.3s;
  display: block;
  width: 200px;
  margin: 20px auto;
}

.toggle-btn:hover {
  background-color: #8b4513;
}

.status {
  background-color: #fffaf0 !important;
  text-align: center;
  font-weight: 500;
  color: #8b7355;
  border: 1px solid #e8d4b2 !important;
}

/* Стили для раздела с checkbox */
.checkbox-section {
  margin-top: 40px;
  padding: 25px;
  background-color: #fffefb;
  border-radius: 12px;
  border: 1px solid #e8d4b2;
}

.checkbox-task {
  margin: 20px 0;
  padding: 20px;
  background-color: #f9f7f3;
  border-radius: 10px;
  border-left: 4px solid #8b7355;
}

.checkbox-control {
  padding: 20px;
  background-color: white;
  border-radius: 8px;
  margin-bottom: 20px;
}

.checkbox-label {
  display: flex;
  align-items: center;
  font-size: 18px;
  font-weight: 500;
  color: #5d4037;
  cursor: pointer;
}

.checkbox-label input[type="checkbox"] {
  width: 20px;
  height: 20px;
  margin-right: 15px;
  cursor: pointer;
  accent-color: #a0522d;
}

.checkbox-status p {
  padding: 15px;
  margin: 10px 0;
  background-color: #f0f9eb;
  border-left: 4px solid #67c23a;
  color: #3c763d;
  font-family: 'Courier New', monospace;
}

.exclusive-info {
  margin-top: 20px;
  padding: 25px;
  background-color: #f5f0e6;
  border-radius: 10px;
  border-left: 4px solid #a0522d;
}

.exclusive-info p {
  background-color: rgba(255, 255, 255, 0.8);
  margin: 10px 0;
}

.hidden-message {
  background-color: #fff3cd !important;
  border-left: 4px solid #ffc107 !important;
  color: #856404 !important;
  font-style: italic;
  text-align: center;
}

/* Стили для раздела с textarea */
.textarea-section {
  margin-top: 40px;
  padding: 25px;
  background-color: #fffefb;
  border-radius: 12px;
  border: 1px solid #e8d4b2;
}

.textarea-task {
  margin: 20px 0;
  padding: 20px;
  background-color: #f9f7f3;
  border-radius: 10px;
  border-left: 4px solid #8b7355;
}

.textarea-task p {
  padding: 10px;
  margin: 10px 0;
  background-color: #fffefb;
}

textarea {
  width: 100%;
  min-height: 120px;
  padding: 12px 15px;
  margin: 10px 0;
  border: 1px solid #d4c5a8;
  border-radius: 6px;
  font-size: 16px;
  font-family: 'Arial', sans-serif;
  background-color: white;
  color: #5d4037;
  box-sizing: border-box;
  resize: vertical;
}

textarea:focus {
  outline: none;
  border-color: #a0522d;
  box-shadow: 0 0 0 2px rgba(160, 82, 45, 0.1);
}

.output {
  background-color: #f0f9eb !important;
  border-left: 4px solid #67c23a !important;
  color: #3c763d !important;
  font-family: 'Courier New', monospace;
  margin-top: 15px !important;
  padding: 15px !important;
}
</style>