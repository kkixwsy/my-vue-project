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
      // Новые данные для заданий
      inputText: '',
      number: 0
    }
  },
  methods: {
    toggleItem: function() {
      this.styles.hidden = !this.styles.hidden;
      this.showStatus = this.styles.hidden ? 'скрыта' : 'показана';
    }
  }
}
</script>

<template>
  <div class="birkin-container">
    <h1>Сумка Birkin от Hermès</h1>
    
    <!-- Инлайн объект с CSS классами -->
    <p :class="{luxury: true, basic: false}">
      Birkin - это роскошный аксессуар, созданный для ценителей изысканного стиля.
    </p>
    
    <!-- Задание: CSS классы через data -->
    <p :class="{valid: isValid, disabled: isDisabled}">
      Сумка Birkin: валидный объект коллекционирования с ограниченной доступностью.
    </p>
    
    <!-- Задание: Стилизация через атрибут style -->
    <p :style="{fontWeight: 'bold', fontStyle: 'italic'}">
      Эксклюзивная коллекция сумок Birkin доступна только избранным клиентам.
    </p>
    
    <!-- Элемент со скрытием -->
    <p :class="styles">
      Эксклюзивная информация о коллекционных сумках Birkin
    </p>
    
    <!-- Кнопка для тогглинга -->
    <button @click="toggleItem" class="toggle-btn">
      {{ styles.hidden ? 'Показать' : 'Скрыть' }} информацию
    </button>
    
    <p class="status">Статус: {{ showStatus }}</p>
    
    <p>Легендарная сумка была создана в 1984 году и мгновенно стала иконой моды.</p>
    <p>Каждая Birkin изготавливается вручную одним мастером, что делает ее уникальной.</p>
    
    <!-- Раздел с заданиями по двусторонней привязке -->
    <div class="binding-section">
      <h2>Обратная связь о сумке Birkin</h2>
      
      <!-- Задание 1: Инпут с выводом текста -->
      <div class="input-group">
        <label>Введите ваш отзыв:</label>
        <input v-model="inputText" placeholder="Напишите ваш отзыв о Birkin">
        <p class="output">Ваш отзыв: {{ inputText }}</p>
      </div>
      
      <!-- Задание 2: Текст в верхнем регистре -->
      <div class="input-group">
        <label>Введите отзыв (выводится заглавными):</label>
        <input v-model="inputText" placeholder="Отзыв будет в ВЕРХНЕМ РЕГИСТРЕ">
        <p class="output uppercase">Отзыв заглавными: {{ inputText.toUpperCase() }}</p>
      </div>
      
      <!-- Задание 3: Квадрат числа -->
      <div class="input-group">
        <label>Введите количество сумок Birkin в коллекции:</label>
        <input v-model.number="number" type="number" placeholder="Введите число" min="0">
        <p class="output">Квадрат количества: {{ number * number }}</p>
      </div>
    </div>
  </div>
</template>

<style>
.birkin-container {
  max-width: 800px;
  margin: 40px auto;
  padding: 30px;
  background-color: #faf8f5;
  border-radius: 15px;
  box-shadow: 0 5px 20px rgba(139, 115, 85, 0.1);
}

h1 {
  color: #8b7355;
  text-align: center;
  font-family: 'Georgia', serif;
  margin-bottom: 30px;
  font-size: 32px;
}

h2 {
  color: #a0522d;
  font-family: 'Georgia', serif;
  margin-top: 40px;
  margin-bottom: 20px;
  padding-bottom: 10px;
  border-bottom: 2px solid #e8d4b2;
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

/* Классы из инлайн объекта */
.luxury {
  background-color: #f5f0e6 !important;
  border-left: 4px solid #a0522d !important;
  color: #5d4037 !important;
}

.basic {
  background-color: #e8f4f8 !important;
  border-left: 4px solid #4682b4 !important;
}

/* Классы из задания (через data) */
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

/* Класс для скрытия */
.hidden {
  display: none !important;
}

/* Кнопка */
.toggle-btn {
  background-color: #a0522d;
  color: white;
  padding: 12px 25px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  margin: 15px 0;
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

/* Стили для раздела с двусторонней привязкой */
.binding-section {
  margin-top: 40px;
  padding: 25px;
  background-color: #fffefb;
  border-radius: 12px;
  border: 1px solid #e8d4b2;
}

.input-group {
  margin: 25px 0;
  padding: 20px;
  background-color: #f9f7f3;
  border-radius: 10px;
}

.input-group label {
  display: block;
  margin-bottom: 10px;
  font-weight: 500;
  color: #8b7355;
  font-family: 'Arial', sans-serif;
}

.input-group input {
  width: 100%;
  padding: 12px 15px;
  border: 1px solid #d4c5a8;
  border-radius: 6px;
  font-size: 16px;
  font-family: 'Arial', sans-serif;
  background-color: white;
  color: #5d4037;
  box-sizing: border-box;
}

.input-group input:focus {
  outline: none;
  border-color: #a0522d;
  box-shadow: 0 0 0 2px rgba(160, 82, 45, 0.1);
}

.output {
  margin-top: 15px !important;
  padding: 15px !important;
  background-color: #f0f9eb !important;
  border-left: 4px solid #67c23a !important;
  color: #3c763d !important;
  font-family: 'Courier New', monospace;
}

.uppercase {
  background-color: #e8f4f8 !important;
  border-left: 4px solid #4682b4 !important;
  color: #2c3e50 !important;
  text-transform: uppercase;
}
</style>