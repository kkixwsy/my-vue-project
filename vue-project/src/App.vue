<script>
export default {
  name: 'App',
  data() {
    return {
      cssClasses: 'highlight shadow rounded',
      obj: {
        done: true,
        selected: false,
      }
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
      <p :class="obj">Birkin часто считается "выполненной" инвестицией, но не всегда "выбранной" для повседневного использования.</p>
      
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
</style>