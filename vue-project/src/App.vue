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
      showBirkinChallenge: false,
      
      // Коллекция мастеров Hermès
      artisans: [
        {
          id: 1,
          artisanName: 'Жан-Пьер',
          artisanSurname: 'Леброн',
          age: 52,
          experienceYears: 28,
          salary: 250000,
          workshop: 'Ателье Фобур Сент-Оноре',
          status: 'Активен',
          specializations: ['Ручная строчка', 'Работа с экзотической кожей', 'Создание фурнитуры', 'Контроль качества'],
          materials: ['Крокодиловая кожа Niloticus', 'Кожа Togo', 'Кожа Epsom', 'Кожа Clemence', 'Страусиная кожа'],
          techniques: ['Слепая строчка', 'Полировка краев', 'Установка замков', 'Тиснение', 'Ручная покраска'],
          completedBirkins: [
            'Birkin 30, Togo, Gold',
            'Birkin 35, Clemence, Noir',
            'Birkin 25, Crocodile, Rouge H',
            'Kelly 28, Epsom, Étoupe',
            'Birkin 30, Ostrich, Blue Jean'
          ]
        },
        {
          id: 2,
          artisanName: 'Мари',
          artisanSurname: 'Лоран',
          age: 38,
          experienceYears: 15,
          salary: 180000,
          workshop: 'Ателье Севр',
          status: 'Активен',
          specializations: ['Шелковая подкладка', 'Декоративная строчка', 'Создание ремней', 'Аксессуары'],
          materials: ['Шелк Twill', 'Кожа Swift', 'Кожа Chèvre', 'Велюр', 'Кашемир'],
          techniques: ['Ручная вышивка', 'Аппликация', 'Плетение', 'Декоративная перфорация'],
          completedBirkins: [
            'Birkin 25, Swift, Rose Azalée',
            'Birkin 30, Chèvre, Mauve Sylvestre',
            'Kelly 25, Togo, Craie',
            'Birkin 35, Veau Doblis, Graphite'
          ]
        },
        {
          id: 3,
          artisanName: 'Пьер',
          artisanSurname: 'Дюпон',
          age: 45,
          experienceYears: 22,
          salary: 220000,
          workshop: 'Ателье Пасси',
          status: 'В отпуске',
          specializations: ['Работа с жесткой кожей', 'Создание каркасов', 'Металлическая фурнитура', 'Реставрация'],
          materials: ['Кожа Box Calf', 'Кожа Barenia', 'Кожа Evercolor', 'Латунь', 'Палладий'],
          techniques: ['Формовка кожи', 'Пайка металла', 'Чернение серебра', 'Реставрация антиквариата'],
          completedBirkins: [
            'Birkin 40, Barenia, Natural',
            'Birkin 30, Box Calf, Black',
            'Kelly 32, Evercolor, Bleu Nuit',
            'Birkin 35, Togo, Gold'
          ]
        },
        {
          id: 4,
          artisanName: 'Софи',
          artisanSurname: 'Бернар',
          age: 29,
          experienceYears: 6,
          salary: 120000,
          workshop: 'Ателье Сен-Жермен',
          status: 'На обучении',
          specializations: ['Контроль качества кожи', 'Подготовка деталей', 'Вспомогательные операции'],
          materials: ['Кожа Togo', 'Кожа Clemence', 'Кожа Epsom', 'Нитки Fil au Chinois'],
          techniques: ['Резка кожи', 'Скругление углов', 'Подготовка ниток', 'Чистовая обработка'],
          completedBirkins: [
            'Birkin 30, Togo, Étoupe',
            'Birkin 25, Clemence, Rouge Casaque'
          ]
        },
        {
          id: 5,
          artisanName: 'Люк',
          artisanSurname: 'Мартен',
          age: 60,
          experienceYears: 35,
          salary: 280000,
          workshop: 'Ателье Вандом',
          status: 'Активен',
          specializations: ['Создание эксклюзивных моделей', 'Обучение мастеров', 'Разработка новых техник', 'Исторические техники'],
          materials: ['Кожа аллигатора Porosus', 'Кожа страуса', 'Ящеричная кожа', 'Шагрень', 'Перламутр'],
          techniques: ['Ручная гравировка', 'Инкрустация', 'Золочение', 'Историческая реконструкция'],
          completedBirkins: [
            'Birkin 25, Crocodile Porosus, Noir',
            'Birkin 30, Ostrich, Rouge Vif',
            'Birkin Sellier, Box Calf, Blanc',
            'Birkin 35, Shagreen, Vert Vertigo',
            'Kelly 28, Lizard, Jaune Poussin'
          ]
        }
      ],
      
      // ============================================
      // ЗАДАНИЕ №1 ⊗jsvuPmCmEE
      // Массив мастеров для демонстрации передачи функций
      // ============================================
      birkinMasters: [
        {
          id: 101,
          name: 'Антуан',
          surname: 'Руссо',
          title: 'Мастер-шеф Birkin',
          signature: 'AR-1837',
          expertise: 'Эксклюзивные модели',
          birkinCount: 215
        },
        {
          id: 102,
          name: 'Изабель',
          surname: 'Моро',
          title: 'Старший мастер',
          signature: 'IM-1845',
          expertise: 'Экзотические кожи',
          birkinCount: 178
        },
        {
          id: 103,
          name: 'Клод',
          surname: 'Дюбуа',
          title: 'Мастер реставрации',
          signature: 'CD-1862',
          expertise: 'Винтажные модели',
          birkinCount: 92
        }
      ],
      
      // История действий
      actionHistory: [],
      
      // Результаты вызова функций
      functionResults: [],
      
      // Новый мастер
      newArtisan: {
        artisanName: '',
        artisanSurname: '',
        age: 30,
        experienceYears: 5,
        salary: 100000,
        workshop: 'Ателье Париж',
        status: 'Активен',
        specializations: [],
        materials: [],
        techniques: [],
        completedBirkins: []
      },
      
      // Рабочие материалы Hermès
      hermesMaterials: [
        'Кожа Togo (козья)',
        'Кожа Clemence (телячья)',
        'Кожа Epsom (телячья)',
        'Кожа Swift (телячья)',
        'Кожа Box Calf (телячья)',
        'Кожа Barenia (телячья)',
        'Кожа Chèvre (козья)',
        'Кожа Crocodile Niloticus',
        'Кожа Crocodile Porosus',
        'Кожа Ostrich (страусиная)',
        'Кожа Lizard (ящеричная)',
        'Шелк Twill',
        'Кашемир',
        'Велюр'
      ],
      
      // Техники Hermès
      hermesTechniques: [
        'Слепая строчка (saddle stitch)',
        'Ручная полировка краев',
        'Формовка кожи',
        'Ручная покраска',
        'Установка замков',
        'Создание фурнитуры',
        'Декоративная строчка',
        'Ручная вышивка',
        'Аппликация',
        'Тиснение',
        'Гравировка металла',
        'Реставрация'
      ],
      
      // Модели Birkin
      birkinModels: [
        'Birkin 25',
        'Birkin 30',
        'Birkin 35',
        'Birkin 40',
        'Birkin 45',
        'Kelly 25',
        'Kelly 28',
        'Kelly 32',
        'Kelly 35',
        'Constance 18',
        'Constance 24'
      ],
      
      // Цвета Hermès
      hermesColors: [
        'Gold',
        'Noir',
        'Étoupe',
        'Craie',
        'Rouge H',
        'Rouge Casaque',
        'Bleu Nuit',
        'Blue Jean',
        'Vert Vertigo',
        'Rose Azalée',
        'Mauve Sylvestre',
        'Jaune Poussin',
        'Orange Poppy',
        'Rouge Vif',
        'Graphite'
      ],
      
      showNewArtisanForm: false,
      selectedArtisan: null
    }
  },
  
  methods: {
    toggleDarkMode() {
      this.isDarkMode = !this.isDarkMode
    },
    
    toggleInstructions() {
      this.showInstructions = !this.showInstructions
    },
    
    toggleBirkinChallenge() {
      this.showBirkinChallenge = !this.showBirkinChallenge
    },
    
    toggleNewArtisanForm() {
      this.showNewArtisanForm = !this.showNewArtisanForm
    },
    
    // ============================================
    // ЗАДАНИЕ №1 ⊗jsvuPmCmEE
    // ДВЕ ФУНКЦИИ ДЛЯ ПЕРЕДАЧИ В ДОЧЕРНИЙ КОМПОНЕНТ
    // ============================================
    
    /**
     * ФУНКЦИЯ 1: Оценивает мастерство и возвращает уровень
     */
    evaluateMastery(masterData) {
      const { name, surname, title, experience, birkinCount } = masterData
      
      // Создаем сообщение об оценке
      const message = `🔍 ОЦЕНКА МАСТЕРСТВА: ${name} ${surname}
─────────────────────────
📋 Должность: ${title || 'Мастер Hermès'}
⏳ Опыт: ${experience || Math.floor(birkinCount / 10)} лет
👜 Создано Birkin: ${birkinCount || 0}
─────────────────────────
🏆 Уровень: ${this.calculateMasterLevel(birkinCount || 0, experience || 0)}
⭐️ Рекомендация: Достоин звания "Мастер золотые руки"`

      // Добавляем в историю
      this.addToHistory('Оценка мастерства', `${name} ${surname}`, message)
      
      // Возвращаем результат
      return {
        type: 'evaluation',
        master: `${name} ${surname}`,
        level: this.calculateMasterLevel(birkinCount || 0, experience || 0),
        message: message,
        timestamp: new Date().toLocaleTimeString('fr-FR')
      }
    },
    
    /**
     * ФУНКЦИЯ 2: Создает награду для мастера
     */
    createBirkinReward(masterData) {
      const { name, surname, title, birkinCount } = masterData
      
      // Определяем награду
      const rewards = [
        'Золотая игла Hermès',
        'Орден Мастерства Birkin',
        'Премия Совершенства',
        'Знак Почета Дома Hermès',
        'Медаль "Хранитель традиций"'
      ]
      
      const reward = rewards[Math.floor(Math.random() * rewards.length)]
      const certificate = `HRMS-${Math.floor(Math.random() * 10000).toString().padStart(4, '0')}`
      
      // Создаем сообщение о награде
      const message = `🏆 НАГРАЖДЕНИЕ МАСТЕРА
─────────────────────────
👨‍🎨 Мастер: ${name} ${surname}
📜 Звание: ${title || 'Мастер Hermès'}
👜 Создано Birkin: ${birkinCount || 0}
─────────────────────────
🎁 НАГРАДА: ${reward}
📄 Сертификат: ${certificate}
📅 Дата: ${new Date().toLocaleDateString('fr-FR')}
─────────────────────────
✨ От имени Дома Hermès, основанного в 1837 году`

      // Добавляем в историю
      this.addToHistory('Награждение', `${name} ${surname}`, message)
      
      // Возвращаем результат
      return {
        type: 'reward',
        master: `${name} ${surname}`,
        reward: reward,
        certificate: certificate,
        message: message,
        timestamp: new Date().toLocaleTimeString('fr-FR')
      }
    },
    
    /**
     * Вспомогательная функция для расчета уровня мастера
     */
    calculateMasterLevel(birkinCount, experience) {
      const score = (birkinCount * 0.6) + (experience * 2)
      
      if (score >= 150) return 'Мастер-шеф (Высшее мастерство)'
      if (score >= 100) return 'Старший мастер (Искусный)'
      if (score >= 60) return 'Мастер (Опытный)'
      if (score >= 30) return 'Подмастерье (Развивающийся)'
      return 'Ученик (Начинающий)'
    },
    
    /**
     * Добавление записи в историю
     */
    addToHistory(action, master, details) {
      this.actionHistory.unshift({
        id: Date.now(),
        action,
        master,
        details,
        timestamp: new Date().toLocaleTimeString('fr-FR')
      })
      
      // Ограничиваем историю 10 записями
      if (this.actionHistory.length > 10) {
        this.actionHistory.pop()
      }
    },
    
    /**
     * Очистка истории
     */
    clearHistory() {
      this.actionHistory = []
      this.functionResults = []
    },
    
    /**
     * Обработчик результата от дочернего компонента
     */
    handleFunctionResult(result) {
      this.functionResults.unshift(result)
      
      if (this.functionResults.length > 5) {
        this.functionResults.pop()
      }
      
      // Показываем уведомление
      if (result.type === 'evaluation') {
        alert(result.message)
      } else if (result.type === 'reward') {
        alert(result.message)
      }
    },
    
    // Обработчики событий от компонента Employee
    handleViewDetails(artisanInfo) {
      this.selectedArtisan = artisanInfo
      console.log('Детали мастера:', artisanInfo)
      
      // Показываем уведомление в стиле Hermès
      alert(`👨‍🎨 Мастер ${artisanInfo.fullName}
Уровень: ${artisanInfo.level}
Опыт: ${artisanInfo.experience}
Ателье: ${artisanInfo.workshop}
Статус: ${artisanInfo.status}`)
    },
    
    handleContactArtisan(contactInfo) {
      console.log('Контакт мастера:', contactInfo)
      alert(`📧 Связь с ${contactInfo.name}\nEmail: ${contactInfo.email}\nТел: ${contactInfo.phone}`)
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
        this.resetNewArtisanForm()
        this.showNewArtisanForm = false
        
        alert('✅ Новый мастер успешно добавлен в реестр Hermès!')
      }
    },
    
    resetNewArtisanForm() {
      this.newArtisan = {
        artisanName: '',
        artisanSurname: '',
        age: 30,
        experienceYears: 5,
        salary: 100000,
        workshop: 'Ателье Париж',
        status: 'Активен',
        specializations: [],
        materials: [],
        techniques: [],
        completedBirkins: []
      }
    },
    
    // Удаление мастера
    removeArtisan(id) {
      const artisan = this.artisans.find(a => a.id === id)
      if (artisan && confirm(`Удалить мастера ${artisan.artisanName} ${artisan.artisanSurname} из реестра Hermès?`)) {
        this.artisans = this.artisans.filter(a => a.id !== id)
        alert(`🗑️ Мастер ${artisan.artisanName} ${artisan.artisanSurname} удален из реестра`)
      }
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
    
    // Создание случайного Birkin
    generateRandomBirkin() {
      const model = this.birkinModels[Math.floor(Math.random() * this.birkinModels.length)]
      const material = this.hermesMaterials[Math.floor(Math.random() * this.hermesMaterials.length)]
      const color = this.hermesColors[Math.floor(Math.random() * this.hermesColors.length)]
      return `${model}, ${material}, ${color}`
    },
    
    // Получение статистики по статусам
    getStatusCount(status) {
      return this.artisans.filter(a => a.status === status).length
    },
    
    getStatusColor(status) {
      const colors = {
        'Активен': '#10b981',
        'В отпуске': '#f59e0b',
        'На обучении': '#3b82f6',
        'Больничный': '#ef4444'
      }
      return colors[status] || '#8b7355'
    }
  },
  
  computed: {
    currentYear() {
      return new Date().getFullYear()
    },
    
    totalArtisans() {
      return this.artisans.length
    },
    
    totalExperience() {
      return this.artisans.reduce((sum, a) => sum + a.experienceYears, 0)
    },
    
    averageExperience() {
      return this.totalArtisans > 0 ? Math.round(this.totalExperience / this.totalArtisans) : 0
    },
    
    totalSalary() {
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
    
    // Примеры передачи массивов
    arrayExamples() {
      return [
        {
          title: 'Массив специализаций',
          code: `:specializations="['Ручная строчка', 'Работа с кожей']"`,
          description: 'Основные направления работы мастера'
        },
        {
          title: 'Массив материалов',
          code: `:materials="['Кожа Togo', 'Кожа Crocodile']"`,
          description: 'Материалы, с которыми работает мастер'
        },
        {
          title: 'Массив техник',
          code: `:techniques="['Слепая строчка', 'Полировка']"`,
          description: 'Владение профессиональными техниками'
        },
        {
          title: 'Массив завершенных изделий',
          code: `:completedBirkins="['Birkin 30, Togo, Gold']"`,
          description: 'Созданные изделия Birkin'
        }
      ]
    },
    
    // Распределение по статусам
    statusDistribution() {
      const statuses = ['Активен', 'В отпуске', 'На обучении', 'Больничный']
      return statuses.map(status => ({
        status,
        count: this.getStatusCount(status),
        color: this.getStatusColor(status)
      }))
    },
    
    // Мастера по опыту
    experiencedArtisans() {
      return this.artisans.filter(a => a.experienceYears >= 20)
    },
    
    youngArtisans() {
      return this.artisans.filter(a => a.age < 35)
    },
    
    // ============================================
    // ВЫЧИСЛЯЕМЫЕ СВОЙСТВА ДЛЯ ЗАДАНИЯ
    // ============================================
    totalBirkinMasters() {
      return this.birkinMasters.length
    },
    
    totalBirkinCreated() {
      return this.birkinMasters.reduce((sum, m) => sum + (m.birkinCount || 0), 0)
    },
    
    averageBirkinPerMaster() {
      return this.totalBirkinMasters > 0 
        ? Math.round(this.totalBirkinCreated / this.totalBirkinMasters) 
        : 0
    }
  },
  
  mounted() {
    console.log('🏭 Ателье Hermès загружено', {
      artisans: this.totalArtisans,
      birkinMasters: this.totalBirkinMasters,
      totalExperience: this.totalExperience,
      arraysStats: this.arraysStatistics
    })
  }
}
</script>

