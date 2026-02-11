<script>
import Employee from './components/Employee.vue'

export default {
  name: 'App',
  components: {
    Employee
  },
  data() {
    return {
      appTitle: 'Дом Hermès • Ателье мастеров',
      companyName: 'HERMÈS PARIS',
      isDarkMode: false,
      showInstructions: true,
      
      // ============================================
      // ЗАДАНИЕ №1 ⊗jsvuPmCmLC
      // Массив с данными работников для создания компонентов Employee
      // ============================================
      users: [
        {
          id: 1,
          name: 'Жан-Пьер',
          salary: 4500,
          age: 42,
          surname: 'Леброн',
          experienceYears: 18,
          workshop: 'Ателье Фобур Сент-Оноре',
          status: 'Активен',
          specialization: 'Мастер-кожевенник',
          birkinsCompleted: 128,
          specializations: ['Ручная строчка', 'Работа с экзотической кожей', 'Создание фурнитуры'],
          materials: ['Крокодиловая кожа Niloticus', 'Кожа Togo', 'Кожа Epsom'],
          techniques: ['Слепая строчка', 'Полировка краев', 'Установка замков'],
          completedBirkins: [
            'Birkin 30, Togo, Gold',
            'Birkin 35, Clemence, Noir',
            'Birkin 25, Crocodile, Rouge H'
          ]
        },
        {
          id: 2,
          name: 'Мари-Клэр',
          salary: 5200,
          age: 38,
          surname: 'Лоран',
          experienceYears: 15,
          workshop: 'Ателье Севр',
          status: 'Активен',
          specialization: 'Эксперт по фурнитуре',
          birkinsCompleted: 156,
          specializations: ['Шелковая подкладка', 'Декоративная строчка', 'Аксессуары'],
          materials: ['Шелк Twill', 'Кожа Swift', 'Кожа Chèvre'],
          techniques: ['Ручная вышивка', 'Аппликация', 'Плетение'],
          completedBirkins: [
            'Birkin 25, Swift, Rose Azalée',
            'Birkin 30, Chèvre, Mauve Sylvestre',
            'Kelly 25, Togo, Craie'
          ]
        },
        {
          id: 3,
          name: 'Филипп',
          salary: 6100,
          age: 55,
          surname: 'Дюпон',
          experienceYears: 28,
          workshop: 'Ателье Пасси',
          status: 'В отпуске',
          specialization: 'Мастер экзотических кож',
          birkinsCompleted: 203,
          specializations: ['Работа с жесткой кожей', 'Создание каркасов', 'Реставрация'],
          materials: ['Кожа Box Calf', 'Кожа Barenia', 'Кожа аллигатора Porosus'],
          techniques: ['Формовка кожи', 'Ручная гравировка', 'Инкрустация'],
          completedBirkins: [
            'Birkin 40, Barenia, Natural',
            'Birkin 30, Box Calf, Black',
            'Birkin 25, Crocodile Porosus, Noir',
            'Kelly 32, Evercolor, Bleu Nuit'
          ]
        }
      ],
      
      // Коллекция мастеров Hermès
      artisans: [
        {
          id: 1,
          artisanName: 'Жан-Пьер',
          artisanSurname: 'Леброн',
          age: 42,
          experienceYears: 18,
          salary: 4500,
          workshop: 'Ателье Фобур Сент-Оноре',
          status: 'Активен',
          specializations: ['Ручная строчка', 'Работа с экзотической кожей', 'Создание фурнитуры'],
          materials: ['Крокодиловая кожа Niloticus', 'Кожа Togo', 'Кожа Epsom'],
          techniques: ['Слепая строчка', 'Полировка краев', 'Установка замков'],
          completedBirkins: [
            'Birkin 30, Togo, Gold',
            'Birkin 35, Clemence, Noir',
            'Birkin 25, Crocodile, Rouge H'
          ]
        },
        {
          id: 2,
          artisanName: 'Мари-Клэр',
          artisanSurname: 'Лоран',
          age: 38,
          experienceYears: 15,
          salary: 5200,
          workshop: 'Ателье Севр',
          status: 'Активен',
          specializations: ['Шелковая подкладка', 'Декоративная строчка', 'Аксессуары'],
          materials: ['Шелк Twill', 'Кожа Swift', 'Кожа Chèvre'],
          techniques: ['Ручная вышивка', 'Аппликация', 'Плетение'],
          completedBirkins: [
            'Birkin 25, Swift, Rose Azalée',
            'Birkin 30, Chèvre, Mauve Sylvestre',
            'Kelly 25, Togo, Craie'
          ]
        },
        {
          id: 3,
          artisanName: 'Филипп',
          artisanSurname: 'Дюпон',
          age: 55,
          experienceYears: 28,
          salary: 6100,
          workshop: 'Ателье Пасси',
          status: 'В отпуске',
          specializations: ['Работа с жесткой кожей', 'Создание каркасов', 'Реставрация'],
          materials: ['Кожа Box Calf', 'Кожа Barenia', 'Кожа аллигатора Porosus'],
          techniques: ['Формовка кожи', 'Ручная гравировка', 'Инкрустация'],
          completedBirkins: [
            'Birkin 40, Barenia, Natural',
            'Birkin 30, Box Calf, Black',
            'Birkin 25, Crocodile Porosus, Noir',
            'Kelly 32, Evercolor, Bleu Nuit'
          ]
        }
      ],
      
      // Новый мастер
      newArtisan: {
        artisanName: '',
        artisanSurname: '',
        age: 30,
        experienceYears: 5,
        salary: 2800,
        workshop: 'Ателье Париж',
        status: 'Активен',
        specializations: [],
        materials: [],
        techniques: [],
        completedBirkins: []
      },
      
      // Рабочие материалы Hermès
      hermesMaterials: [
        'Кожа Togo',
        'Кожа Clemence',
        'Кожа Epsom',
        'Кожа Swift',
        'Кожа Box Calf',
        'Кожа Barenia',
        'Кожа Chèvre',
        'Кожа Crocodile Niloticus',
        'Кожа Ostrich',
        'Шелк Twill'
      ],
      
      // Техники Hermès
      hermesTechniques: [
        'Слепая строчка',
        'Ручная полировка краев',
        'Формовка кожи',
        'Ручная покраска',
        'Установка замков',
        'Декоративная строчка',
        'Ручная вышивка',
        'Аппликация',
        'Тиснение'
      ],
      
      // Модели Birkin
      birkinModels: [
        'Birkin 25',
        'Birkin 30',
        'Birkin 35',
        'Birkin 40',
        'Kelly 25',
        'Kelly 28',
        'Kelly 32'
      ],
      
      // Цвета Hermès
      hermesColors: [
        'Gold',
        'Noir',
        'Étoupe',
        'Craie',
        'Rouge H',
        'Bleu Nuit',
        'Rose Azalée',
        'Mauve Sylvestre',
        'Jaune Poussin'
      ],
      
      showNewArtisanForm: false,
      selectedArtisan: null,
      
      // Активная вкладка
      activeTab: 'task-demo'
    }
  },
  
  computed: {
    currentYear() {
      return new Date().getFullYear()
    },
    
    // Для задания
    totalUsers() {
      return this.users.length
    },
    
    totalSalaries() {
      return this.users.reduce((sum, user) => sum + user.salary, 0).toLocaleString('fr-FR')
    },
    
    averageAge() {
      const avg = this.users.reduce((sum, user) => sum + user.age, 0) / this.users.length
      return Math.round(avg * 10) / 10
    },
    
    totalBirkins() {
      return this.users.reduce((sum, user) => sum + (user.birkinsCompleted || 0), 0)
    },
    
    // Для галереи
    totalArtisans() {
      return this.artisans.length
    },
    
    totalExperience() {
      return this.artisans.reduce((sum, a) => sum + a.experienceYears, 0)
    },
    
    averageExperience() {
      return this.totalArtisans > 0 ? Math.round(this.totalExperience / this.totalArtisans) : 0
    },
    
    totalArtisanSalary() {
      return this.artisans.reduce((sum, a) => sum + a.salary, 0)
    },
    
    // Статистика по массивам
    arraysStatistics() {
      let totalSpecializations = 0
      let totalMaterials = 0
      let totalTechniques = 0
      let totalBirkins = 0
      
      this.artisans.forEach(a => {
        totalSpecializations += a.specializations.length
        totalMaterials += a.materials.length
        totalTechniques += a.techniques.length
        totalBirkins += a.completedBirkins.length
      })
      
      return {
        totalSpecializations,
        totalMaterials,
        totalTechniques,
        totalBirkins,
        avgSpecializations: (totalSpecializations / this.totalArtisans).toFixed(1),
        avgMaterials: (totalMaterials / this.totalArtisans).toFixed(1),
        avgTechniques: (totalTechniques / this.totalArtisans).toFixed(1),
        avgBirkins: (totalBirkins / this.totalArtisans).toFixed(1)
      }
    },
    
    // Распределение по статусам
    statusDistribution() {
      const statuses = ['Активен', 'В отпуске', 'На обучении', 'Больничный']
      return statuses.map(status => ({
        status,
        count: this.artisans.filter(a => a.status === status).length,
        color: this.getStatusColor(status)
      }))
    }
  },
  
  methods: {
    toggleDarkMode() {
      this.isDarkMode = !this.isDarkMode
    },
    
    toggleInstructions() {
      this.showInstructions = !this.showInstructions
    },
    
    setActiveTab(tab) {
      this.activeTab = tab
    },
    
    getStatusColor(status) {
      const colors = {
        'Активен': '#10b981',
        'В отпуске': '#f59e0b',
        'На обучении': '#3b82f6',
        'Больничный': '#ef4444'
      }
      return colors[status] || '#8b7355'
    },
    
    // Обработчики для задания
    handleTaskViewDetails(artisanInfo) {
      alert(`👨‍🎨 Мастер Birkin ${artisanInfo.fullName || artisanInfo.name}
Уровень: ${artisanInfo.level || 'Мастер'}
Опыт: ${artisanInfo.experience || artisanInfo.experienceYears + ' лет'}
Ателье: ${artisanInfo.workshop || 'Hermès Paris'}`)
    },
    
    handleTaskContactArtisan(contactInfo) {
      alert(`📧 Сообщение отправлено мастеру ${contactInfo.name || contactInfo.fullName}
      
"Ваш заказ на создание эксклюзивной сумки Birkin принят в работу.
Ожидайте окончания через 18-25 часов ручной работы."`)
    },
    
    // Обработчики для галереи
    handleViewDetails(artisanInfo) {
      alert(`👨‍🎨 Мастер ${artisanInfo.fullName}
Уровень: ${artisanInfo.level}
Опыт: ${artisanInfo.experience}
Ателье: ${artisanInfo.workshop}
Статус: ${artisanInfo.status}`)
    },
    
    handleContactArtisan(contactInfo) {
      alert(`📧 Связь с мастером ${contactInfo.name}
Email: ${contactInfo.email || 'artisan@hermes.com'}
Тел: ${contactInfo.phone || '+33 1 40 17 47 17'}`)
    },
    
    // Удаление мастера
    removeArtisan(id) {
      const artisan = this.artisans.find(a => a.id === id)
      if (artisan && confirm(`Удалить мастера ${artisan.artisanName} ${artisan.artisanSurname} из реестра Hermès?`)) {
        this.artisans = this.artisans.filter(a => a.id !== id)
      }
    },
    
    // Добавление нового мастера
    addNewArtisan() {
      if (this.newArtisan.artisanName.trim() && this.newArtisan.artisanSurname.trim()) {
        const newId = this.artisans.length > 0 
          ? Math.max(...this.artisans.map(a => a.id)) + 1 
          : 1
        
        this.artisans.push({
          id: newId,
          artisanName: this.newArtisan.artisanName.trim(),
          artisanSurname: this.newArtisan.artisanSurname.trim(),
          age: this.newArtisan.age,
          experienceYears: this.newArtisan.experienceYears,
          salary: this.newArtisan.salary,
          workshop: this.newArtisan.workshop,
          status: this.newArtisan.status,
          specializations: [...this.newArtisan.specializations],
          materials: [...this.newArtisan.materials],
          techniques: [...this.newArtisan.techniques],
          completedBirkins: [...this.newArtisan.completedBirkins]
        })
        
        // Сброс формы
        this.newArtisan = {
          artisanName: '',
          artisanSurname: '',
          age: 30,
          experienceYears: 5,
          salary: 2800,
          workshop: 'Ателье Париж',
          status: 'Активен',
          specializations: [],
          materials: [],
          techniques: [],
          completedBirkins: []
        }
        
        this.showNewArtisanForm = false
        alert('✅ Новый мастер успешно добавлен в реестр Hermès!')
      }
    },
    
    toggleNewArtisanForm() {
      this.showNewArtisanForm = !this.showNewArtisanForm
    },
    
    // Добавление элемента в массив
    addToArray(arrayName, item) {
      if (item && item.trim() !== '') {
        this.newArtisan[arrayName].push(item.trim())
      }
    },
    
    // Удаление элемента из массива
    removeFromArray(arrayName, index) {
      this.newArtisan[arrayName].splice(index, 1)
    },
    
    // Генерация тестовых данных
    generateTestArtisan() {
      this.newArtisan.specializations = ['Работа с кожей', 'Контроль качества']
      this.newArtisan.materials = ['Кожа Togo', 'Кожа Clemence']
      this.newArtisan.techniques = ['Слепая строчка', 'Полировка краев']
      this.newArtisan.completedBirkins = ['Birkin 30, Togo, Gold']
    },
    
    // Сброс формы
    resetNewArtisanForm() {
      this.newArtisan = {
        artisanName: '',
        artisanSurname: '',
        age: 30,
        experienceYears: 5,
        salary: 2800,
        workshop: 'Ателье Париж',
        status: 'Активен',
        specializations: [],
        materials: [],
        techniques: [],
        completedBirkins: []
      }
    },
    
    // Создание случайного Birkin
    generateRandomBirkin() {
      const model = this.birkinModels[Math.floor(Math.random() * this.birkinModels.length)]
      const material = this.hermesMaterials[Math.floor(Math.random() * this.hermesMaterials.length)]
      const color = this.hermesColors[Math.floor(Math.random() * this.hermesColors.length)]
      return `${model}, ${material}, ${color}`
    }
  },
  
  mounted() {
    console.log('🏭 Ателье Hermès загружено', {
      usersForTask: this.totalUsers,
      artisans: this.totalArtisans
    })
  }
}
</script>

