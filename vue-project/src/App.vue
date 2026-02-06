<script>
import Employee from './components/Employee.vue'

export default {
  name: 'App',
  components: {
    Employee
  },
  data() {
    return {
      appTitle: 'Система управления сотрудниками',
      companyName: 'TechCorp Inc.',
      isDarkMode: false,
      showInstructions: true,
      
      // Список сотрудников для передачи через пропсы
      employees: [
        {
          id: 1,
          name: 'Иван',
          surname: 'Петров',
          age: 28,
          position: 'Frontend Developer',
          salary: 120000,
          experience: 5,
          department: 'Разработка',
          skills: ['Vue.js', 'React', 'JavaScript', 'TypeScript', 'HTML/CSS']
        },
        {
          id: 2,
          name: 'Мария',
          surname: 'Сидорова',
          age: 32,
          position: 'UI/UX Designer',
          salary: 90000,
          experience: 7,
          department: 'Дизайн',
          skills: ['Figma', 'Adobe XD', 'Photoshop', 'Illustrator', 'Прототипирование']
        },
        {
          id: 3,
          name: 'Алексей',
          surname: 'Иванов',
          age: 35,
          position: 'Backend Developer',
          salary: 150000,
          experience: 10,
          department: 'Разработка',
          skills: ['Node.js', 'Python', 'MySQL', 'Docker', 'REST API']
        },
        {
          id: 4,
          name: 'Елена',
          surname: 'Кузнецова',
          age: 24,
          position: 'Marketing Specialist',
          salary: 70000,
          experience: 2,
          department: 'Маркетинг',
          skills: ['SMM', 'Контент-маркетинг', 'Аналитика', 'Копирайтинг']
        },
        {
          id: 5,
          name: 'Дмитрий',
          surname: 'Смирнов',
          age: 42,
          position: 'Project Manager',
          salary: 180000,
          experience: 15,
          department: 'Управление',
          skills: ['Agile', 'Scrum', 'Управление командой', 'Планирование']
        }
      ],
      
      // Данные для добавления нового сотрудника
      newEmployee: {
        name: '',
        surname: '',
        age: 25,
        position: 'Junior Developer',
        salary: 50000,
        experience: 1,
        department: 'Разработка',
        skills: []
      },
      
      departments: [
        { id: 1, name: 'Разработка', color: '#3B82F6' },
        { id: 2, name: 'Дизайн', color: '#8B5CF6' },
        { id: 3, name: 'Маркетинг', color: '#10B981' },
        { id: 4, name: 'Продажи', color: '#F59E0B' },
        { id: 5, name: 'Управление', color: '#EF4444' }
      ],
      
      positions: [
        'Junior Developer',
        'Frontend Developer',
        'Backend Developer',
        'Fullstack Developer',
        'UI/UX Designer',
        'Marketing Specialist',
        'Project Manager',
        'Team Lead',
        'HR Manager',
        'Accountant'
      ]
    }
  },
  methods: {
    toggleDarkMode() {
      this.isDarkMode = !this.isDarkMode
    },
    toggleInstructions() {
      this.showInstructions = !this.showInstructions
    },
    
    // Обработчики событий от компонента Employee
    handleSalaryIncrease(employeeId, amount) {
      const employee = this.employees.find(emp => emp.id === employeeId)
      if (employee) {
        employee.salary += amount
        console.log(`Зарплата сотрудника ${employee.name} увеличена на ${amount} руб.`)
      }
    },
    
    handleSkillsUpdate(employeeId, updatedSkills) {
      const employee = this.employees.find(emp => emp.id === employeeId)
      if (employee) {
        employee.skills = updatedSkills
        console.log(`Навыки сотрудника ${employee.name} обновлены`)
      }
    },
    
    // Добавление нового сотрудника
    addNewEmployee() {
      if (this.newEmployee.name.trim() && this.newEmployee.surname.trim()) {
        const newId = this.employees.length > 0 
          ? Math.max(...this.employees.map(e => e.id)) + 1 
          : 1
        
        this.employees.push({
          id: newId,
          name: this.newEmployee.name.trim(),
          surname: this.newEmployee.surname.trim(),
          age: this.newEmployee.age,
          position: this.newEmployee.position,
          salary: this.newEmployee.salary,
          experience: this.newEmployee.experience,
          department: this.newEmployee.department,
          skills: [...this.newEmployee.skills]
        })
        
        // Сброс формы
        this.newEmployee = {
          name: '',
          surname: '',
          age: 25,
          position: 'Junior Developer',
          salary: 50000,
          experience: 1,
          department: 'Разработка',
          skills: []
        }
        
        console.log(`Добавлен новый сотрудник: ${this.newEmployee.name} ${this.newEmployee.surname}`)
      }
    },
    
    // Удаление сотрудника
    removeEmployee(id) {
      const employee = this.employees.find(emp => emp.id === id)
      if (employee && confirm(`Удалить сотрудника ${employee.name} ${employee.surname}?`)) {
        this.employees = this.employees.filter(emp => emp.id !== id)
        console.log(`Сотрудник ${employee.name} ${employee.surname} удален`)
      }
    },
    
    // Добавление навыка в форму
    addSkillToForm() {
      const skill = prompt('Введите новый навык:')
      if (skill && skill.trim() !== '') {
        this.newEmployee.skills.push(skill.trim())
      }
    },
    
    // Удаление навыка из формы
    removeSkillFromForm(index) {
      this.newEmployee.skills.splice(index, 1)
    }
  },
  computed: {
    currentYear() {
      return new Date().getFullYear()
    },
    totalEmployees() {
      return this.employees.length
    },
    averageAge() {
      if (this.employees.length === 0) return 0
      const totalAge = this.employees.reduce((sum, emp) => sum + emp.age, 0)
      return Math.round(totalAge / this.employees.length)
    },
    totalSalary() {
      return this.employees.reduce((sum, emp) => sum + emp.salary, 0)
    },
    averageSalary() {
      if (this.employees.length === 0) return 0
      return Math.round(this.totalSalary / this.employees.length)
    },
    
    // Группировка по отделам
    employeesByDepartment() {
      const groups = {}
      this.employees.forEach(emp => {
        if (!groups[emp.department]) {
          groups[emp.department] = []
        }
        groups[emp.department].push(emp)
      })
      return groups
    }
  },
  mounted() {
    console.log('Приложение загружено с сотрудниками:', this.employees)
  }
}
</script>