<template>
  <div id="app" :class="{ 'dark-mode': isDarkMode }">
    <!-- Главный заголовок в стиле Hermès -->
    <header class="hermes-main-header">
      <div class="header-overlay"></div>
      <div class="header-content">
        <div class="logo-container">
          <h1 class="main-logo">HERMÈS</h1>
          <p class="logo-subtitle">MAÎTRES ARTISANS • DEPUIS 1837</p>
        </div>
        
        <div class="header-info">
          <p class="atelier-name">Ателье создания Birkin</p>
          <p class="atelier-location">24, Rue du Faubourg Saint-Honoré, Paris</p>
        </div>
        
        <div class="header-controls">
          <button @click="toggleDarkMode" class="btn-header">
            <span class="btn-icon">{{ isDarkMode ? '☀️' : '🌙' }}</span>
            <span class="btn-text">{{ isDarkMode ? 'Светлый' : 'Темный' }}</span>
          </button>
          <button @click="toggleInstructions" class="btn-header">
            <span class="btn-icon">📘</span>
            <span class="btn-text">{{ showInstructions ? 'Скрыть' : 'Инструкция' }}</span>
          </button>
          <button @click="toggleBirkinChallenge" class="btn-header">
            <span class="btn-icon">🏆</span>
            <span class="btn-text">{{ showBirkinChallenge ? 'Скрыть' : 'Задание' }}</span>
          </button>
        </div>
      </div>
      
      <!-- Статистика в заголовке -->
      <div class="header-stats">
        <div class="stat-item-header">
          <div class="stat-value-header">{{ totalArtisans }}</div>
          <div class="stat-label-header">Мастеров</div>
        </div>
        <div class="stat-item-header">
          <div class="stat-value-header">{{ totalExperience }} лет</div>
          <div class="stat-label-header">Суммарный опыт</div>
        </div>
        <div class="stat-item-header">
          <div class="stat-value-header">{{ arraysStatistics.totalBirkins }}</div>
          <div class="stat-label-header">Создано Birkin</div>
        </div>
        <div class="stat-item-header">
          <div class="stat-value-header">{{ currentYear }}</div>
          <div class="stat-label-header">Год</div>
        </div>
      </div>
    </header>

    <main class="hermes-main">
      <!-- ============================================ -->
      <!-- ЗАДАНИЕ №1 ⊗jsvuPmCmEE - ПЕРЕДАЧА ФУНКЦИЙ -->
      <!-- ============================================ -->
      <section v-if="showBirkinChallenge" class="birkin-challenge-section">
        <div class="challenge-header">
          <div class="challenge-badge">
            <span class="badge-hermes">ЗАДАНИЕ №1 ⊗jsvuPmCmEE</span>
          </div>
          <h2 class="challenge-title">
            <span class="title-icon">⚜️</span>
            Передача функций в дочерний компонент
          </h2>
          
          <div class="challenge-description">
            <div class="desc-hermes">
              <span class="desc-icon">📌</span>
              <span class="desc-text">
                <strong>Условие:</strong> Передайте в дочерний компонент две функции. 
                Сделайте в дочернем компоненте две кнопки, каждая из которых будет вызывать одну из переданных функций.
              </span>
            </div>
          </div>
        </div>
        
        <div class="code-showcase">
          <div class="code-block-hermes">
            <div class="code-title">
              <span class="code-icon">💻</span>
              Код передачи функций в компонент:
            </div>
            <pre class="code-example"><code>&lt;!-- Родительский компонент передает две функции через props --&gt;