<template>
  <div id="app" :class="{ 'dark-mode': isDarkMode }">
    <!-- Шапка Hermès -->
    <header class="hermes-header">
      <div class="header-container">
        <div class="logo-area">
          <h1 class="main-logo">HERMÈS</h1>
          <p class="logo-subtitle">BIRKIN • PARIS • 1837</p>
        </div>
        
        <div class="header-controls">
          <button @click="toggleDarkMode" class="control-btn">
            {{ isDarkMode ? '☀️' : '🌙' }}
          </button>
          <button @click="toggleInstructions" class="control-btn">
            📘
          </button>
        </div>
      </div>
      
      <div class="header-stats">
        <div class="stat-item">
          <span class="stat-value">{{ totalUsers + totalArtisans }}</span>
          <span class="stat-label">Мастеров</span>
        </div>
        <div class="stat-item">
          <span class="stat-value">{{ totalBirkins + arraysStatistics.totalBirkins }}</span>
          <span class="stat-label">Birkin</span>
        </div>
        <div class="stat-item">
          <span class="stat-value">{{ currentYear }}</span>
          <span class="stat-label">Год</span>
        </div>
      </div>
    </header>

    <main class="main-content">
      <!-- Навигация по вкладкам -->
      <div class="tabs">
        <button 
          @click="setActiveTab('task-demo')" 
          :class="['tab', { 'active': activeTab === 'task-demo' }]"
        >
          📋 Задание №1
          <span class="tab-badge">{{ totalUsers }}</span>
        </button>
        <button 
          @click="setActiveTab('gallery')" 
          :class="['tab', { 'active': activeTab === 'gallery' }]"
        >
          👨‍🎨 Мастера
          <span class="tab-badge">{{ totalArtisans }}</span>
        </button>
        <button 
          @click="setActiveTab('add')" 
          :class="['tab', { 'active': activeTab === 'add' }]"
        >
          ➕ Добавить
        </button>
        <button 
          @click="setActiveTab('stats')" 
          :class="['tab', { 'active': activeTab === 'stats' }]"
        >
          📊 Статистика
        </button>
      </div>

      <!-- ========== ВКЛАДКА 1: ЗАДАНИЕ ========== -->
      <div v-if="activeTab === 'task-demo'" class="tab-content">
        <div class="task-header">
          <div class="task-badge">⊗ jsvuPmCmLC</div>
          <h2 class="task-title">Создание компонентов из массива</h2>
        </div>
        
        <div class="task-description">
          <div class="desc-icon">👜</div>
          <div class="desc-text">
            <strong>Исходный массив users:</strong> 3 мастера Birkin с полными данными<br>
            <strong>Решение:</strong> Цикл <code>v-for</code> создает компоненты Employee и передает данные через props
          </div>
        </div>
        
        <div class="users-stats">
          <div class="stat-card-small">
            <span class="stat-number">{{ totalUsers }}</span>
            <span class="stat-desc">мастера</span>
          </div>
          <div class="stat-card-small">
            <span class="stat-number">€{{ totalSalaries }}</span>
            <span class="stat-desc">фонд</span>
          </div>
          <div class="stat-card-small">
            <span class="stat-number">{{ averageAge }}</span>
            <span class="stat-desc">ср. возраст</span>
          </div>
          <div class="stat-card-small">
            <span class="stat-number">{{ totalBirkins }}</span>
            <span class="stat-desc">Birkin</span>
          </div>
        </div>
        
        <!-- ===== ГЛАВНОЕ: СОЗДАНИЕ КОМПОНЕНТОВ ЧЕРЕЗ v-for ===== -->
        <h3 class="components-title">
          <span class="title-icon">⚙️</span>
          Компоненты Employee из массива users:
        </h3>
        
        <div class="components-grid">
          <div 
            v-for="user in users" 
            :key="'task-' + user.id"
            class="component-wrapper"
          >
            <div class="component-badge">
              <span class="badge-text">Компонент #{{ user.id }} из массива</span>
            </div>
            
            <!-- КОМПОНЕНТ EMPLOYEE С ДАННЫМИ ИЗ МАССИВА -->
            <Employee
              :artisanName="user.name"
              :artisanSurname="user.surname"
              :age="user.age"
              :experienceYears="user.experienceYears"
              :salary="user.salary"
              :workshop="user.workshop"
              :status="user.status"
              :specializations="user.specializations"
              :materials="user.materials"
              :techniques="user.techniques"
              :completedBirkins="user.completedBirkins"
              @view-details="handleTaskViewDetails"
              @contact-artisan="handleTaskContactArtisan"
            />
            
            <div class="component-props">
              <span class="props-label">Передано:</span>
              <div class="props-tags">
                <span class="prop-tag">id: {{ user.id }}</span>
                <span class="prop-tag">name: "{{ user.name }}"</span>
                <span class="prop-tag">salary: €{{ user.salary }}</span>
                <span class="prop-tag">age: {{ user.age }}</span>
              </div>
            </div>
          </div>
        </div>
        
        <!-- Код решения -->
        <div class="code-solution">
          <div class="code-header">
            <span class="code-icon">💻</span>
            <span class="code-title">Код решения:</span>
          </div>
          <pre class="code-block"><code>&lt;div v-for="user in users" :key="user.id"&gt;
  &lt;Employee
    :artisanName="user.name"
    :artisanSurname="user.surname"
    :age="user.age"
    :salary="user.salary"
    :experienceYears="user.experienceYears"
    :specializations="user.specializations"
    :materials="user.materials"
    :techniques="user.techniques"
    :completedBirkins="user.completedBirkins"
  /&gt;