<template>
  <div id="app" :class="{ 'dark-mode': isDarkMode }">
    <header class="app-header">
      <div class="header-content">
        <div class="logo-section">
          <h1>{{ appTitle }}</h1>
          <p class="company-name">{{ companyName }}</p>
        </div>
        
        <div class="header-controls">
          <button @click="toggleDarkMode" class="btn-mode">
            {{ isDarkMode ? '🌙 Ночной режим' : '☀️ Дневной режим' }}
          </button>
          <button @click="toggleInstructions" class="btn-help">
            {{ showInstructions ? '❌ Скрыть инструкции' : '❓ Показать инструкции' }}
          </button>
        </div>
      </div>
      
      <div class="header-stats">
        <div class="stat-item">
          <span class="stat-value">{{ totalEmployees }}</span>
          <span class="stat-label">Сотрудников</span>
        </div>
        <div class="stat-item">
          <span class="stat-value">{{ averageAge }}</span>
          <span class="stat-label">Средний возраст</span>
        </div>
        <div class="stat-item">
          <span class="stat-value">{{ averageSalary.toLocaleString('ru-RU') }} ₽</span>
          <span class="stat-label">Средняя зарплата</span>
        </div>
        <div class="stat-item">
          <span class="stat-value">{{ currentYear }}</span>
          <span class="stat-label">Год</span>
        </div>
      </div>
    </header>

    <main class="app-main">
      <div class="welcome-section">
        <h2>Система управления сотрудниками</h2>
        <p>Демонстрация передачи данных через props в Vue.js компоненты</p>
        <div class="stats-banner">
          <span>Всего сотрудников: <strong>{{ totalEmployees }}</strong></span>
          <span>Общий фонд зарплат: <strong>{{ totalSalary.toLocaleString('ru-RU') }} ₽</strong></span>
        </div>
      </div>

      <div v-if="showInstructions" class="instructions">
        <h3>📋 Как передаются данные через props:</h3>
        <ol>
          <li>В родительском компоненте (App.vue) данные передаются как атрибуты:
            <pre><code>&lt;Employee 
  name="Иван"
  surname="Петров" 
  age="28"
  position="Frontend Developer"
