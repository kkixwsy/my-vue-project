<script>
export default {
  // Объявляем пропсы, которые компонент будет принимать от родителя
  props: {
    // Имя сотрудника (обязательное поле)
    name: {
      type: String,
      required: true,
      default: 'Неизвестный сотрудник'
    },
    // Фамилия сотрудника (обязательное поле)
    surname: {
      type: String,
      required: true,
      default: 'Неизвестная фамилия'
    },
    // Возраст сотрудника (обязательное поле)
    age: {
      type: Number,
      required: true,
      default: 18,
      validator: (value) => {
        // Валидатор проверяет, что возраст в разумных пределах
        return value >= 18 && value <= 70
      }
    },
    // Остальные данные (необязательные)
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
    },
    skills: {
      type: Array,
      default: () => ['Коммуникация', 'Работа в команде']
    }
  },
  data() {
    return {
      email: 'employee@company.com',
      phone: '+7 (999) 000-00-00',
      isActive: true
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
    increaseSalary() {
      // Не можем изменять пропс напрямую, создаем событие для родителя
      this.$emit('salary-increase', 5000)
    },
    addSkill() {
      const newSkill = prompt('Введите новый навык:')
      if (newSkill && newSkill.trim() !== '') {
        // Создаем копию массива и добавляем новый элемент
        const updatedSkills = [...this.skills, newSkill.trim()]
        // Отправляем событие родителю
        this.$emit('update-skills', updatedSkills)
      }
    },
    removeSkill(index) {
      if (confirm(`Удалить навык "${this.skills[index]}"?`)) {
        const updatedSkills = this.skills.filter((_, i) => i !== index)
        this.$emit('update-skills', updatedSkills)
      }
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
    // Вычисляем полные данные о сотруднике
    employeeData() {
      return {
        fullName: this.getFullName(),
        age: this.age,
        ageGroup: this.ageGroup,
        position: this.position,
        salary: this.salary,
        department: this.department
      }
    }
  },
  mounted() {
    console.log('Компонент Employee создан с данными:', this.employeeData)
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
      <!-- Выводим пропсы в отдельных тегах как и требовалось -->
      <div class="props-section">
        <h3>Основная информация (полученная через props)</h3>
        
        <div class="prop-item">
          <div class="prop-label">Имя:</div>
          <div class="prop-value name-value">{{ name }}</div>
          <div class="prop-description">Передано через пропс "name"</div>
        </div>
        
        <div class="prop-item">
          <div class="prop-label">Фамилия:</div>
          <div class="prop-value surname-value">{{ surname }}</div>
          <div class="prop-description">Передано через пропс "surname"</div>
        </div>
        
        <div class="prop-item">
          <div class="prop-label">Возраст:</div>
          <div class="prop-value age-value">{{ age }} лет</div>
          <div class="prop-description">Передано через пропс "age"</div>
          <div class="prop-extra">({{ ageGroup }})</div>
        </div>
        
        <div class="prop-item full-name">
          <div class="prop-label">Полное имя:</div>
          <div class="prop-value">{{ getFullName() }}</div>
          <div class="prop-description">Сгенерировано из пропсов name и surname</div>
        </div>
      </div>
      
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
        
        <div class="info-row">
          <span class="info-label">Годовая:</span>
          <span class="info-value">{{ annualSalary }}</span>
        </div>
      </div>
      
      <div class="employee-contact-info">
        <h3>Контакты</h3>
        <div class="info-row">
          <span class="info-label">Email:</span>
          <span class="info-value">{{ email }}</span>
        </div>
        <div class="info-row">
          <span class="info-label">Телефон:</span>
          <span class="info-value">{{ phone }}</span>
        </div>
      </div>
      
      <div class="employee-skills">
        <div class="skills-header">
          <h3>Навыки ({{ skills.length }})</h3>
          <button @click="addSkill" class="btn-add-skill">+ Добавить</button>
        </div>
        
        <div class="skills-list">
          <div 
            v-for="(skill, index) in skills" 
            :key="index" 
            class="skill-item"
          >
            <span>{{ skill }}</span>
            <button 
              @click="removeSkill(index)" 
              class="btn-remove-skill"
              title="Удалить навык"
            >
              ×
            </button>
          </div>
        </div>
      </div>
      
      <div class="employee-actions">
        <button @click="toggleStatus" class="btn-status">
          {{ isActive ? 'Деактивировать' : 'Активировать' }}
        </button>
        <button @click="increaseSalary" class="btn-salary">
          Запросить повышение зарплаты
        </button>
      </div>
    </div>
    
    <div class="employee-footer">
      <p class="employee-id">ID: EMP-{{ name.substring(0, 3).toUpperCase() }}-{{ surname.substring(0, 3).toUpperCase() }}</p>
      <p class="employee-full-info">{{ employeeInfo }}</p>
      <p class="props-info">Получено через props: name, surname, age, position, salary, experience, department, skills</p>
    </div>
  </div>
</template>

<style scoped>
.employee-component {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 15px;
  padding: 20px;
  color: white;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  max-width: 450px;
  margin: 0 auto;
  transition: all 0.3s ease;
}

.employee-component:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.3);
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

.props-section {
  background-color: rgba(255, 255, 255, 0.15);
  border-radius: 10px;
  padding: 15px;
  margin-bottom: 20px;
  border: 2px dashed rgba(255, 255, 255, 0.3);
}

.props-section h3 {
  margin-top: 0;
  margin-bottom: 15px;
  font-size: 1.1rem;
  color: #fbbf24;
  text-align: center;
}

.prop-item {
  background-color: rgba(255, 255, 255, 0.1);
  padding: 12px;
  border-radius: 8px;
  margin-bottom: 10px;
  border-left: 4px solid;
}

.prop-item.full-name {
  border-left-color: #10b981;
  background-color: rgba(16, 185, 129, 0.2);
}

.prop-item:nth-child(2) {
  border-left-color: #3b82f6;
}

.prop-item:nth-child(3) {
  border-left-color: #8b5cf6;
}

.prop-item:nth-child(4) {
  border-left-color: #f59e0b;
}

.prop-label {
  font-size: 0.9rem;
  opacity: 0.8;
  margin-bottom: 5px;
}

.prop-value {
  font-size: 1.3rem;
  font-weight: 700;
  margin-bottom: 5px;
}

.name-value {
  color: #60a5fa;
}

.surname-value {
  color: #a78bfa;
}

.age-value {
  color: #fbbf24;
}

.prop-description {
  font-size: 0.8rem;
  opacity: 0.7;
  font-style: italic;
}

.prop-extra {
  font-size: 0.9rem;
  color: #34d399;
  margin-top: 5px;
  font-weight: 500;
}

.employee-content {
  background-color: rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  padding: 20px;
  backdrop-filter: blur(10px);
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

.employee-contact-info,
.employee-skills {
  margin-top: 20px;
}

.employee-contact-info h3,
.employee-skills h3 {
  margin-top: 0;
  margin-bottom: 15px;
  color: #f3f4f6;
  font-size: 1.2rem;
}

.skills-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.btn-add-skill {
  background-color: rgba(255, 255, 255, 0.2);
  color: white;
  border: none;
  padding: 6px 12px;
  border-radius: 5px;
  font-size: 0.85rem;
  cursor: pointer;
  transition: background-color 0.3s;
}

.btn-add-skill:hover {
  background-color: rgba(255, 255, 255, 0.3);
}

.skills-list {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.skill-item {
  background-color: rgba(255, 255, 255, 0.15);
  padding: 6px 12px;
  border-radius: 20px;
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.9rem;
}

.btn-remove-skill {
  background: none;
  border: none;
  color: #ef4444;
  font-size: 1.2rem;
  cursor: pointer;
  padding: 0;
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: background-color 0.3s;
}

.btn-remove-skill:hover {
  background-color: rgba(239, 68, 68, 0.2);
}

.employee-actions {
  display: flex;
  gap: 10px;
  margin-top: 20px;
}

.btn-status,
.btn-salary {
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

.btn-salary {
  background-color: #f59e0b;
  color: white;
}

.btn-salary:hover {
  background-color: #d97706;
}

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

.employee-full-info {
  font-size: 0.95rem;
  opacity: 0.9;
  font-style: italic;
  margin: 5px 0;
}

.props-info {
  font-size: 0.8rem;
  opacity: 0.7;
  margin: 10px 0 0;
  padding: 8px;
  background-color: rgba(255, 255, 255, 0.1);
  border-radius: 5px;
  color: #d1d5db;
}
</style>