&lt;BirkinMasterEvaluator
  :master="master"
  :onEvaluate="evaluateMastery"
  :onReward="createBirkinReward"
  @function-result="handleFunctionResult"
/&gt;

&lt;!-- Дочерний компонент принимает функции и вызывает их по кнопкам --&gt;
&lt;button @click="callEvaluate" class="btn-evaluate"&gt;
  🔍 Оценить мастерство
&lt;/button&gt;
&lt;button @click="callReward" class="btn-reward"&gt;
  🏆 Наградить мастера
&lt;/button&gt;

&lt;script&gt;
// В дочернем компоненте
props: {
  onEvaluate: Function,  // Принимаем функцию
  onReward: Function     // Принимаем функцию
},
methods: {
  callEvaluate() {
    const result = this.onEvaluate(this.master)
    this.$emit('function-result', result)
  }
}
&lt;/script&gt;</code></pre>
          </div>
        </div>
        
        <div class="masters-showcase">
          <h3 class="showcase-title">
            <span class="title-icon">👨‍🎨</span>
            Мастера Birkin для демонстрации передачи функций
          </h3>
          
          <div class="masters-grid">
            <div 
              v-for="master in birkinMasters" 
              :key="master.id"
              class="master-card-hermes"
            >
              <div class="master-header">
                <div class="master-avatar">
                  {{ master.name.charAt(0) }}{{ master.surname.charAt(0) }}
                </div>
                <div class="master-info">
                  <h4>{{ master.name }} {{ master.surname }}</h4>
                  <div class="master-title">{{ master.title }}</div>
                  <div class="master-signature">{{ master.signature }}</div>
                </div>
              </div>
              
              <div class="master-stats">
                <div class="stat">
                  <span class="stat-label">Экспертиза</span>
                  <span class="stat-value">{{ master.expertise }}</span>
                </div>
                <div class="stat">
                  <span class="stat-label">Создано Birkin</span>
                  <span class="stat-value">{{ master.birkinCount }}</span>
                </div>
              </div>
              
              <!-- ============================================ -->
              <!-- ДОЧЕРНИЙ КОМПОНЕНТ С ПЕРЕДАЧЕЙ ДВУХ ФУНКЦИЙ -->
              <!-- ============================================ -->
              <BirkinMasterEvaluator
                :master="master"
                :onEvaluate="evaluateMastery"
                :onReward="createBirkinReward"
                @function-result="handleFunctionResult"
              />
            </div>
          </div>
        </div>
        
        <!-- История вызовов функций -->
        <div v-if="actionHistory.length > 0" class="action-history">
          <div class="history-header">
            <h3>
              <span class="history-icon">📜</span>
              История вызовов функций
            </h3>
            <button @click="clearHistory" class="btn-clear-history">
              🧹 Очистить
            </button>
          </div>
          
          <div class="history-list">
            <div 
              v-for="action in actionHistory" 
              :key="action.id"
              class="history-item"
            >
              <div class="history-time">{{ action.timestamp }}</div>
              <div class="history-action">
                <span class="action-badge">{{ action.action }}</span>
                <span class="action-master">{{ action.master }}</span>
              </div>
              <pre class="history-details">{{ action.details }}</pre>
            </div>
          </div>
        </div>
        
        <div v-else class="no-history">
          <span class="no-history-icon">⏳</span>
          <p>История вызовов функций пуста. Нажмите на кнопки в карточках мастеров.</p>
        </div>
        
        <!-- Информация о задании -->
        <div class="task-info">
          <div class="task-points">
            <div class="task-point">
              <span class="point-marker">✓</span>
              <span class="point-text">Переданы две функции: <code>evaluateMastery</code> и <code>createBirkinReward</code></span>
            </div>
            <div class="task-point">
              <span class="point-marker">✓</span>
              <span class="point-text">В дочернем компоненте созданы две кнопки для вызова функций</span>
            </div>
            <div class="task-point">
              <span class="point-marker">✓</span>
              <span class="point-text">Каждая кнопка вызывает соответствующую переданную функцию</span>
            </div>
            <div class="task-point">
              <span class="point-marker">✓</span>
              <span class="point-text">Результаты отображаются в истории и уведомлениях</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Приветственная секция (показывается, если задание скрыто) -->
      <section v-if="!showBirkinChallenge" class="welcome-section">
        <div class="welcome-content">
          <h2>Дом Hermès • Традиции мастерства</h2>
          <p class="welcome-text">
            Каждая сумка Birkin создается вручную одним мастером от начала до конца. 
            На создание одной сумки уходит от 18 до 25 часов работы. 
            Здесь представлены лучшие мастера, чье мастерство передается из поколения в поколение.
          </p>
          
          <div class="hermes-principles">
            <div class="principle">
              <div class="principle-icon">🎨</div>
              <div class="principle-title">Искусство</div>
              <div class="principle-text">Ручная работа высочайшего качества</div>
            </div>
            <div class="principle">
              <div class="principle-icon">⏳</div>
              <div class="principle-title">Время</div>
              <div class="principle-text">От 18 часов на одно изделие</div>
            </div>
            <div class="principle">
              <div class="principle-icon">👨‍🎓</div>
              <div class="principle-title">Обучение</div>
              <div class="principle-text">5+ лет обучения ремеслу</div>
            </div>
            <div class="principle">
              <div class="principle-icon">✨</div>
              <div class="principle-title">Совершенство</div>
              <div class="principle-text">Бескомпромиссное качество</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Инструкция по передаче массивов -->
      <section v-if="showInstructions" class="instructions-section">
        <div class="instructions-header">
          <h3>
            <span class="instructions-icon">📚</span>
            Передача массивов через Props в Vue.js
          </h3>
          <button @click="toggleInstructions" class="btn-close-instructions">
            ✕
          </button>
        </div>
        
        <div class="instructions-content">
          <div class="instruction-point">
            <div class="point-number">1</div>
            <div class="point-content">
              <h4>Передача массива из родительского компонента:</h4>
              <pre><code>&lt;Employee 
  :specializations="['Ручная строчка', 'Работа с кожей']"
  :materials="['Кожа Togo', 'Крокодиловая кожа']"
  :techniques="['Слепая строчка', 'Полировка краев']"
