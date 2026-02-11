<script>
export default {
  // Объявляем пропсы, которые компонент будет принимать от родителя
  props: {
    // Основные данные
    name: {
      type: String,
      required: true,
      default: 'Неизвестный сотрудник'
    },
    surname: {
      type: String,
      required: true,
      default: 'Неизвестная фамилия'
    },
    age: {
      type: Number,
      required: true,
      default: 18,
      validator: (value) => value >= 18 && value <= 70
    },
    
    // Массив навыков (теперь обязательный!)
    skills: {
      type: Array,
      required: true,
      default: () => []
    },
    
    // Дополнительные массивы данных
    projects: {
      type: Array,
      default: () => []
    },
    
    languages: {
      type: Array,
      default: () => []
    },
    
    certificates: {
      type: Array,
      default: () => []
    },
    
    // Обычные данные
    position: {
      type: String,
      default: 'Сотрудник'
    },
    salary: {
      type: Number,
      default: 50000
    },
    experience: {
      type: Number,
      default: 1
    },
    department: {
      type: String,
      default: 'Общий отдел'
    }
  },
  
  data() {
    return {
      email: 'employee@company.com',
      phone: '+7 (999) 000-00-00',
      isActive: true,
      
      // Локальные данные для демонстрации
      localSkills: ['Внутренний навык 1', 'Внутренний навык 2']
    }
  },
  
  methods: {
    getFullName() {
      return `${this.name} ${this.surname}`
    },
    
    getExperienceText() {
      if (this.experience === 1) return '1 год'
      if (this.experience >= 2 && this.experience <= 4) return `${this.experience} года`
      return `${this.experience} лет`
    },
    
    formatSalary() {
      return this.salary.toLocaleString('ru-RU') + ' ₽'
    },
    
    getStatusText() {
      return this.isActive ? 'Активен' : 'Неактивен'
    },
    
    getStatusClass() {
      return this.isActive ? 'status-active' : 'status-inactive'
    },
    
    toggleStatus() {
      this.isActive = !this.isActive
    },
    
    // Методы для работы с массивами
    countByLength(array) {
      if (!array) return 0
      return array.length
    },
    
    getFirstItems(array, count = 3) {
      if (!array || array.length === 0) return []
      return array.slice(0, count)
    },
    
    hasItems(array) {
      return array && array.length > 0
    },
    
    // Метод для форматирования массива в строку
    arrayToString(array) {
      if (!array || array.length === 0) return 'нет данных'
      return array.join(', ')
    },
    
    // Метод для определения типа данных в массиве
    getArrayType(array) {
      if (!array) return 'пустой'
      if (array.length === 0) return 'пустой массив'
      
      const firstType = typeof array[0]
      const allSameType = array.every(item => typeof item === firstType)
      
      if (allSameType) {
        return `массив ${firstType === 'object' ? 'объектов' : firstType + ' значений'}`
      }
      return 'массив смешанных типов'
    }
  },
  
  computed: {
    annualSalary() {
      return (this.salary * 12).toLocaleString('ru-RU') + ' ₽'
    },
    
    experienceLevel() {
      if (this.experience < 2) return 'Начинающий'
      if (this.experience < 5) return 'Опытный'
      return 'Эксперт'
    },
    
    employeeInfo() {
      return `${this.getFullName()}, ${this.position}, ${this.department}`
    },
    
    ageGroup() {
      if (this.age < 25) return 'Молодой специалист'
      if (this.age < 40) return 'Опытный сотрудник'
      return 'Старший сотрудник'
    },
    
    // Статистика по массивам
    arraysStats() {
      return {
        skills: {
          count: this.countByLength(this.skills),
          type: this.getArrayType(this.skills),
          hasItems: this.hasItems(this.skills)
        },
        projects: {
          count: this.countByLength(this.projects),
          type: this.getArrayType(this.projects),
          hasItems: this.hasItems(this.projects)
        },
        languages: {
          count: this.countByLength(this.languages),
          type: this.getArrayType(this.languages),
          hasItems: this.hasItems(this.languages)
        },
        certificates: {
          count: this.countByLength(this.certificates),
          type: this.getArrayType(this.certificates),
          hasItems: this.hasItems(this.certificates)
        }
      }
    },
    
    // Проверка на наличие каких-либо данных в массивах
    hasAnyArrayData() {
      return this.hasItems(this.skills) || 
             this.hasItems(this.projects) || 
             this.hasItems(this.languages) || 
             this.hasItems(this.certificates)
    }
  },
  
  mounted() {
    console.log('Массив skills получен:', this.skills)
    console.log('Тип skills:', typeof this.skills)
    console.log('Длина skills:', this.skills.length)
    console.log('Статистика массивов:', this.arraysStats)
  }
}
</script>