&lt;/div&gt;</code></pre>
        </div>
      </div>

      <!-- ========== ВКЛАДКА 2: ГАЛЕРЕЯ МАСТЕРОВ ========== -->
      <div v-if="activeTab === 'gallery'" class="tab-content">
        <div class="gallery-header">
          <h2 class="section-title">
            👨‍🎨 Мастера Hermès Birkin
            <span class="title-count">({{ totalArtisans }})</span>
          </h2>
        </div>
        
        <div class="artisans-grid">
          <div 
            v-for="artisan in artisans" 
            :key="'artisan-' + artisan.id" 
            class="artisan-card"
          >
            <div class="card-header">
              <h3>{{ artisan.artisanName }} {{ artisan.artisanSurname }}</h3>
              <button 
                @click="removeArtisan(artisan.id)" 
                class="remove-btn"
                title="Удалить"
              >✕</button>
            </div>
            
            <Employee
              :artisanName="artisan.artisanName"
              :artisanSurname="artisan.artisanSurname"
              :age="artisan.age"
              :experienceYears="artisan.experienceYears"
              :salary="artisan.salary"
              :workshop="artisan.workshop"
              :status="artisan.status"
              :specializations="artisan.specializations"
              :materials="artisan.materials"
              :techniques="artisan.techniques"
              :completedBirkins="artisan.completedBirkins"
              @view-details="handleViewDetails"
              @contact-artisan="handleContactArtisan"
            />
          </div>
        </div>
      </div>

      <!-- ========== ВКЛАДКА 3: ДОБАВЛЕНИЕ МАСТЕРА ========== -->
      <div v-if="activeTab === 'add'" class="tab-content">
        <div class="add-header">
          <h2 class="section-title">
            ➕ Добавить нового мастера Birkin
          </h2>
          <button @click="toggleNewArtisanForm" class="toggle-form-btn">
            {{ showNewArtisanForm ? '− Скрыть' : '+ Показать форму' }}
          </button>
        </div>
        
        <div v-if="showNewArtisanForm" class="artisan-form">
          <div class="form-grid">
            <!-- Основные поля -->
            <div class="form-group">
              <label>Имя *</label>
              <input v-model="newArtisan.artisanName" placeholder="Жан-Пьер">
            </div>
            
            <div class="form-group">
              <label>Фамилия *</label>
              <input v-model="newArtisan.artisanSurname" placeholder="Леброн">
            </div>
            
            <div class="form-group">
              <label>Возраст</label>
              <input v-model.number="newArtisan.age" type="number" min="18" max="70">
            </div>
            
            <div class="form-group">
              <label>Опыт (лет)</label>
              <input v-model.number="newArtisan.experienceYears" type="number" min="0">
            </div>
            
            <div class="form-group">
              <label>Зарплата (€)</label>
              <input v-model.number="newArtisan.salary" type="number" min="2000">
            </div>
            
            <div class="form-group">
              <label>Ателье</label>
              <select v-model="newArtisan.workshop">
                <option>Ателье Париж</option>
                <option>Ателье Фобур Сент-Оноре</option>
                <option>Ателье Севр</option>
                <option>Ателье Пасси</option>
                <option>Ателье Birkin</option>
              </select>
            </div>
            
            <div class="form-group">
              <label>Статус</label>
              <select v-model="newArtisan.status">
                <option>Активен</option>
                <option>В отпуске</option>
                <option>На обучении</option>
              </select>
            </div>
          </div>
          
          <!-- Специализации -->
          <div class="array-group">
            <div class="array-header">
              <label>Специализации</label>
              <button @click="addToArray('specializations', prompt('Введите специализацию:'))" class="add-btn">
                + Добавить
              </button>
            </div>
            <div class="array-items">
              <div v-for="(item, i) in newArtisan.specializations" :key="i" class="array-item">
                <span>{{ item }}</span>
                <button @click="removeFromArray('specializations', i)" class="remove-item">×</button>
              </div>
              <span v-if="!newArtisan.specializations.length" class="empty-array">Нет специализаций</span>
            </div>
          </div>
          
          <!-- Материалы -->
          <div class="array-group">
            <div class="array-header">
              <label>Материалы</label>
              <button @click="addToArray('materials', prompt('Введите материал:'))" class="add-btn">
                + Добавить
              </button>
            </div>
            <div class="array-items">
              <div v-for="(item, i) in newArtisan.materials" :key="i" class="array-item">
                <span>{{ item }}</span>
                <button @click="removeFromArray('materials', i)" class="remove-item">×</button>
              </div>
              <span v-if="!newArtisan.materials.length" class="empty-array">Нет материалов</span>
            </div>
          </div>
          
          <!-- Техники -->
          <div class="array-group">
            <div class="array-header">
              <label>Техники</label>
              <button @click="addToArray('techniques', prompt('Введите технику:'))" class="add-btn">
                + Добавить
              </button>
            </div>
            <div class="array-items">
              <div v-for="(item, i) in newArtisan.techniques" :key="i" class="array-item">
                <span>{{ item }}</span>
                <button @click="removeFromArray('techniques', i)" class="remove-item">×</button>
              </div>
              <span v-if="!newArtisan.techniques.length" class="empty-array">Нет техник</span>
            </div>
          </div>
          
          <!-- Завершенные Birkin -->
          <div class="array-group">
            <div class="array-header">
              <label>Завершенные Birkin</label>
              <div class="array-actions">
                <button @click="addToArray('completedBirkins', prompt('Введите модель Birkin:'))" class="add-btn">
                  + Добавить
                </button>
                <button @click="addToArray('completedBirkins', generateRandomBirkin())" class="random-btn">
                  🎲 Случайный
                </button>
              </div>
            </div>
            <div class="array-items">
              <div v-for="(item, i) in newArtisan.completedBirkins" :key="i" class="array-item">
                <span>{{ item }}</span>
                <button @click="removeFromArray('completedBirkins', i)" class="remove-item">×</button>
              </div>
              <span v-if="!newArtisan.completedBirkins.length" class="empty-array">Нет Birkin</span>
            </div>
          </div>
          
          <div class="form-actions">
            <button @click="generateTestArtisan" class="btn-secondary">🧪 Тестовые данные</button>
            <button @click="resetNewArtisanForm" class="btn-secondary">🔄 Сбросить</button>
            <button @click="addNewArtisan" class="btn-primary">✅ Добавить мастера</button>
          </div>
        </div>
      </div>

      <!-- ========== ВКЛАДКА 4: СТАТИСТИКА ========== -->
      <div v-if="activeTab === 'stats'" class="tab-content">
        <h2 class="section-title">📊 Статистика ателье Hermès</h2>
        
        <div class="stats-grid">
          <div class="stat-card">
            <div class="stat-icon">👨‍🎨</div>
            <div class="stat-number-lg">{{ totalArtisans }}</div>
            <div class="stat-label-sm">мастеров в ателье</div>
            <div class="stat-note">+{{ totalUsers }} в задании</div>
          </div>
          
          <div class="stat-card">
            <div class="stat-icon">⏳</div>
            <div class="stat-number-lg">{{ averageExperience }} лет</div>
            <div class="stat-label-sm">средний опыт</div>
            <div class="stat-note">всего {{ totalExperience }} лет</div>
          </div>
          
          <div class="stat-card">
            <div class="stat-icon">👜</div>
            <div class="stat-number-lg">{{ arraysStatistics.totalBirkins }}</div>
            <div class="stat-label-sm">создано Birkin</div>
            <div class="stat-note">{{ arraysStatistics.avgBirkins }} на мастера</div>
          </div>
          
          <div class="stat-card">
            <div class="stat-icon">📚</div>
            <div class="stat-number-lg">{{ arraysStatistics.totalSpecializations }}</div>
            <div class="stat-label-sm">специализаций</div>
            <div class="stat-note">{{ arraysStatistics.avgSpecializations }} в среднем</div>
          </div>
        </div>
        
        <!-- Распределение по статусам -->
        <div class="status-section">
          <h3>Статусы мастеров</h3>
          <div class="status-bars">
            <div v-for="item in statusDistribution" :key="item.status" class="status-bar">
              <div class="status-info">
                <span>{{ item.status }}</span>
                <span class="status-count">{{ item.count }}</span>
              </div>
              <div class="bar-bg">
                <div 
                  class="bar-fill" 
                  :style="{ 
                    width: `${(item.count / totalArtisans) * 100}%`,
                    backgroundColor: item.color
                  }"
                ></div>
              </div>
            </div>
          </div>
        </div>
        
        <!-- Сравнение с заданием -->
        <div class="comparison-section">
          <h3>Сравнение с заданием</h3>
          <table class="comparison-table">
            <tr>
              <th>Параметр</th>
              <th>Галерея</th>
              <th>Задание</th>
              <th>Всего</th>
            </tr>
            <tr>
              <td>Мастера</td>
              <td>{{ totalArtisans }}</td>
              <td>{{ totalUsers }}</td>
              <td>{{ totalArtisans + totalUsers }}</td>
            </tr>
            <tr>
              <td>Опыт (лет)</td>
              <td>{{ totalExperience }}</td>
              <td>{{ users.reduce((s,u) => s + u.experienceYears, 0) }}</td>
              <td>{{ totalExperience + users.reduce((s,u) => s + u.experienceYears, 0) }}</td>
            </tr>
            <tr>
              <td>Birkin</td>
              <td>{{ arraysStatistics.totalBirkins }}</td>
              <td>{{ totalBirkins }}</td>
              <td>{{ arraysStatistics.totalBirkins + totalBirkins }}</td>
            </tr>
          </table>
        </div>
      </div>
    </main>

    <!-- Инструкция (всплывающая) -->
    <div v-if="showInstructions" class="instructions-popup">
      <div class="popup-content">
        <div class="popup-header">
          <h3>📘 Задание ⊗jsvuPmCmLC</h3>
          <button @click="toggleInstructions" class="close-btn">✕</button>
        </div>
        <div class="popup-body">
          <p><strong>Массив users:</strong> 3 работника с данными</p>
          <p><strong>Цикл v-for:</strong> создает компоненты Employee</p>
          <p><strong>Props:</strong> передача artisanName, age, salary и др.</p>
          <p><strong>Результат:</strong> 3 карточки мастеров Birkin</p>
        </div>
      </div>
    </div>

    <!-- Футер -->
    <footer class="footer">
      <div class="footer-content">
        <div class="footer-logo">
          <span class="footer-logo-text">HERMÈS</span>
          <span class="footer-logo-year">BIRKIN</span>
        </div>
        <div class="footer-info">
          <p>Задание №1 ⊗jsvuPmCmLC • Создание компонентов из массива</p>
          <p class="footer-copyright">© {{ currentYear }} Hermès Paris • Vue.js</p>
        </div>
        <div class="footer-stats">
          <span>{{ totalUsers }} в задании</span>
          <span>|</span>
          <span>{{ totalArtisans }} в галерее</span>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