/&gt;</code></pre>
              <p class="point-description">
                Массивы передаются с использованием директивы <code>v-bind</code> (или сокращенно <code>:</code>)
              </p>
            </div>
          </div>
          
          <div class="instruction-point">
            <div class="point-number">2</div>
            <div class="point-content">
              <h4>Объявление массивов в дочернем компоненте:</h4>
              <pre><code>props: {
  specializations: {
    type: Array,
    required: true,
    default: () => []
  },
  materials: {
    type: Array,
    default: () => []
  }
}</code></pre>
              <p class="point-description">
                Каждый массив объявляется с типом <code>Array</code>. Можно указать обязательность и значение по умолчанию
              </p>
            </div>
          </div>
          
          <div class="instruction-point">
            <div class="point-number">3</div>
            <div class="point-content">
              <h4>Вывод массива в виде списка UL:</h4>
              <pre><code>&lt;ul class="hermes-list"&gt;
  &lt;li 
    v-for="(item, index) in specializations" 
    :key="index"
    class="hermes-list-item"
  &gt;
    {{ item }}
  &lt;/li&gt;
&lt;/ul&gt;</code></pre>
              <p class="point-description">
                Директива <code>v-for</code> используется для итерации по массиву и вывода каждого элемента в теге <code>&lt;li&gt;</code>
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Примеры передачи массивов -->
      <section v-if="!showBirkinChallenge" class="examples-section">
        <h2 class="section-title">Примеры передачи массивов в Hermès</h2>
        
        <div class="examples-grid">
          <div v-for="(example, index) in arrayExamples" :key="index" class="example-card-hermes">
            <div class="example-header">
              <div class="example-icon">
                <template v-if="index === 0">🎨</template>
                <template v-else-if="index === 1">🧵</template>
                <template v-else-if="index === 2">🔧</template>
                <template v-else>👜</template>
              </div>
              <h3>{{ example.title }}</h3>
            </div>
            
            <div class="example-code">
              <pre><code>{{ example.code }}</code></pre>
            </div>
            
            <div class="example-description">
              {{ example.description }}
            </div>
          </div>
        </div>
      </section>

      <!-- Статистика мастеров -->
      <section v-if="!showBirkinChallenge" class="stats-section">
        <h2 class="section-title">Статистика ателье</h2>
        
        <div class="stats-grid-hermes">
          <div class="stat-card-hermes">
            <div class="stat-icon">👨‍🎨</div>
            <div class="stat-content">
              <div class="stat-value-hermes">{{ totalArtisans }}</div>
              <div class="stat-label-hermes">Мастеров</div>
            </div>
            <div class="stat-trend">+2 в этом году</div>
          </div>
          
          <div class="stat-card-hermes">
            <div class="stat-icon">⏳</div>
            <div class="stat-content">
              <div class="stat-value-hermes">{{ averageExperience }} лет</div>
              <div class="stat-label-hermes">Средний опыт</div>
            </div>
            <div class="stat-trend">{{ experiencedArtisans.length }} с опытом 20+ лет</div>
          </div>
          
          <div class="stat-card-hermes">
            <div class="stat-icon">👜</div>
            <div class="stat-content">
              <div class="stat-value-hermes">{{ arraysStatistics.totalBirkins }}</div>
              <div class="stat-label-hermes">Создано Birkin</div>
            </div>
            <div class="stat-trend">{{ arraysStatistics.avgBirkins }} на мастера</div>
          </div>
          
          <div class="stat-card-hermes">
            <div class="stat-icon">💰</div>
            <div class="stat-content">
              <div class="stat-value-hermes">€{{ (totalSalary / 1000).toFixed(0) }}K</div>
              <div class="stat-label-hermes">Фонд зарплат</div>
            </div>
            <div class="stat-trend">€{{ (totalSalary / totalArtisans / 1000).toFixed(0) }}K в среднем</div>
          </div>
        </div>
      </section>

      <!-- Форма добавления нового мастера -->
      <section v-if="!showBirkinChallenge" class="new-artisan-section">
        <div class="section-header-form">
          <h2 class="section-title">
            <span class="section-icon">➕</span>
            Новый мастер Hermès
          </h2>
          <button @click="toggleNewArtisanForm" class="btn-toggle-form">
            {{ showNewArtisanForm ? 'Скрыть форму' : 'Добавить мастера' }}
          </button>
        </div>
        
        <div v-if="showNewArtisanForm" class="artisan-form">
          <div class="form-grid-hermes">
            <!-- Основная информация -->
            <div class="form-group-hermes">
              <label class="form-label">Имя мастера *</label>
              <input 
                v-model="newArtisan.artisanName"
                placeholder="Жан-Пьер"
                class="form-input-hermes"
              >
            </div>
            
            <div class="form-group-hermes">
              <label class="form-label">Фамилия мастера *</label>
              <input 
                v-model="newArtisan.artisanSurname"
                placeholder="Леброн"
                class="form-input-hermes"
              >
            </div>
            
            <div class="form-group-hermes">
              <label class="form-label">Возраст</label>
              <input 
                v-model.number="newArtisan.age"
                type="number"
                min="18"
                max="70"
                class="form-input-hermes"
              >
            </div>
            
            <div class="form-group-hermes">
              <label class="form-label">Опыт (лет)</label>
              <input 
                v-model.number="newArtisan.experienceYears"
                type="number"
                min="0"
                max="50"
                class="form-input-hermes"
              >
            </div>
            
            <!-- Массивы -->
            <div class="form-array-group">
              <div class="array-header-form">
                <label class="form-label">Специализации (массив)</label>
                <button 
                  type="button" 
                  @click="addToArray('specializations', prompt('Введите специализацию:'))"
                  class="btn-add-to-array"
                >
                  + Добавить
                </button>
              </div>
              <div class="array-items-form">
                <div 
                  v-for="(item, index) in newArtisan.specializations" 
                  :key="index"
                  class="array-item-form"
                >
                  <span>{{ item }}</span>
                  <button 
                    @click="removeFromArray('specializations', index)"
                    class="btn-remove-from-array"
                  >
                    ×
                  </button>
                </div>
                <div v-if="newArtisan.specializations.length === 0" class="no-items-form">
                  Специализации не добавлены
                </div>
              </div>
            </div>
            
            <div class="form-array-group">
              <div class="array-header-form">
                <label class="form-label">Материалы (массив)</label>
                <button 
                  type="button" 
                  @click="addToArray('materials', prompt('Введите материал:'))"
                  class="btn-add-to-array"
                >
                  + Добавить
                </button>
              </div>
              <div class="array-items-form">
                <div 
                  v-for="(item, index) in newArtisan.materials" 
                  :key="index"
                  class="array-item-form"
                >
                  <span>{{ item }}</span>
                  <button 
                    @click="removeFromArray('materials', index)"
                    class="btn-remove-from-array"
                  >
                    ×
                  </button>
                </div>
                <div v-if="newArtisan.materials.length === 0" class="no-items-form">
                  Материалы не добавлены
                </div>
              </div>
            </div>
            
            <div class="form-array-group">
              <div class="array-header-form">
                <label class="form-label">Техники (массив)</label>
                <div class="array-actions">
                  <button 
                    type="button" 
                    @click="addToArray('techniques', prompt('Введите технику:'))"
                    class="btn-add-to-array"
                  >
                    + Добавить
                  </button>
                  <button 
                    type="button" 
                    @click="addToArray('techniques', hermesTechniques[0])"
                    class="btn-quick-add"
                  >
                    Быстро добавить
                  </button>
                </div>
              </div>
              <div class="array-items-form">
                <div 
                  v-for="(item, index) in newArtisan.techniques" 
                  :key="index"
                  class="array-item-form"
                >
                  <span>{{ item }}</span>
                  <button 
                    @click="removeFromArray('techniques', index)"
                    class="btn-remove-from-array"
                  >
                    ×
                  </button>
                </div>
                <div v-if="newArtisan.techniques.length === 0" class="no-items-form">
                  Техники не добавлены
                </div>
              </div>
            </div>
            
            <div class="form-array-group">
              <div class="array-header-form">
                <label class="form-label">Завершенные Birkin (массив)</label>
                <div class="array-actions">
                  <button 
                    type="button" 
                    @click="addToArray('completedBirkins', prompt('Введите модель Birkin:'))"
                    class="btn-add-to-array"
                  >
                    + Добавить
                  </button>
                  <button 
                    type="button" 
                    @click="addToArray('completedBirkins', generateRandomBirkin())"
                    class="btn-quick-add"
                  >
                    Случайный Birkin
                  </button>
                </div>
              </div>
              <div class="array-items-form">
                <div 
                  v-for="(item, index) in newArtisan.completedBirkins" 
                  :key="index"
                  class="array-item-form"
                >
                  <span>{{ item }}</span>
                  <button 
                    @click="removeFromArray('completedBirkins', index)"
                    class="btn-remove-from-array"
                  >
                    ×
                  </button>
                </div>
                <div v-if="newArtisan.completedBirkins.length === 0" class="no-items-form">
                  Birkin не добавлены
                </div>
              </div>
            </div>
            
            <!-- Кнопки формы -->
            <div class="form-actions-hermes">
              <button @click="generateTestArtisan" class="btn-form-secondary">
                Тестовые данные
              </button>
              <button @click="resetNewArtisanForm" class="btn-form-secondary">
                Сбросить
              </button>
              <button @click="addNewArtisan" class="btn-form-primary">
                Добавить мастера
              </button>
            </div>
          </div>
        </div>
      </section>

      <!-- Галерея мастеров -->
      <section v-if="!showBirkinChallenge" class="artisans-gallery">
        <div class="gallery-header">
          <h2 class="section-title">
            <span class="section-icon">👨‍🎨</span>
            Мастера Hermès
            <span class="gallery-count">({{ totalArtisans }})</span>
          </h2>
          <div class="gallery-stats">
            <span class="gallery-stat">
              <span class="stat-icon">⏳</span>
              Средний опыт: {{ averageExperience }} лет
            </span>
            <span class="gallery-stat">
              <span class="stat-icon">👜</span>
              Всего Birkin: {{ arraysStatistics.totalBirkins }}
            </span>
          </div>
        </div>
        
        <div class="artisans-grid">
          <div v-for="artisan in artisans" :key="artisan.id" class="artisan-card-wrapper">
            <div class="artisan-card-header">
              <h3>{{ artisan.artisanName }} {{ artisan.artisanSurname }}</h3>
              <button 
                @click="removeArtisan(artisan.id)" 
                class="btn-remove-artisan"
                title="Удалить мастера"
              >
                ✕
              </button>
            </div>
            
            <!-- Передаем массивы в компонент Employee -->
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
      </section>
    </main>

    <!-- Футер в стиле Hermès -->
    <footer class="hermes-footer">
      <div class="footer-content">
        <div class="footer-logo">
          <div class="footer-logo-text">HERMÈS</div>
          <div class="footer-logo-since">1837</div>
        </div>
        
        <div class="footer-info">
          <p>Ателье создания сумок Birkin</p>
          <p>Демонстрация передачи массивов и функций через Props в Vue.js</p>
          <p class="footer-year">© {{ currentYear }} Hermès International</p>
        </div>
        
        <div class="footer-stats">
          <div class="footer-stat">
            <div class="footer-stat-value">{{ totalArtisans }}</div>
            <div class="footer-stat-label">мастеров</div>
          </div>
          <div class="footer-stat">
            <div class="footer-stat-value">{{ arraysStatistics.totalBirkins }}</div>
            <div class="footer-stat-label">Birkin</div>
          </div>
          <div class="footer-stat">
            <div class="footer-stat-value">{{ totalBirkinMasters }}</div>
            <div class="footer-stat-label">в задании</div>
          </div>
        </div>
      </div>
      
      <div class="footer-signature">
        <div class="signature-line"></div>
        <div class="signature-text">CRAFTED WITH VUE.JS • HERMÈS PARIS • ⊗jsvuPmCmEE</div>
      </div>
    </footer>
  </div>