/&gt;</code></pre>
          </li>
          <li>В дочернем компоненте (Employee.vue) данные объявляются в секции props:
            <pre><code>props: {
  name: { type: String, required: true },
  surname: { type: String, required: true },
  age: { type: Number, required: true }
}</code></pre>
          </li>
          <li>В шаблоне дочернего компонента данные выводятся как обычные переменные:
            <pre><code>&lt;div&gt;{{ name }}&lt;/div&gt;
&lt;div&gt;{{ surname }}&lt;/div&gt;
&lt;div&gt;{{ age }} лет&lt;/div&gt;</code></pre>
          </li>
          <li>Props реактивны - при изменении в родителе, обновляются в дочернем компоненте</li>
          <li>Props нельзя изменять напрямую в дочернем компоненте (read-only)</li>
        </ol>
      </div>

      <!-- Форма добавления нового сотрудника -->
      <section class="add-employee-form">
        <h2>Добавить нового сотрудника</h2>
        <div class="form-grid">
          <div class="form-group">
            <label>Имя:</label>
            <input 
              type="text" 
              v-model="newEmployee.name"
              placeholder="Введите имя"
              class="form-input"
            >
          </div>
          
          <div class="form-group">
            <label>Фамилия:</label>
            <input 
              type="text" 
              v-model="newEmployee.surname"
              placeholder="Введите фамилию"
              class="form-input"
            >
          </div>
          
          <div class="form-group">
            <label>Возраст:</label>
            <input 
              type="number" 
              v-model="newEmployee.age"
              min="18"
              max="70"
              class="form-input"
            >
          </div>
          
          <div class="form-group">
            <label>Должность:</label>
            <select v-model="newEmployee.position" class="form-select">
              <option v-for="position in positions" :key="position">
                {{ position }}
              </option>
            </select>
          </div>
          
          <div class="form-group">
            <label>Отдел:</label>
            <select v-model="newEmployee.department" class="form-select">
              <option v-for="dept in departments" :key="dept.id" :value="dept.name">
                {{ dept.name }}
              </option>
            </select>
          </div>
          
          <div class="form-group">
            <label>Зарплата:</label>
            <input 
              type="number" 
              v-model="newEmployee.salary"
              min="30000"
              step="5000"
              class="form-input"
            >
          </div>
          
          <div class="form-group">
            <label>Опыт (лет):</label>
            <input 
              type="number" 
              v-model="newEmployee.experience"
              min="0"
              max="50"
              class="form-input"
            >
          </div>
          
          <div class="form-group full-width">
            <div class="skills-section">
              <label>Навыки:</label>
              <button type="button" @click="addSkillToForm" class="btn-add-skill-form">
                + Добавить навык
              </button>
            </div>
            <div class="skills-list-form">
              <span 
                v-for="(skill, index) in newEmployee.skills" 
                :key="index"
                class="skill-tag-form"
              >
                {{ skill }}
                <button @click="removeSkillFromForm(index)" class="remove-skill-btn">
                  ×
                </button>
              </span>
              <span v-if="newEmployee.skills.length === 0" class="no-skills">
                Навыки не добавлены
              </span>
            </div>
          </div>
          
          <div class="form-group full-width">
            <button @click="addNewEmployee" class="btn-submit">
              Добавить сотрудника
            </button>
          </div>
        </div>
      </section>

      <!-- Список всех сотрудников -->
      <section class="employees-list">
        <h2>Список сотрудников ({{ totalEmployees }})</h2>
        
        <div class="employees-grid">
          <!-- Передаем данные каждому компоненту Employee через props -->
          <div 
            v-for="employee in employees" 
            :key="employee.id"
            class="employee-wrapper"
          >
            <div class="employee-card-header">
              <h3>{{ employee.name }} {{ employee.surname }}</h3>
              <button 
                @click="removeEmployee(employee.id)" 
                class="btn-remove-employee"
                title="Удалить сотрудника"
              >
                ×
              </button>
            </div>
            
            <!-- Компонент Employee с передачей props -->
            <Employee 
              :name="employee.name"
              :surname="employee.surname"
              :age="employee.age"
              :position="employee.position"
              :salary="employee.salary"
              :experience="employee.experience"
              :department="employee.department"
              :skills="employee.skills"
              @salary-increase="(amount) => handleSalaryIncrease(employee.id, amount)"
              @update-skills="(updatedSkills) => handleSkillsUpdate(employee.id, updatedSkills)"
            />
          </div>
        </div>
      </section>

      <!-- Статистика по отделам -->
      <section class="departments-stats">
        <h2>Статистика по отделам</h2>
        <div class="departments-grid">
          <div 
            v-for="(deptEmployees, deptName) in employeesByDepartment" 
            :key="deptName"
            class="dept-card"
            :style="{ 
              borderColor: departments.find(d => d.name === deptName)?.color || '#6B7280'
            }"
          >
            <h3>{{ deptName }}</h3>
            <div class="dept-stats">
              <div class="dept-stat">
                <span class="dept-stat-value">{{ deptEmployees.length }}</span>
                <span class="dept-stat-label">сотрудников</span>
              </div>
              <div class="dept-stat">
                <span class="dept-stat-value">
                  {{ Math.round(deptEmployees.reduce((sum, e) => sum + e.salary, 0) / deptEmployees.length).toLocaleString('ru-RU') }} ₽
                </span>
                <span class="dept-stat-label">средняя зарплата</span>
              </div>
              <div class="dept-stat">
                <span class="dept-stat-value">
                  {{ Math.round(deptEmployees.reduce((sum, e) => sum + e.age, 0) / deptEmployees.length) }}
                </span>
                <span class="dept-stat-label">средний возраст</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Демонстрация props -->
      <section class="props-demo">
        <h2>Демонстрация передачи props</h2>
        <div class="demo-example">
          <h3>Пример использования:</h3>
          <div class="code-example">
            <pre><code>// Родительский компонент передает данные:
&lt;Employee 
  :name="'Иван'"
  :surname="'Петров'" 
  :age="28"
  :position="'Frontend Developer'"
  :salary="120000"
  :experience="5"
  :department="'Разработка'"
  :skills="['Vue.js', 'JavaScript', 'HTML/CSS']"
/&gt;</code></pre>
            
            <pre><code>// Дочерний компонент принимает props:
export default {
  props: {
    name: { type: String, required: true },
    surname: { type: String, required: true },
    age: { type: Number, required: true },
    position: { type: String, default: 'Сотрудник' },
    salary: { type: Number, default: 50000 },
    experience: { type: Number, default: 1 },
    department: { type: String, default: 'Общий отдел' },
    skills: { type: Array, default: () => [] }
  }
}</code></pre>
          </div>
        </div>
      </section>
    </main>

    <footer class="app-footer">
      <div class="footer-content">
        <div class="footer-info">
          <p>© {{ currentYear }} {{ companyName }}. Все права защищены.</p>
          <p>Демонстрация работы с props в Vue.js</p>
        </div>
        <div class="footer-stats">
          <p>Всего сотрудников: {{ totalEmployees }}</p>
          <p>Общий фонд зарплат: {{ totalSalary.toLocaleString('ru-RU') }} ₽</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
  line-height: 1.6;
  background-color: #f8fafc;
  color: #1f2937;
  transition: background-color 0.3s, color 0.3s;
}

#app.dark-mode {
  background-color: #111827;
  color: #f3f4f6;
}

/* Header Styles */
.app-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 2rem 1.5rem;
  border-radius: 0 0 20px 20px;
  margin-bottom: 2rem;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.logo-section h1 {
  font-size: 2.5rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
}

.company-name {
  font-size: 1.1rem;
  opacity: 0.9;
}

.header-controls {
  display: flex;
  gap: 1rem;
}

.btn-mode, .btn-help {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 10px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
  background-color: rgba(255, 255, 255, 0.2);
  color: white;
  font-size: 0.95rem;
}

.btn-mode:hover, .btn-help:hover {
  background-color: rgba(255, 255, 255, 0.3);
  transform: translateY(-2px);
}