<template>
  <div class="employee-component">
    <div class="employee-header">
      <h2>Карточка сотрудника</h2>
      <span :class="['status-badge', getStatusClass()]">
        {{ getStatusText() }}
      </span>
    </div>
    
    <div class="employee-content">
      <!-- Основная информация -->
      <div class="props-section">
        <h3>Основная информация</h3>
        
        <div class="prop-item">
          <div class="prop-label">Имя:</div>
          <div class="prop-value name-value">{{ name }}</div>
        </div>
        
        <div class="prop-item">
          <div class="prop-label">Фамилия:</div>
          <div class="prop-value surname-value">{{ surname }}</div>
        </div>
        
        <div class="prop-item">
          <div class="prop-label">Возраст:</div>
          <div class="prop-value age-value">{{ age }} лет</div>
          <div class="prop-extra">({{ ageGroup }})</div>
        </div>
      </div>
      
      <!-- Массив 1: Навыки (ОБЯЗАТЕЛЬНЫЙ) -->
      <div class="array-section skills-section">
        <div class="array-header">
          <h3>Навыки сотрудника</h3>
          <span class="array-badge">
            {{ arraysStats.skills.count }} элементов
          </span>
        </div>
        
        <div class="array-info">
          <p><strong>Тип данных:</strong> {{ arraysStats.skills.type }}</p>
          <p><strong>Передано из родителя:</strong> {{ skills.length }} элементов</p>
        </div>
        
        <!-- Вывод массива в виде списка ul -->
        <div v-if="hasItems(skills)" class="array-list-container">
          <p class="array-title">Список навыков (UL):</p>
          <ul class="skills-list-ul">
            <li 
              v-for="(skill, index) in skills" 
              :key="index"
              class="skill-item-ul"
            >
              <span class="skill-index">{{ index + 1 }}.</span>
              <span class="skill-content">{{ skill }}</span>
              <span class="skill-type">({{ typeof skill }})</span>
            </li>
          </ul>
        </div>
        
        <div v-else class="array-empty">
          <p>Навыки не указаны</p>
        </div>
        
        <!-- Альтернативный вывод массива -->
        <div v-if="hasItems(skills)" class="array-alternative">
          <p class="array-title">Альтернативный вывод (через v-for и div):</p>
          <div class="skills-grid">
            <div 
              v-for="(skill, index) in skills" 
              :key="'alt-' + index"
              class="skill-item-alt"
            >
              {{ skill }}
            </div>
          </div>
        </div>
      </div>
      
      <!-- Массив 2: Проекты -->
      <div v-if="hasItems(projects)" class="array-section projects-section">
        <div class="array-header">
          <h3>Участие в проектах</h3>
          <span class="array-badge">
            {{ arraysStats.projects.count }} проектов
          </span>
        </div>
        
        <ul class="projects-list-ul">
          <li 
            v-for="(project, index) in projects" 
            :key="index"
            class="project-item-ul"
          >
            {{ project }}
          </li>
        </ul>
      </div>
      
      <!-- Массив 3: Языки -->
      <div v-if="hasItems(languages)" class="array-section languages-section">
        <div class="array-header">
          <h3>Иностранные языки</h3>
          <span class="array-badge">
            {{ arraysStats.languages.count }} языков
          </span>
        </div>
        
        <ul class="languages-list-ul">
          <li 
            v-for="(language, index) in languages" 
            :key="index"
            class="language-item-ul"
          >
            {{ language }}
          </li>
        </ul>
      </div>
      
      <!-- Массив 4: Сертификаты -->
      <div v-if="hasItems(certificates)" class="array-section certificates-section">
        <div class="array-header">
          <h3>Сертификаты</h3>
          <span class="array-badge">
            {{ arraysStats.certificates.count }} сертификатов
          </span>
        </div>
        
        <ul class="certificates-list-ul">
          <li 
            v-for="(certificate, index) in certificates" 
            :key="index"
            class="certificate-item-ul"
          >
            {{ certificate }}
          </li>
        </ul>
      </div>
      
      <!-- Если нет ни одного массива с данными -->
      <div v-if="!hasAnyArrayData" class="no-arrays-message">
        <p>ⓘ Нет данных в массивах. Передайте данные через props.</p>
      </div>
      
      <!-- Дополнительная информация -->
      <div class="employee-main-info">
        <div class="info-row">
          <span class="info-label">Должность:</span>
          <span class="info-value">{{ position }}</span>
        </div>
        
        <div class="info-row">
          <span class="info-label">Отдел:</span>
          <span class="info-value">{{ department }}</span>
        </div>
        
        <div class="info-row">
          <span class="info-label">Стаж:</span>
          <span class="info-value">{{ getExperienceText() }} ({{ experienceLevel }})</span>
        </div>
        
        <div class="info-row">
          <span class="info-label">Зарплата:</span>
          <span class="info-value salary">{{ formatSalary() }}</span>
        </div>
      </div>
      
      <!-- Демонстрация локального массива (для сравнения) -->
      <div class="local-array-section">
        <h4>Локальный массив (внутри компонента):</h4>
        <ul class="local-list-ul">
          <li 
            v-for="(item, index) in localSkills" 
            :key="index"
            class="local-item-ul"
          >
            {{ item }}
          </li>
        </ul>
      </div>
      
      <!-- Статистика по массивам -->
      <div class="arrays-stats">
        <h4>Статистика по переданным массивам:</h4>
        <div class="stats-grid">
          <div class="stat-card">
            <div class="stat-value">{{ arraysStats.skills.count }}</div>
            <div class="stat-label">Навыков</div>
          </div>
          <div class="stat-card">
            <div class="stat-value">{{ arraysStats.projects.count }}</div>
            <div class="stat-label">Проектов</div>
          </div>
          <div class="stat-card">
            <div class="stat-value">{{ arraysStats.languages.count }}</div>
            <div class="stat-label">Языков</div>
          </div>
          <div class="stat-card">
            <div class="stat-value">{{ arraysStats.certificates.count }}</div>
            <div class="stat-label">Сертификатов</div>
          </div>
        </div>
      </div>
      
      <div class="employee-actions">
        <button @click="toggleStatus" class="btn-status">
          {{ isActive ? 'Деактивировать' : 'Активировать' }}
        </button>
        <button @click="$emit('show-arrays', {skills, projects, languages, certificates})" class="btn-arrays">
          Показать массивы
        </button>
      </div>
    </div>
    
    <div class="employee-footer">
      <p class="employee-id">ID: EMP-{{ name.substring(0, 3).toUpperCase() }}-{{ surname.substring(0, 3).toUpperCase() }}</p>
      <p class="props-info">
        Получено через props: 
        name, surname, age, 
        skills (массив, {{ skills.length }} элементов), 
        projects (массив, {{ projects.length }} элементов),
        languages (массив, {{ languages.length }} элементов),
        certificates (массив, {{ certificates.length }} элементов)
      </p>
    </div>
  </div>