</template>

<style>
/* Основные стили в духе Hermès */
@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;500;600;700&family=Playfair+Display:wght@400;500;600;700&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Cormorant Garamond', 'Times New Roman', serif;
  line-height: 1.6;
  background-color: #f8f5f0;
  color: #5d4037;
  transition: background-color 0.3s, color 0.3s;
}

#app.dark-mode {
  background-color: #2c1810;
  color: #e8d4b2;
}

/* Главный заголовок */
.hermes-main-header {
  background: linear-gradient(rgba(139, 115, 85, 0.9), rgba(139, 115, 85, 0.9)),
              url('https://images.unsplash.com/photo-1556909114-f6e7ad7d3136?ixlib=rb-1.2.1&auto=format&fit=crop&w=1600&q=80');
  background-size: cover;
  background-position: center;
  color: white;
  padding: 3rem 1.5rem;
  position: relative;
  border-bottom: 3px solid #c9a96e;
}

.header-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, rgba(139, 115, 85, 0.9) 0%, rgba(160, 82, 45, 0.9) 100%);
}

.header-content {
  position: relative;
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 2rem;
  margin-bottom: 2rem;
}

.logo-container {
  flex: 1;
  min-width: 300px;
}

.main-logo {
  font-family: 'Playfair Display', serif;
  font-size: 3.5rem;
  font-weight: 700;
  letter-spacing: 2px;
  margin-bottom: 0.5rem;
  color: white;
}