.header-stats {
  display: flex;
  justify-content: center;
  gap: 3rem;
  margin-top: 1.5rem;
  flex-wrap: wrap;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.stat-value {
  font-size: 2.5rem;
  font-weight: 800;
}

.stat-label {
  font-size: 0.9rem;
  opacity: 0.9;
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* Main Content */
.app-main {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 1.5rem 3rem;
}

.welcome-section {
  text-align: center;
  margin-bottom: 3rem;
  padding: 2rem;
  background-color: white;
  border-radius: 15px;
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.08);
}

.dark-mode .welcome-section {
  background-color: #1f2937;
}

.welcome-section h2 {
  color: #4f46e5;
  margin-bottom: 1rem;
  font-size: 2rem;
}

.dark-mode .welcome-section h2 {
  color: #818cf8;
}

.stats-banner {
  display: flex;
  justify-content: center;
  gap: 3rem;
  margin-top: 1.5rem;
  font-size: 1.1rem;
}

.stats-banner strong {
  color: #10b981;
}

.dark-mode .stats-banner strong {
  color: #34d399;
}

/* Instructions */
.instructions {
  background-color: #f0f9ff;
  border-left: 4px solid #0ea5e9;
  padding: 1.5rem;
  border-radius: 10px;
  margin-bottom: 2rem;
}

.dark-mode .instructions {
  background-color: #1e3a8a;
  border-left-color: #38bdf8;
}

.instructions h3 {
  color: #0369a1;
  margin-bottom: 1rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.dark-mode .instructions h3 {
  color: #7dd3fc;
}

.instructions ol {
  margin-left: 1.5rem;
  margin-bottom: 1rem;
}

.instructions li {
  margin-bottom: 1rem;
  padding: 1rem;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e5e7eb;
}

.dark-mode .instructions li {
  background-color: #1e293b;
  border-color: #374151;
}

.instructions pre {
  margin: 0.5rem 0;
  padding: 1rem;
  background-color: #1f2937;
  color: #e5e7eb;
  border-radius: 6px;
  overflow-x: auto;
  font-family: 'Courier New', monospace;
  font-size: 0.9rem;
  border: 1px solid #374151;
}

.instructions code {
  font-family: 'Courier New', monospace;
}

/* Form Styles */
.add-employee-form {
  background-color: white;
  border-radius: 15px;
  padding: 2rem;
  margin-bottom: 3rem;
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.08);
}

.dark-mode .add-employee-form {
  background-color: #1f2937;
}

.add-employee-form h2 {
  color: #7c3aed;
  margin-bottom: 1.5rem;
}

.dark-mode .add-employee-form h2 {
  color: #a78bfa;
}

.form-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-group.full-width {
  grid-column: 1 / -1;
}

.form-group label {
  margin-bottom: 0.5rem;
  font-weight: 600;
  color: #4b5563;
}

.dark-mode .form-group label {
  color: #d1d5db;
}

.form-input, .form-select {
  padding: 0.75rem 1rem;
  border: 2px solid #e5e7eb;
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.3s;
  background-color: white;
  color: #1f2937;
}

.dark-mode .form-input, .dark-mode .form-select {
  background-color: #374151;
  border-color: #4b5563;
  color: #f3f4f6;
}

.form-input:focus, .form-select:focus {
  outline: none;
  border-color: #6366f1;
}

.skills-section {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.5rem;
}

.btn-add-skill-form {
  background-color: #3b82f6;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  cursor: pointer;
  font-size: 0.9rem;
  transition: background-color 0.3s;
}

.btn-add-skill-form:hover {
  background-color: #2563eb;
}

.skills-list-form {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  min-height: 50px;
  padding: 0.75rem;
  border: 2px solid #e5e7eb;
  border-radius: 8px;
  background-color: #f9fafb;
}

.dark-mode .skills-list-form {
  background-color: #374151;
  border-color: #4b5563;
}

.skill-tag-form {
  background-color: #dbeafe;
  color: #1e40af;
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
}

.dark-mode .skill-tag-form {
  background-color: #1e3a8a;
  color: #93c5fd;
}

.remove-skill-btn {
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
}

.remove-skill-btn:hover {
  background-color: rgba(239, 68, 68, 0.2);
}

.no-skills {
  color: #9ca3af;
  font-style: italic;
}

.btn-submit {
  background: linear-gradient(135deg, #10b981 0%, #059669 100%);
  color: white;
  border: none;
  padding: 1rem 2rem;
  border-radius: 10px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
  width: 100%;
}

.btn-submit:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 25px rgba(16, 185, 129, 0.3);
}

/* Employees List */
.employees-list {
  margin-bottom: 3rem;
}

.employees-list h2 {
  color: #059669;
  margin-bottom: 1.5rem;
}

.dark-mode .employees-list h2 {
  color: #34d399;
}

.employees-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(450px, 1fr));
  gap: 2rem;
}

