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
      patronymic: ''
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
    
    <p :class="styles">
      Эксклюзивная информация о коллекционных сумках Birkin
    </p>
    
    <button @click="toggleItem" class="toggle-btn">
      {{ styles.hidden ? 'Показать' : 'Скрыть' }} информацию
    </button>
    
    <p class="status">Статус: {{ showStatus }}</p>
    
    <!-- Раздел с новыми заданиями -->
    <div class="tasks-section">
      <h2>Калькулятор стоимости коллекции Birkin</h2>
      
      <!-- Задание 1: Квадратный корень -->
      <div class="task">
        <h3>Задание 1: Корень квадратный</h3>
        <p>Введите стоимость одной сумки Birkin:</p>
        <input v-model.number="num1" type="number" placeholder="Введите число">
        <button @click="calculateSqrt" class="task-btn">Вычислить корень</button>
        <p class="result">Корень квадратный: {{ sqrtResult }}</p>
      </div>
      
      <!-- Задание 2: Сумма чисел -->
      <div class="task">
        <h3>Задание 2: Сумма стоимости</h3>
        <p>Стоимость первой сумки:</p>
        <input v-model.number="num1" type="number" placeholder="Первое число">
        <p>Стоимость второй сумки:</p>
        <input v-model.number="num2" type="number" placeholder="Второе число">
        <button @click="calculateSum" class="task-btn">Вычислить сумму</button>
        <p class="result">Общая стоимость: {{ sumResult }}</p>
      </div>
      
      <!-- Задание 3: Обмен текстом -->
      <div class="task">
        <h3>Задание 3: Обмен описаниями</h3>
        <p>Описание первой сумки:</p>
        <input v-model="text1" placeholder="Введите текст">
        <p>Описание второй сумки:</p>
        <input v-model="text2" placeholder="Введите текст">
        <button @click="swapTexts" class="task-btn">Обменять описания</button>
        <p class="result">Текст 1: {{ text1 }}</p>
        <p class="result">Текст 2: {{ text2 }}</p>
      </div>
      
      <!-- Задание 4: Разделение ФИО -->
      <div class="task">
        <h3>Задание 4: Данные клиента</h3>
        <p>Введите ФИО клиента через пробел:</p>
        <input v-model="fio" placeholder="Например: Иванов Иван Иванович">
        <button @click="splitFIO" class="task-btn">Разделить ФИО</button>
        <div class="fio-results">
          <p class="result">Фамилия: {{ surname }}</p>
          <p class="result">Имя: {{ name }}</p>
          <p class="result">Отчество: {{ patronymic }}</p>
        </div>
      </div>
    </div>
    
    <!-- Старые задания (оставляем для контекста) -->
    <div class="binding-section">
      <h2>Обратная связь о сумке Birkin</h2>
      
      <div class="input-group">
        <label>Введите ваш отзыв:</label>
        <input v-model="inputText" placeholder="Напишите ваш отзыв о Birkin">
        <p class="output">Ваш отзыв: {{ inputText }}</p>
      </div>
      
      <div class="input-group">
        <label>Введите отзыв (выводится заглавными):</label>
        <input v-model="inputText" placeholder="Отзыв будет в ВЕРХНЕМ РЕГИСТРЕ">
        <p class="output uppercase">Отзыв заглавными: {{ inputText.toUpperCase() }}</p>
      </div>
      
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
  max-width: 900px;
  margin: 40px auto;
  padding: 30px;
  background-color: #faf8f5;
  border-radius: 15px;
  box-shadow: 0 5px 20px rgba(139, 115, 85, 0.1);
}

h1, h2, h3 {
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

.basic {
  background-color: #e8f4f8 !important;
  border-left: 4px solid #4682b4 !important;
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

/* Стили для раздела с заданиями */
.tasks-section {
  margin-top: 40px;
  padding: 25px;
  background-color: #fffefb;
  border-radius: 12px;
  border: 1px solid #e8d4b2;
}

.task {
  margin: 30px 0;
  padding: 20px;
  background-color: #f9f7f3;
  border-radius: 10px;
  border-left: 4px solid #8b7355;
}

.task p {
  padding: 10px;
  margin: 10px 0;
  background-color: #fffefb;
}

.task input {
  width: 100%;
  padding: 12px 15px;
  margin: 10px 0;
  border: 1px solid #d4c5a8;
  border-radius: 6px;
  font-size: 16px;
  font-family: 'Arial', sans-serif;
  background-color: white;
  color: #5d4037;
  box-sizing: border-box;
}

.task input:focus {
  outline: none;
  border-color: #a0522d;
  box-shadow: 0 0 0 2px rgba(160, 82, 45, 0.1);
}

.task-btn {
  background-color: #8b7355;
  color: white;
  padding: 12px 20px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 16px;
  font-weight: 500;
  margin: 15px 0;
  transition: background-color 0.3s;
}

.task-btn:hover {
  background-color: #a0522d;
}

.result {
  background-color: #f0f9eb !important;
  border-left: 4px solid #67c23a !important;
  color: #3c763d !important;
  font-family: 'Courier New', monospace;
  margin-top: 15px !important;
}

.fio-results .result {
  margin: 10px 0 !important;
  padding: 15px !important;
}

/* Старые стили (оставляем для контекста) */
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