.logo-subtitle {
  font-size: 0.9rem;
  letter-spacing: 1.5px;
  opacity: 0.9;
  text-transform: uppercase;
}

.header-info {
  text-align: center;
  flex: 1;
}

.atelier-name {
  font-size: 1.5rem;
  font-weight: 500;
  margin-bottom: 0.5rem;
  color: #f8f5f0;
}

.atelier-location {
  font-size: 0.95rem;
  opacity: 0.8;
  font-style: italic;
}

.header-controls {
  display: flex;
  gap: 1rem;
  flex: 1;
  justify-content: flex-end;
}

.btn-header {
  background: rgba(255, 255, 255, 0.1);
  color: white;
  border: 1px solid rgba(255, 255, 255, 0.3);
  padding: 0.75rem 1.5rem;
  border-radius: 2px;
  cursor: pointer;
  font-family: 'Cormorant Garamond', serif;
  font-size: 1rem;
  font-weight: 500;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: all 0.3s;
  backdrop-filter: blur(10px);
}

.btn-header:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-2px);
}

.btn-icon {
  font-size: 1.2rem;
}

.header-stats {
  position: relative;
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  justify-content: center;
  gap: 3rem;
  flex-wrap: wrap;
}

.stat-item-header {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.stat-value-header {
  font-family: 'Playfair Display', serif;
  font-size: 3rem;
  font-weight: 700;
  color: #c9a96e;
  margin-bottom: 0.5rem;
}

.stat-label-header {
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  opacity: 0.9;
}

/* Основной контент */
.hermes-main {
  max-width: 1400px;
  margin: 0 auto;
  padding: 2rem 1.5rem;
}

/* ============================================ */
/* Стили для задания ⊗jsvuPmCmEE */
/* ============================================ */
.birkin-challenge-section {
  background: white;
  border: 2px solid #c9a96e;
  border-radius: 8px;
  padding: 2.5rem;
  margin-bottom: 3rem;
  box-shadow: 0 8px 30px rgba(201, 169, 110, 0.15);
}

.dark-mode .birkin-challenge-section {
  background: #3d2e24;
  border-color: #8b7355;
}

.challenge-header {
  margin-bottom: 2rem;
}

.challenge-badge {
  margin-bottom: 1rem;
}

.badge-hermes {
  background: #c9a96e;
  color: white;
  padding: 0.5rem 1.5rem;
  font-size: 0.9rem;
  font-weight: 600;
  letter-spacing: 2px;
  border-radius: 2px;
  display: inline-block;
}

.challenge-title {
  font-family: 'Playfair Display', serif;
  font-size: 2.2rem;
  font-weight: 700;
  color: #8b7355;
  margin-bottom: 1.5rem;
  display: flex;
  align-items: center;
  gap: 1rem;
}

.title-icon {
  font-size: 2.5rem;
}

.challenge-description {
  background: #f8f5f0;
  border-left: 6px solid #c9a96e;
  padding: 1.5rem;
  border-radius: 4px;
}

.desc-hermes {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
}

.desc-icon {
  font-size: 1.8rem;
}

.desc-text {
  font-size: 1.1rem;
  color: #5d4037;
  line-height: 1.6;
}

.desc-text code {
  background: white;
  padding: 0.2rem 0.4rem;
  border-radius: 2px;
  border: 1px solid #e8d4b2;
  color: #a0522d;
}

.code-showcase {
  margin-bottom: 2.5rem;
}

.code-block-hermes {
  background: #1f2937;
  border-radius: 8px;
  padding: 1.8rem;
  border-left: 6px solid #c9a96e;
}

.code-title {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  color: #e5e7eb;
  font-size: 1rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-bottom: 1rem;
}

.code-icon {
  font-size: 1.2rem;
}

.code-example {
  margin: 0;
  color: #e5e7eb;
  font-family: 'Courier New', monospace;
  font-size: 0.95rem;
  white-space: pre-wrap;
  line-height: 1.6;
}

.masters-showcase {
  margin-bottom: 2.5rem;
}

.showcase-title {
  font-family: 'Playfair Display', serif;
  font-size: 1.8rem;
  color: #8b7355;
  margin-bottom: 2rem;
  display: flex;
  align-items: center;
  gap: 0.8rem;
}

.masters-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
  gap: 2rem;
}

.master-card-hermes {
  background: #fdfaf5;
  border: 1px solid #e8d4b2;
  border-radius: 8px;
  padding: 1.8rem;
  transition: all 0.3s;
}

.master-card-hermes:hover {
  transform: translateY(-4px);
  border-color: #c9a96e;
  box-shadow: 0 8px 25px rgba(201, 169, 110, 0.15);
}

.master-header {
  display: flex;
  align-items: center;
  gap: 1.2rem;
  margin-bottom: 1.5rem;
}

.master-avatar {
  width: 64px;
  height: 64px;
  background: linear-gradient(135deg, #8b7355 0%, #a0522d 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-family: 'Playfair Display', serif;
  font-size: 1.8rem;
  font-weight: 600;
  border: 3px solid #c9a96e;
}

.master-info h4 {
  font-family: 'Playfair Display', serif;
  font-size: 1.4rem;
  font-weight: 600;
  color: #5d4037;
  margin-bottom: 0.3rem;
}

.master-title {
  font-size: 1rem;
  color: #8b7355;
  font-style: italic;
  margin-bottom: 0.2rem;
}

.master-signature {
  font-family: 'Courier New', monospace;
  font-size: 0.85rem;
  color: #a0522d;
  letter-spacing: 1px;
}

.master-stats {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
  padding: 1rem;
  background: #f8f5f0;
  border-radius: 6px;
  margin-bottom: 1.5rem;
}

.stat {
  display: flex;
  flex-direction: column;
}

.stat .stat-label {
  font-size: 0.75rem;
  text-transform: uppercase;
  color: #8b7355;
  letter-spacing: 0.5px;
}

.stat .stat-value {
  font-size: 1.1rem;
  font-weight: 600;
  color: #a0522d;
}

.action-history {
  background: #fffaf0;
  border: 1px solid #e8d4b2;
  border-radius: 8px;
  padding: 1.8rem;
  margin-top: 2rem;
}

.history-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}