.employee-wrapper {
  background-color: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s;
}

.dark-mode .employee-wrapper {
  background-color: #1f2937;
}

.employee-wrapper:hover {
  transform: translateY(-5px);
}

.employee-card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.5rem;
  background-color: #f3f4f6;
  border-bottom: 1px solid #e5e7eb;
}

.dark-mode .employee-card-header {
  background-color: #374151;
  border-bottom-color: #4b5563;
}

.employee-card-header h3 {
  margin: 0;
  color: #1f2937;
}

.dark-mode .employee-card-header h3 {
  color: #f3f4f6;
}

.btn-remove-employee {
  background: none;
  border: none;
  color: #ef4444;
  font-size: 1.5rem;
  cursor: pointer;
  width: 30px;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: background-color 0.3s;
}

.btn-remove-employee:hover {
  background-color: rgba(239, 68, 68, 0.2);
}

/* Departments Stats */
.departments-stats {
  margin-bottom: 3rem;
}

.departments-stats h2 {
  color: #dc2626;
  margin-bottom: 1.5rem;
}

.dark-mode .departments-stats h2 {
  color: #f87171;
}

.departments-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.5rem;
}

.dept-card {
  background-color: white;
  border-radius: 12px;
  padding: 1.5rem;
  border-top: 4px solid;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.dark-mode .dept-card {
  background-color: #1f2937;
}

.dept-card h3 {
  margin-top: 0;
  margin-bottom: 1rem;
  color: #1f2937;
}

.dark-mode .dept-card h3 {
  color: #f3f4f6;
}

.dept-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}

.dept-stat {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.dept-stat-value {
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 0.25rem;
}

.dept-stat-label {
  font-size: 0.8rem;
  color: #6b7280;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.dark-mode .dept-stat-label {
  color: #9ca3af;
}

/* Props Demo */
.props-demo {
  background-color: white;
  border-radius: 15px;
  padding: 2rem;
  margin-bottom: 3rem;
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.08);
}

.dark-mode .props-demo {
  background-color: #1f2937;
}

.props-demo h2 {
  color: #f59e0b;
  margin-bottom: 1rem;
}

.dark-mode .props-demo h2 {
  color: #fbbf24;
}

.demo-example h3 {
  color: #4b5563;
  margin-bottom: 1rem;
}

.dark-mode .demo-example h3 {
  color: #d1d5db;
}

.code-example {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 1.5rem;
}

.code-example pre {
  margin: 0;
  padding: 1.5rem;
  background-color: #1f2937;
  color: #e5e7eb;
  border-radius: 8px;
  overflow-x: auto;
  font-family: 'Courier New', monospace;
  font-size: 0.9rem;
  border: 1px solid #374151;
  min-height: 200px;
}

.code-example code {
  font-family: 'Courier New', monospace;
}

/* Footer */
.app-footer {
  background-color: #1f2937;
  color: white;
  padding: 3rem 1.5rem;
  border-radius: 20px 20px 0 0;
  margin-top: 3rem;
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 2rem;
}

.footer-info p {
  margin-bottom: 0.5rem;
  opacity: 0.9;
}

.footer-stats p {
  margin-bottom: 0.5rem;
  opacity: 0.9;
  font-size: 0.95rem;
}

/* Responsive Design */
@media (max-width: 768px) {
  .header-content {
    flex-direction: column;
    text-align: center;
  }
  
  .header-stats {
    gap: 2rem;
  }
  
  .stat-value {
    font-size: 2rem;
  }
  
  .welcome-section h2 {
    font-size: 1.5rem;
  }
  
  .stats-banner {
    flex-direction: column;
    gap: 1rem;
  }
  
  .employees-grid {
    grid-template-columns: 1fr;
  }
  
  .form-grid {
    grid-template-columns: 1fr;
  }
  
  .code-example {
    grid-template-columns: 1fr;
  }
  
  .footer-content {
    flex-direction: column;
    text-align: center;
  }
}

@media (max-width: 480px) {
  .employees-grid {
    grid-template-columns: 1fr;
  }
  
  .employee-wrapper {
    margin: 0 -1rem;
    border-radius: 0;
  }
}
</style>