</template>

<style scoped>
.employee-component {
  background: linear-gradient(135deg, #1e3a8a 0%, #1e40af 100%);
  border-radius: 15px;
  padding: 20px;
  color: white;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  max-width: 500px;
  margin: 0 auto;
  transition: all 0.3s ease;
}

.employee-component:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.4);
}

.employee-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding-bottom: 15px;
  border-bottom: 2px solid rgba(255, 255, 255, 0.2);
}

.employee-header h2 {
  margin: 0;
  font-size: 1.5rem;
  color: white;
  font-weight: 600;
}

.status-badge {
  padding: 5px 15px;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.status-active {
  background-color: #10b981;
  color: white;
}

.status-inactive {
  background-color: #ef4444;
  color: white;
}

.employee-content {
  background-color: rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  padding: 20px;
  backdrop-filter: blur(10px);
}

/* Основная информация */
.props-section {
  background-color: rgba(255, 255, 255, 0.15);
  border-radius: 10px;
  padding: 15px;
  margin-bottom: 20px;
}

.props-section h3 {
  margin-top: 0;
  margin-bottom: 15px;
  color: #93c5fd;
  font-size: 1.2rem;
  text-align: center;
}

.prop-item {
  display: grid;
  grid-template-columns: 80px 1fr;
  align-items: center;
  padding: 8px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.prop-item:last-child {
  border-bottom: none;
}

.prop-label {
  font-weight: 600;
  opacity: 0.9;
}

.prop-value {
  text-align: right;
  font-weight: 500;
}

.name-value {
  color: #60a5fa;
  font-weight: 700;
}

.surname-value {
  color: #a78bfa;
  font-weight: 700;
}

.age-value {
  color: #fbbf24;
  font-weight: 700;
}

.prop-extra {
  grid-column: 2;
  font-size: 0.85rem;
  color: #34d399;
  margin-top: 2px;
}

/* Стили для секций с массивами */
.array-section {
  background-color: rgba(255, 255, 255, 0.08);
  border-radius: 10px;
  padding: 15px;
  margin-bottom: 15px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.array-section.skills-section {
  border-left: 4px solid #3b82f6;
}

.array-section.projects-section {
  border-left: 4px solid #10b981;
}

.array-section.languages-section {
  border-left: 4px solid #f59e0b;
}

.array-section.certificates-section {
  border-left: 4px solid #8b5cf6;
}

.array-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.array-header h3 {
  margin: 0;
  font-size: 1.1rem;
  color: #e5e7eb;
}

.array-badge {
  background-color: rgba(255, 255, 255, 0.2);
  color: white;
  padding: 3px 10px;
  border-radius: 12px;
  font-size: 0.8rem;
  font-weight: 600;
}

.array-info {
  background-color: rgba(0, 0, 0, 0.2);
  padding: 10px;
  border-radius: 6px;
  margin-bottom: 15px;
  font-size: 0.9rem;
}

.array-info p {
  margin: 5px 0;
  color: #d1d5db;
}

.array-title {
  font-weight: 600;
  color: #93c5fd;
  margin-bottom: 10px;
  font-size: 0.95rem;
}

/* Стили для списков UL */
.skills-list-ul,
.projects-list-ul,
.languages-list-ul,
.certificates-list-ul,
.local-list-ul {
  list-style-type: none;
  padding: 0;
  margin: 0;
}

.skills-list-ul {
  counter-reset: skill-counter;
}

.skill-item-ul,
.project-item-ul,
.language-item-ul,
.certificate-item-ul,
.local-item-ul {
  padding: 10px 12px;
  margin-bottom: 8px;
  border-radius: 6px;
  transition: all 0.3s;
}

.skill-item-ul {
  background-color: rgba(59, 130, 246, 0.2);
  border: 1px solid rgba(59, 130, 246, 0.3);
  display: flex;
  align-items: center;
  gap: 10px;
}

.skill-item-ul:hover {
  background-color: rgba(59, 130, 246, 0.3);
  transform: translateX(5px);
}

.skill-index {
  color: #93c5fd;
  font-weight: bold;
  min-width: 25px;
}

.skill-content {
  flex: 1;
}

.skill-type {
  font-size: 0.8rem;
  color: #9ca3af;
  background-color: rgba(0, 0, 0, 0.2);
  padding: 2px 6px;
  border-radius: 10px;
}

.project-item-ul {
  background-color: rgba(16, 185, 129, 0.2);
  border: 1px solid rgba(16, 185, 129, 0.3);
}

.project-item-ul:hover {
  background-color: rgba(16, 185, 129, 0.3);
  transform: translateX(5px);
}

.language-item-ul {
  background-color: rgba(245, 158, 11, 0.2);
  border: 1px solid rgba(245, 158, 11, 0.3);
}

.language-item-ul:hover {
  background-color: rgba(245, 158, 11, 0.3);
  transform: translateX(5px);
}

.certificate-item-ul {
  background-color: rgba(139, 92, 246, 0.2);
  border: 1px solid rgba(139, 92, 246, 0.3);
}

.certificate-item-ul:hover {
  background-color: rgba(139, 92, 246, 0.3);
  transform: translateX(5px);
}

/* Альтернативный вывод массива */
.array-alternative {
  margin-top: 15px;
  padding-top: 15px;
  border-top: 1px dashed rgba(255, 255, 255, 0.2);
}

.skills-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.skill-item-alt {
  background-color: rgba(255, 255, 255, 0.15);
  padding: 6px 12px;
  border-radius: 20px;
  font-size: 0.9rem;
  transition: all 0.3s;
}

.skill-item-alt:hover {
  background-color: rgba(255, 255, 255, 0.25);
  transform: scale(1.05);
}

.array-empty {
  text-align: center;
  padding: 20px;
  color: #9ca3af;
  font-style: italic;
  background-color: rgba(0, 0, 0, 0.1);
  border-radius: 6px;
  border: 1px dashed rgba(255, 255, 255, 0.1);
}

.no-arrays-message {
  text-align: center;
  padding: 15px;
  background-color: rgba(245, 158, 11, 0.1);
  border-radius: 8px;
  border: 1px solid rgba(245, 158, 11, 0.3);
  color: #fbbf24;
  margin-bottom: 15px;
}

/* Основная информация о сотруднике */
.employee-main-info {
  background-color: rgba(255, 255, 255, 0.05);
  border-radius: 8px;
  padding: 15px;
  margin-top: 15px;
}

.info-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.info-row:last-child {
  border-bottom: none;
}

.info-label {
  font-weight: 600;
  opacity: 0.9;
}

.info-value {
  text-align: right;
  font-weight: 500;
}

.salary {
  color: #fbbf24;
  font-weight: 700;
  font-size: 1.1rem;
}

/* Локальный массив */
.local-array-section {
  background-color: rgba(107, 114, 128, 0.2);
  border-radius: 8px;
  padding: 12px;
  margin-top: 15px;
}

.local-array-section h4 {
  margin: 0 0 10px 0;
  color: #d1d5db;
  font-size: 1rem;
}

.local-item-ul {
  background-color: rgba(255, 255, 255, 0.1);
  padding: 8px 12px;
  margin-bottom: 5px;
  border-radius: 6px;
  border-left: 3px solid #9ca3af;
}

/* Статистика массивов */
.arrays-stats {
  margin-top: 15px;
}

.arrays-stats h4 {
  margin: 0 0 10px 0;
  color: #e5e7eb;
  font-size: 1rem;
  text-align: center;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 8px;
}

.stat-card {
  background-color: rgba(255, 255, 255, 0.1);
  border-radius: 6px;
  padding: 10px;
  text-align: center;
  transition: all 0.3s;
}

.stat-card:hover {
  background-color: rgba(255, 255, 255, 0.15);
  transform: translateY(-3px);
}

.stat-value {
  font-size: 1.3rem;
  font-weight: 700;
  color: #60a5fa;
  margin-bottom: 3px;
}

.stat-label {
  font-size: 0.7rem;
  color: #9ca3af;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

/* Кнопки действий */
.employee-actions {
  display: flex;
  gap: 10px;
  margin-top: 20px;
}

.btn-status,
.btn-arrays {
  flex: 1;
  padding: 12px;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
  font-size: 0.95rem;
}

.btn-status {
  background-color: #3b82f6;
  color: white;
}

.btn-status:hover {
  background-color: #2563eb;
}

.btn-arrays {
  background-color: #8b5cf6;
  color: white;
}

.btn-arrays:hover {
  background-color: #7c3aed;
}

/* Футер */
.employee-footer {
  margin-top: 20px;
  padding-top: 15px;
  border-top: 2px solid rgba(255, 255, 255, 0.2);
  text-align: center;
}

.employee-id {
  font-size: 0.9rem;
  opacity: 0.8;
  margin: 5px 0;
  font-family: monospace;
  color: #93c5fd;
}

.props-info {
  font-size: 0.8rem;
  opacity: 0.7;
  margin: 10px 0 0;
  padding: 8px;
  background-color: rgba(0, 0, 0, 0.2);
  border-radius: 5px;
  color: #d1d5db;
  line-height: 1.4;
}

/* Адаптивность */
@media (max-width: 600px) {
  .stats-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .employee-actions {
    flex-direction: column;
  }
  
  .prop-item {
    grid-template-columns: 70px 1fr;
  }
  
  .skill-item-ul {
    flex-direction: column;
    align-items: flex-start;
    gap: 5px;
  }
  
  .skill-type {
    align-self: flex-start;
  }
}
</style>