.history-header h3 {
  font-family: 'Playfair Display', serif;
  font-size: 1.5rem;
  color: #8b7355;
  display: flex;
  align-items: center;
  gap: 0.8rem;
}

.history-icon {
  font-size: 1.8rem;
}

.btn-clear-history {
  background: #ef4444;
  color: white;
  border: none;
  padding: 0.5rem 1.2rem;
  border-radius: 2px;
  cursor: pointer;
  font-family: 'Cormorant Garamond', serif;
  font-size: 0.9rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: all 0.3s;
}

.btn-clear-history:hover {
  background: #dc2626;
  transform: translateY(-2px);
}

.history-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  max-height: 500px;
  overflow-y: auto;
  padding-right: 0.5rem;
}

.history-item {
  background: white;
  border: 1px solid #e8d4b2;
  border-radius: 6px;
  padding: 1.2rem;
}

.history-time {
  font-size: 0.8rem;
  color: #8b7355;
  margin-bottom: 0.5rem;
  font-family: monospace;
}

.history-action {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 0.8rem;
}

.action-badge {
  background: #c9a96e;
  color: white;
  padding: 0.2rem 0.8rem;
  border-radius: 2px;
  font-size: 0.8rem;
  font-weight: 600;
}

.action-master {
  font-weight: 600;
  color: #a0522d;
}

.history-details {
  margin: 0;
  padding: 0.8rem;
  background: #f8f5f0;
  border-radius: 4px;
  font-family: monospace;
  font-size: 0.85rem;
  white-space: pre-wrap;
  color: #5d4037;
  border-left: 3px solid #c9a96e;
}

.no-history {
  text-align: center;
  padding: 3rem;
  background: #f8f5f0;
  border-radius: 8px;
  color: #8b7355;
}

.no-history-icon {
  font-size: 3rem;
  display: block;
  margin-bottom: 1rem;
  opacity: 0.5;
}

.task-info {
  margin-top: 2rem;
  padding: 1.5rem;
  background: #e8f0fe;
  border: 1px solid #3b82f6;
  border-radius: 8px;
}

.task-points {
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
}

.task-point {
  display: flex;
  align-items: center;
  gap: 0.8rem;
}

.point-marker {
  color: #10b981;
  font-weight: bold;
  font-size: 1.1rem;
}

.point-text {
  color: #5d4037;
}

.point-text code {
  background: white;
  padding: 0.1rem 0.3rem;
  border-radius: 2px;
  border: 1px solid #e8d4b2;
}

/* Остальные стили остаются без изменений */
.welcome-section {
  background-color: white;
  border: 1px solid #e8d4b2;
  border-radius: 4px;
  padding: 3rem 2rem;
  margin-bottom: 3rem;
  text-align: center;
}

.welcome-section h2 {
  font-family: 'Playfair Display', serif;
  font-size: 2.5rem;
  font-weight: 600;
  color: #8b7355;
  margin-bottom: 1.5rem;
}

.welcome-text {
  font-size: 1.2rem;
  color: #5d4037;
  max-width: 800px;
  margin: 0 auto 2rem;
  line-height: 1.8;
}

.hermes-principles {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 2rem;
  margin-top: 3rem;
}

.principle {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.principle-icon {
  font-size: 2.5rem;
  margin-bottom: 1rem;
}

.principle-title {
  font-family: 'Playfair Display', serif;
  font-size: 1.2rem;
  font-weight: 600;
  color: #8b7355;
  margin-bottom: 0.5rem;
}

.principle-text {
  font-size: 0.95rem;
  color: #5d4037;
  opacity: 0.8;
}

.instructions-section {
  background-color: #fffaf0;
  border: 1px solid #e8d4b2;
  border-radius: 4px;
  padding: 2rem;
  margin-bottom: 3rem;
}

.instructions-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid #e8d4b2;
}