/* Базовые стили */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Cormorant Garamond', 'Times New Roman', serif;
  background: #fcf9f5;
  color: #5d4037;
  line-height: 1.6;
}

#app.dark-mode {
  background: #2c1e12;
  color: #e8d4b2;
}

/* Шапка Hermès */
.hermes-header {
  background: linear-gradient(135deg, #8b7355 0%, #a0522d 100%);
  color: white;
  padding: 1.5rem;
  border-bottom: 3px solid #c9a96e;
}

.header-container {
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.main-logo {
  font-family: 'Playfair Display', serif;
  font-size: 2.5rem;
  font-weight: 700;
  letter-spacing: 2px;
  margin: 0;
}

.logo-subtitle {
  font-size: 0.8rem;
  opacity: 0.9;
  letter-spacing: 1px;
}

.control-btn {
  background: rgba(255,255,255,0.1);
  border: 1px solid rgba(255,255,255,0.3);
  color: white;
  width: 40px;
  height: 40px;
  border-radius: 2px;
  cursor: pointer;
  font-size: 1.2rem;
  transition: all 0.3s;
}

.control-btn:hover {
  background: rgba(255,255,255,0.2);
  transform: translateY(-2px);
}

.header-stats {
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  justify-content: center;
  gap: 3rem;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.stat-value {
  font-family: 'Playfair Display', serif;
  font-size: 2rem;
  font-weight: 700;
  color: #c9a96e;
}

.stat-label {
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  opacity: 0.9;
}

/* Основной контент */
.main-content {
  max-width: 1400px;
  margin: 0 auto;
  padding: 2rem 1.5rem;
}

/* Табы */
.tabs {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 2rem;
  border-bottom: 1px solid #e8d4b2;
  padding-bottom: 0.5rem;
  flex-wrap: wrap;
}

.tab {
  background: none;
  border: none;
  padding: 0.75rem 1.5rem;
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.1rem;
  color: #8b7355;
  cursor: pointer;
  border-radius: 2px;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.tab:hover {
  background: #f8f5f0;
  color: #a0522d;
}

.tab.active {
  background: #8b7355;
  color: white;
}

.tab-badge {
  background: rgba(201,169,110,0.2);
  padding: 0.2rem 0.6rem;
  border-radius: 20px;
  font-size: 0.8rem;
}

.tab.active .tab-badge {
  background: rgba(255,255,255,0.2);
  color: white;
}

/* Контент вкладок */
.tab-content {
  background: white;
  border: 1px solid #e8d4b2;
  border-radius: 8px;
  padding: 2rem;
  margin-bottom: 2rem;
}

.dark-mode .tab-content {
  background: #3d2e24;
  border-color: #5d4037;
}

/* Задание */
.task-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
}

.task-badge {
  background: #c9a96e;
  color: white;
  padding: 0.4rem 1rem;
  font-size: 0.9rem;
  font-weight: 600;
  letter-spacing: 1px;
  border-radius: 2px;
}

.task-title {
  font-family: 'Playfair Display', serif;
  font-size: 1.8rem;
  color: #5d4037;
  margin: 0;
}

.task-description {
  display: flex;
  gap: 1.5rem;
  padding: 1.5rem;
  background: #f8f5f0;
  border-left: 4px solid #c9a96e;
  margin-bottom: 1.5rem;
}

.desc-icon {
  font-size: 2rem;
}

.desc-text {
  font-size: 1rem;
  color: #5d4037;
}

.desc-text code {
  background: white;
  padding: 0.2rem 0.4rem;
  border-radius: 2px;
  border: 1px solid #e8d4b2;
}

.users-stats {
  display: flex;
  gap: 1.5rem;
  margin-bottom: 2rem;
  flex-wrap: wrap;
}

.stat-card-small {
  background: white;
  border: 1px solid #e8d4b2;
  padding: 1rem 1.5rem;
  border-radius: 4px;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.stat-number {
  font-family: 'Playfair Display', serif;
  font-size: 1.8rem;
  font-weight: 700;
  color: #a0522d;
}

.stat-desc {
  font-size: 0.8rem;
  color: #8b7355;
  text-transform: uppercase;
}

.components-title {
  font-family: 'Playfair Display', serif;
  font-size: 1.5rem;
  color: #8b7355;
  margin-bottom: 1.5rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.components-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(480px, 1fr));
  gap: 2rem;
  margin-bottom: 2rem;
}

.component-wrapper {
  background: #fdfaf5;
  border: 1px solid #e8d4b2;
  border-radius: 8px;
  padding: 1rem;
}

.component-badge {
  background: #8b7355;
  color: white;
  padding: 0.3rem 0.8rem;
  font-size: 0.8rem;
  text-align: center;
  margin-bottom: 1rem;
  border-radius: 2px;
}

.component-props {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px dashed #e8d4b2;
}

.props-label {
  display: block;
  font-size: 0.8rem;
  color: #8b7355;
  margin-bottom: 0.5rem;
}

.props-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.prop-tag {
  background: #f8f5f0;
  border: 1px solid #e8d4b2;
  padding: 0.2rem 0.6rem;
  border-radius: 2px;
  font-size: 0.8rem;
  font-family: monospace;
}

.code-solution {
  background: #1f2937;
  border-radius: 6px;
  padding: 1.5rem;
}

.code-header {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 1rem;
  color: #e5e7eb;
}

.code-block {
  margin: 0;
  color: #e5e7eb;
  font-family: monospace;
  font-size: 0.9rem;
  white-space: pre-wrap;
}

/* Галерея мастеров */
.artisans-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(480px, 1fr));
  gap: 2rem;
}

.artisan-card {
  background: white;
  border: 1px solid #e8d4b2;
  border-radius: 8px;
  overflow: hidden;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
  background: #f8f5f0;
  border-bottom: 1px solid #e8d4b2;
}

.card-header h3 {
  font-family: 'Playfair Display', serif;
  color: #5d4037;
  margin: 0;
}

.remove-btn {
  background: none;
  border: none;
  color: #ef4444;
  font-size: 1.2rem;
  cursor: pointer;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.remove-btn:hover {
  background: rgba(239,68,68,0.1);
}

/* Форма */
.artisan-form {
  margin-top: 1.5rem;
}

.form-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
  margin-bottom: 1.5rem;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-group label {
  font-size: 0.8rem;
  font-weight: 600;
  color: #8b7355;
  margin-bottom: 0.3rem;
  text-transform: uppercase;
}

.form-group input,
.form-group select {
  padding: 0.75rem;
  border: 1px solid #e8d4b2;
  border-radius: 2px;
  font-family: inherit;
  font-size: 1rem;
  background: #f8f5f0;
}

.form-group input:focus,
.form-group select:focus {
  outline: none;
  border-color: #c9a96e;
  background: white;
}

.array-group {
  margin-bottom: 1.5rem;
  padding: 1rem;
  border: 1px solid #e8d4b2;
  border-radius: 4px;
}

.array-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.75rem;
}

.array-header label {
  font-weight: 600;
  color: #8b7355;
}

.add-btn {
  background: #10b981;
  color: white;
  border: none;
  padding: 0.3rem 1rem;
  border-radius: 2px;
  cursor: pointer;
}

.random-btn {
  background: #3b82f6;
  color: white;
  border: none;
  padding: 0.3rem 1rem;
  border-radius: 2px;
  cursor: pointer;
  margin-left: 0.5rem;
}

.array-items {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  min-height: 50px;
  padding: 0.75rem;
  background: #f8f5f0;
  border-radius: 4px;
}

.array-item {
  background: white;
  border: 1px solid #e8d4b2;
  padding: 0.3rem 0.8rem;
  border-radius: 2px;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.remove-item {
  background: none;
  border: none;
  color: #ef4444;
  cursor: pointer;
  font-size: 1rem;
  padding: 0 0.2rem;
}

.empty-array {
  color: #8b7355;
  font-style: italic;
  width: 100%;
  text-align: center;
}

.form-actions {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-top: 2rem;
  flex-wrap: wrap;
}

.btn-primary,
.btn-secondary {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 2px;
  font-family: inherit;
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.btn-primary {
  background: #8b7355;
  color: white;
}

.btn-primary:hover {
  background: #a0522d;
  transform: translateY(-2px);
}

.btn-secondary {
  background: white;
  color: #8b7355;
  border: 2px solid #8b7355;
}

.btn-secondary:hover {
  background: #f8f5f0;
  transform: translateY(-2px);
}

/* Статистика */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.stat-card {
  background: #f8f5f0;
  border: 1px solid #e8d4b2;
  border-radius: 4px;
  padding: 1.5rem;
  text-align: center;
}

.stat-icon {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
}

.stat-number-lg {
  font-family: 'Playfair Display', serif;
  font-size: 2.2rem;
  font-weight: 700;
  color: #a0522d;
}

.stat-label-sm {
  font-size: 0.8rem;
  color: #8b7355;
  text-transform: uppercase;
  margin: 0.25rem 0;
}

.stat-note {
  font-size: 0.8rem;
  color: #8b7355;
  font-style: italic;
}

.status-section {
  margin-top: 2rem;
  padding: 1.5rem;
  border: 1px solid #e8d4b2;
  border-radius: 4px;
}

.status-section h3 {
  font-family: 'Playfair Display', serif;
  color: #5d4037;
  margin-bottom: 1rem;
}

.status-bars {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.status-bar {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.status-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  min-width: 150px;
}

.status-count {
  font-weight: 600;
  color: #a0522d;
}

.bar-bg {
  flex: 1;
  height: 12px;
  background: #f0e8dc;
  border-radius: 6px;
  overflow: hidden;
}

.bar-fill {
  height: 100%;
  border-radius: 6px;
  transition: width 0.8s ease;
}

.comparison-section {
  margin-top: 2rem;
}

.comparison-table {
  width: 100%;
  border-collapse: collapse;
  border: 1px solid #e8d4b2;
}

.comparison-table th,
.comparison-table td {
  padding: 0.75rem 1rem;
  border: 1px solid #e8d4b2;
  text-align: left;
}

.comparison-table th {
  background: #8b7355;
  color: white;
}

.comparison-table tr:nth-child(even) {
  background: #f8f5f0;
}

/* Инструкция */
.instructions-popup {
  position: fixed;
  bottom: 2rem;
  right: 2rem;
  width: 300px;
  background: white;
  border: 1px solid #c9a96e;
  border-radius: 8px;
  box-shadow: 0 8px 25px rgba(0,0,0,0.1);
  z-index: 1000;
}

.popup-content {
  padding: 1.5rem;
}

.popup-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding-bottom: 0.5rem;
  border-bottom: 1px solid #e8d4b2;
}

.popup-header h3 {
  font-family: 'Playfair Display', serif;
  color: #8b7355;
  margin: 0;
}

.close-btn {
  background: none;
  border: none;
  font-size: 1.2rem;
  cursor: pointer;
  color: #8b7355;
}

.popup-body p {
  margin-bottom: 0.5rem;
  color: #5d4037;
}

/* Футер */
.footer {
  background: linear-gradient(135deg, #8b7355 0%, #a0522d 100%);
  color: white;
  padding: 2rem 1.5rem;
  margin-top: 2rem;
  border-top: 3px solid #c9a96e;
}

.footer-content {
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}

.footer-logo-text {
  font-family: 'Playfair Display', serif;
  font-size: 1.8rem;
  font-weight: 700;
  letter-spacing: 2px;
}

.footer-logo-year {
  display: block;
  font-size: 0.8rem;
  opacity: 0.8;
}

.footer-info {
  text-align: center;
}

.footer-copyright {
  font-size: 0.8rem;
  opacity: 0.7;
  margin-top: 0.5rem;
}

.footer-stats {
  display: flex;
  gap: 1rem;
  font-size: 0.9rem;
}

/* Адаптивность */
@media (max-width: 768px) {
  .components-grid,
  .artisans-grid {
    grid-template-columns: 1fr;
  }
  
  .footer-content {
    flex-direction: column;
    text-align: center;
  }
  
  .status-bar {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .status-info {
    min-width: 100%;
  }
}

@media (max-width: 480px) {
  .task-header {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .task-title {
    font-size: 1.5rem;
  }
  
  .users-stats {
    justify-content: center;
  }
  
  .form-actions {
    flex-direction: column;
  }
  
  .btn-primary,
  .btn-secondary {
    width: 100%;
    justify-content: center;
  }
}
</style>