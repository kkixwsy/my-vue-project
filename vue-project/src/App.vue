<script>
export default {
  name: 'App',
  data() {
    return {
      cssClasses: 'highlight shadow rounded',
      obj: {
        done: true,
        selected: false,
      },
      // Новые данные для заданий
      styles: {
        hidden: true
      },
      showStatus: 'скрыта'
    }
  },
  methods: {
    // Методы для заданий
    showItem: function() {
      this.styles.hidden = false;
      this.showStatus = 'показана';
    },
    hideItem: function() {
      this.styles.hidden = true;
      this.showStatus = 'скрыта';
    },
    toggleItem: function() {
      this.styles.hidden = !this.styles.hidden;
      this.showStatus = this.styles.hidden ? 'скрыта' : 'показана';
    }
  }
}
</script>

<template>
  <div class="modern-story">
    <h1>Birkin: Икона стиля Hermès</h1>
    <div class="content">
      <p class="highlight">Рожденная в 1984 году, сумка Birkin стала символом вечной роскоши.</p>
      <p>История гласит, что идея родилась во время полета, когда Джейн Биркин пожаловалась на неудобство своей сумки.</p>
      <p class="fact">Каждая Birkin создается одним мастером от начала до конца.</p>
      
      <!-- Абзац с динамическими классами из cssClasses -->
      <p :class="cssClasses">Стоимость сумки Birkin может достигать десятков тысяч долларов, а лист ожидания - нескольких лет.</p>
      
      <!-- Абзац с классами из объекта obj -->
      <p :class="obj">Birkin часто считается "выполненной" инвестицией (done=true), но не всегда "выбранной" для повседневного использования (selected=false).</p>
      
      <!-- Задание 1: Элемент с классом hidden -->
      <p :class="styles">Эксклюзивная информация о сумке Birkin (элемент может быть скрыт)</p>
      
      <!-- Кнопки для управления видимостью -->
      <div class="control-buttons">
        <!-- Задание 2: Кнопка для показа -->
        <button @click="showItem" class="show-btn">Показать информацию</button>
        
        <!-- Задание 3: Кнопка для скрытия -->
        <button @click="hideItem" class="hide-btn">Скрыть информацию</button>
        
        <!-- Задание 4: Кнопка для тогглинга -->
        <button @click="toggleItem" class="toggle-btn">
          {{ styles.hidden ? 'Показать' : 'Скрыть' }} информацию
        </button>
      </div>
      
      <p class="status">Статус: Информация о Birkin <strong>{{ showStatus }}</strong></p>
      
      <p class="highlight">Это не просто сумка, это инвестиция в искусство.</p>
    </div>
  </div>
</template>

<style>
.modern-story {
  font-family: 'Helvetica Neue', Arial, sans-serif;
  max-width: 900px;
  margin: 60px auto;
  padding: 40px;
  background: #f8f9fa;
  border-radius: 20px;
  position: relative;
  overflow: hidden;
}

.modern-story::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, #000, #8b7355, #000);
}

h1 {
  color: #1a1a1a;
  font-size: 42px;
  font-weight: 300;
  letter-spacing: -0.5px;
  margin-bottom: 40px;
  text-align: center;
  position: relative;
}

h1::after {
  content: '';
  display: block;
  width: 60px;
  height: 2px;
  background: #8b7355;
  margin: 20px auto;
}

.content {
  display: grid;
  gap: 25px;
}

p {
  color: #333;
  font-size: 18px;
  line-height: 1.7;
  margin: 0;
  padding: 25px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.05);
  transition: transform 0.3s, box-shadow 0.3s;
  border: 1px solid #eee;
}

p:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.1);
}

.highlight {
  background: linear-gradient(135deg, #f5f0e6 0%, #e8dfd0 100%);
  border-left: 4px solid #8b7355;
  font-weight: 500;
}

.fact {
  background: linear-gradient(135deg, #e8f4f8 0%, #d4e7f0 100%);
  border-left: 4px solid #4a90e2;
  position: relative;
  padding-left: 60px;
}

.fact::before {
  content: '★';
  position: absolute;
  left: 25px;
  top: 50%;
  transform: translateY(-50%);
  color: #4a90e2;
  font-size: 20px;
}

/* Динамические классы */
.shadow {
  box-shadow: 0 6px 20px rgba(139, 115, 85, 0.2) !important;
}

.rounded {
  border-radius: 20px !important;
  border: 2px dashed #8b7355 !important;
}

/* Классы из объекта */
.done {
  background-color: #e8f5e9 !important;
  border-left: 4px solid #4caf50 !important;
  color: #2e7d32 !important;
}

.selected {
  background-color: #e3f2fd !important;
  border-left: 4px solid #2196f3 !important;
}

/* Класс hidden из задания */
.hidden {
  display: none !important;
}

/* Кнопки управления */
.control-buttons {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
  margin-top: 10px;
}

button {
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s;
  flex: 1;
  min-width: 180px;
}

.show-btn {
  background-color: #787841;
  color: white;
}

.show-btn:hover {
  background-color: #a0864581;
  transform: translateY(-2px);
}

.hide-btn {
  background-color: #a18f35;
  color: white;
}

.hide-btn:hover {
  background-color: #8f765a;
  transform: translateY(-2px);
}

.toggle-btn {
  background-color: #846649;
  color: white;
}

.toggle-btn:hover {
  background-color: #9a8d52;
  transform: translateY(-2px);
}

.status {
  background-color: #fff3cd !important;
  border-left: 4px solid #ffc107 !important;
  color: #856404 !important;
  text-align: center;
}

.status strong {
  color: #d68910;
}
</style>