.instructions-header h3 {
  font-family: 'Playfair Display', serif;
  font-size: 1.8rem;
  font-weight: 600;
  color: #8b7355;
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.instructions-icon {
  font-size: 2rem;
}

.btn-close-instructions {
  background: none;
  border: none;
  font-size: 1.5rem;
  color: #8b7355;
  cursor: pointer;
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: all 0.3s;
}

.btn-close-instructions:hover {
  background-color: rgba(139, 115, 85, 0.1);
}

.instruction-point {
  display: flex;
  gap: 2rem;
  margin-bottom: 2.5rem;
  padding: 1.5rem;
  background-color: white;
  border: 1px solid #e8d4b2;
  border-radius: 4px;
}

.point-number {
  font-family: 'Playfair Display', serif;
  font-size: 2.5rem;
  font-weight: 700;
  color: #c9a96e;
  min-width: 60px;
  text-align: center;
}

.point-content {
  flex: 1;
}

.point-content h4 {
  font-family: 'Playfair Display', serif;
  font-size: 1.3rem;
  font-weight: 600;
  color: #5d4037;
  margin-bottom: 1rem;
}

.point-content pre {
  margin: 1rem 0;
  padding: 1.5rem;
  background-color: #1f2937;
  color: #e5e7eb;
  border-radius: 4px;
  overflow-x: auto;
  font-family: 'Courier New', monospace;
  font-size: 0.95rem;
  border: 1px solid #374151;
}

.point-description {
  font-size: 1rem;
  color: #5d4037;
  margin-top: 1rem;
  line-height: 1.6;
}

.examples-section {
  margin-bottom: 3rem;
}

.section-title {
  font-family: 'Playfair Display', serif;
  font-size: 2.2rem;
  font-weight: 600;
  color: #8b7355;
  text-align: center;
  margin-bottom: 2rem;
}

.examples-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.example-card-hermes {
  background-color: white;
  border: 1px solid #e8d4b2;
  border-radius: 4px;
  padding: 2rem;
  transition: all 0.3s;
}

.example-card-hermes:hover {
  transform: translateY(-4px);
  border-color: #c9a96e;
  box-shadow: 0 8px 25px rgba(201, 169, 110, 0.15);
}

.example-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.example-icon {
  font-size: 2rem;
}

.example-header h3 {
  font-family: 'Playfair Display', serif;
  font-size: 1.3rem;
  font-weight: 600;
  color: #5d4037;
  margin: 0;
}

.example-code pre {
  margin: 0;
  padding: 1.5rem;
  background-color: #1f2937;
  color: #e5e7eb;
  border-radius: 4px;
  overflow-x: auto;
  font-family: 'Courier New', monospace;
  font-size: 0.9rem;
  border: 1px solid #374151;
}

.example-description {
  font-size: 1rem;
  color: #5d4037;
  margin: 1.5rem 0;
  padding: 1rem;
  background-color: #f8f5f0;
  border-radius: 4px;
  border-left: 3px solid #c9a96e;
}

.stats-section {
  margin-bottom: 3rem;
}

.stats-grid-hermes {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  margin-bottom: 3rem;
}

.stat-card-hermes {
  background-color: white;
  border: 1px solid #e8d4b2;
  border-radius: 4px;
  padding: 2rem;
  text-align: center;
  transition: all 0.3s;
}

.stat-card-hermes:hover {
  transform: translateY(-4px);
  border-color: #c9a96e;
}

.stat-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.stat-content {
  margin-bottom: 1rem;
}

.stat-value-hermes {
  font-family: 'Playfair Display', serif;
  font-size: 2.5rem;
  font-weight: 700;
  color: #a0522d;
  margin-bottom: 0.5rem;
}

.stat-label-hermes {
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: #8b7355;
}

.stat-trend {
  font-size: 0.85rem;
  color: #8b7355;
  opacity: 0.8;
  font-style: italic;
}

.new-artisan-section {
  background-color: white;
  border: 1px solid #e8d4b2;
  border-radius: 4px;
  padding: 2rem;
  margin-bottom: 3rem;
}

.section-header-form {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
}

.btn-toggle-form {
  background-color: #8b7355;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 2px;
  font-family: 'Cormorant Garamond', serif;
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s;
}

.btn-toggle-form:hover {
  background-color: #a0522d;
  transform: translateY(-2px);
}

.artisan-form {
  border-top: 1px solid #e8d4b2;
  padding-top: 2rem;
}

.form-grid-hermes {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
}

.form-group-hermes {
  display: flex;
  flex-direction: column;
}

.form-label {
  font-size: 0.9rem;
  font-weight: 600;
  color: #8b7355;
  margin-bottom: 0.5rem;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.form-input-hermes {
  padding: 0.75rem 1rem;
  border: 1px solid #e8d4b2;
  border-radius: 2px;
  font-family: 'Cormorant Garamond', serif;
  font-size: 1rem;
  color: #5d4037;
  background-color: #f8f5f0;
  transition: all 0.3s;
}

.form-input-hermes:focus {
  outline: none;
  border-color: #c9a96e;
  background-color: white;
}

.form-array-group {
  grid-column: 1 / -1;
}

.array-header-form {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.75rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.array-actions {
  display: flex;
  gap: 0.5rem;
}

.btn-add-to-array {
  background-color: #10b981;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 2px;
  font-size: 0.9rem;
  cursor: pointer;
  transition: background-color 0.3s;
}

.btn-add-to-array:hover {
  background-color: #059669;
}

.btn-quick-add {
  background-color: #3b82f6;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 2px;
  font-size: 0.9rem;
  cursor: pointer;
  transition: background-color 0.3s;
}

.btn-quick-add:hover {
  background-color: #2563eb;
}

.array-items-form {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  min-height: 60px;
  padding: 1rem;
  border: 1px solid #e8d4b2;
  border-radius: 4px;
  background-color: #f8f5f0;
}

.array-item-form {
  background-color: white;
  border: 1px solid #e8d4b2;
  color: #5d4037;
  padding: 0.5rem 1rem;
  border-radius: 2px;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 0.9rem;
  transition: all 0.3s;
}

.array-item-form:hover {
  border-color: #c9a96e;
  transform: translateY(-2px);
}

.btn-remove-from-array {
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

.btn-remove-from-array:hover {
  background-color: rgba(239, 68, 68, 0.1);
}

.no-items-form {
  color: #8b7355;
  font-style: italic;
  width: 100%;
  text-align: center;
  padding: 1rem;
}

.form-actions-hermes {
  grid-column: 1 / -1;
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-top: 2rem;
  padding-top: 2rem;
  border-top: 1px solid #e8d4b2;
}

.btn-form-primary,
.btn-form-secondary {
  padding: 1rem 2rem;
  border: none;
  border-radius: 2px;
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.1rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.btn-form-primary {
  background-color: #8b7355;
  color: white;
}

.btn-form-primary:hover {
  background-color: #a0522d;
  transform: translateY(-2px);
}

.btn-form-secondary {
  background-color: white;
  color: #8b7355;
  border: 2px solid #8b7355;
}

.btn-form-secondary:hover {
  background-color: #f8f5f0;
  transform: translateY(-2px);
}

.artisans-gallery {
  margin-bottom: 3rem;
}

.gallery-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.gallery-count {
  font-size: 1.5rem;
  color: #a0522d;
  font-weight: 600;
}

.gallery-stats {
  display: flex;
  gap: 2rem;
}

.gallery-stat {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.95rem;
  color: #8b7355;
}

.gallery-description {
  font-size: 1.1rem;
  color: #5d4037;
  margin-bottom: 2rem;
  text-align: center;
  font-style: italic;
}

.artisans-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(480px, 1fr));
  gap: 2rem;
}

.artisan-card-wrapper {
  background-color: white;
  border: 1px solid #e8d4b2;
  border-radius: 4px;
  overflow: hidden;
  transition: all 0.3s;
}

.artisan-card-wrapper:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 25px rgba(201, 169, 110, 0.15);
}

.artisan-card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.5rem;
  background-color: #f8f5f0;
  border-bottom: 1px solid #e8d4b2;
}

.artisan-card-header h3 {
  font-family: 'Playfair Display', serif;
  font-size: 1.3rem;
  font-weight: 600;
  color: #5d4037;
  margin: 0;
}

.btn-remove-artisan {
  background: none;
  border: none;
  color: #ef4444;
  font-size: 1.5rem;
  cursor: pointer;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: background-color 0.3s;
}

.btn-remove-artisan:hover {
  background-color: rgba(239, 68, 68, 0.1);
}

.hermes-footer {
  background: linear-gradient(135deg, #8b7355 0%, #a0522d 100%);
  color: white;
  padding: 3rem 1.5rem;
  margin-top: 3rem;
  border-top: 3px solid #c9a96e;
}

.footer-content {
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 2rem;
  margin-bottom: 2rem;
}

.footer-logo {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.footer-logo-text {
  font-family: 'Playfair Display', serif;
  font-size: 2.5rem;
  font-weight: 700;
  letter-spacing: 2px;
}

.footer-logo-since {
  font-size: 1rem;
  opacity: 0.8;
  margin-top: 0.25rem;
}

.footer-info {
  flex: 1;
  text-align: center;
}

.footer-info p {
  margin-bottom: 0.5rem;
  opacity: 0.9;
}

.footer-year {
  font-size: 0.9rem;
  opacity: 0.7;
  margin-top: 1rem;
}

.footer-stats {
  display: flex;
  gap: 2rem;
}

.footer-stat {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.footer-stat-value {
  font-family: 'Playfair Display', serif;
  font-size: 2rem;
  font-weight: 700;
  color: #c9a96e;
  margin-bottom: 0.25rem;
}

.footer-stat-label {
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  opacity: 0.8;
}

.footer-signature {
  max-width: 1400px;
  margin: 0 auto;
  text-align: center;
  padding-top: 2rem;
  border-top: 1px solid rgba(255, 255, 255, 0.2);
}

.signature-line {
  width: 100px;
  height: 1px;
  background-color: #c9a96e;
  margin: 0 auto 1rem;
}

.signature-text {
  font-size: 0.8rem;
  letter-spacing: 1.5px;
  opacity: 0.7;
  text-transform: uppercase;
}

@media (max-width: 768px) {
  .header-content {
    flex-direction: column;
    text-align: center;
  }
  
  .main-logo {
    font-size: 2.5rem;
  }
  
  .header-stats {
    gap: 2rem;
  }
  
  .stat-value-header {
    font-size: 2rem;
  }
  
  .welcome-section h2 {
    font-size: 2rem;
  }
  
  .section-title {
    font-size: 1.8rem;
  }
  
  .footer-content {
    flex-direction: column;
    text-align: center;
  }
  
  .instruction-point {
    flex-direction: column;
    gap: 1rem;
  }
  
  .point-number {
    min-width: auto;
  }
  
  .masters-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 480px) {
  .hermes-main {
    padding: 1rem;
  }
  
  .examples-grid,
  .stats-grid-hermes {
    grid-template-columns: 1fr;
  }
  
  .form-actions-hermes {
    flex-direction: column;
  }
  
  .challenge-title {
    font-size: 1.8rem;
  }
  
  .desc-hermes {
    flex-direction: column;
  }
}
</style>