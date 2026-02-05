<script>
export default {
  name: 'App',
  data() {
    // Получаем текущую дату
    const today = new Date();
    const currentDay = today.getDate();
    const currentMonth = today.getMonth() + 1; // Месяцы от 0 до 11
    const currentYear = today.getFullYear();
    
    return {
      styles: {
        hidden: true
      },
      showStatus: 'скрыта',
      isValid: true,
      isDisabled: true,
      // Данные для задания с checkbox
      checked: true,
      // Данные для задания с checkbox (массив)
      selectedFeatures: [],
      availableFeatures: [
        { id: 'handmade', name: 'Ручная работа мастера' },
        { id: 'premium', name: 'Премиальные материалы кожи' },
        { id: 'hardware', name: 'Эксклюзивная фурнитура' },
        { id: 'locking', name: 'Уникальный механизм замка' },
        { id: 'lining', name: 'Шелковая подкладка' },
        { id: 'stamp', name: 'Индивидуальное клеймо' },
        { id: 'certificate', name: 'Сертификат подлинности' },
        { id: 'dustbag', name: 'Фирменный мешочек для хранения' }
      ],
      // Данные для заданий с textarea
      textareaText: '',
      wordsList: [],
      // Данные для заданий с radio
      selectedLanguage: '',
      selectedCountry: '',
      availableLanguages: [
        { id: 'ru', name: 'Русский', greeting: 'Добро пожаловать в мир роскоши Hermès!' },
        { id: 'en', name: 'Английский', greeting: 'Welcome to the world of Hermès luxury!' },
        { id: 'fr', name: 'Французский', greeting: 'Bienvenue dans le monde du luxe Hermès!' },
        { id: 'de', name: 'Немецкий', greeting: 'Willkommen in der Welt des Hermès-Luxus!' },
        { id: 'es', name: 'Испанский', greeting: '¡Bienvenido al mundo del lujo de Hermès!' },
        { id: 'it', name: 'Итальянский', greeting: 'Benvenuti nel mondo del lusso Hermès!' }
      ],
      availableCountries: [
        { id: 'france', name: 'Франция', capital: 'Париж', description: 'Родина Hermès, где создаются самые эксклюзивные сумки Birkin.' },
        { id: 'usa', name: 'США', capital: 'Вашингтон', description: 'Крупнейший рынок для коллекционных сумок Birkin.' },
        { id: 'japan', name: 'Япония', capital: 'Токио', description: 'Страна с самыми преданными коллекционерами сумок Birkin.' },
        { id: 'uae', name: 'ОАЭ', capital: 'Абу-Даби', description: 'Центр роскоши на Ближнем Востоке, где Birkin - символ статуса.' },
        { id: 'china', name: 'Китай', capital: 'Пекин', description: 'Страна с самым быстрорастущим рынком люксовых аксессуаров.' }
      ],
      // Данные для заданий с select
      selectedCity: '',
      selectedMaterial: '',
      selectedSize: '',
      selectedCollection: '',
      cities: [
        { id: 'paris', name: 'Париж', boutiqueCount: 5, description: 'Столица моды и родина Hermès' },
        { id: 'newyork', name: 'Нью-Йорк', boutiqueCount: 3, description: 'Мировая столица люксовых покупок' },
        { id: 'tokyo', name: 'Токио', boutiqueCount: 4, description: 'Город с самыми преданными коллекционерами' },
        { id: 'london', name: 'Лондон', boutiqueCount: 2, description: 'Европейский центр роскошной моды' },
        { id: 'dubai', name: 'Дубай', boutiqueCount: 2, description: 'Центр ближневосточной роскоши' },
        { id: 'moscow', name: 'Москва', boutiqueCount: 1, description: 'Столица российского люксового рынка' },
        { id: 'milan', name: 'Милан', boutiqueCount: 2, description: 'Итальянская столица высокой моды' },
        { id: 'hongkong', name: 'Гонконг', boutiqueCount: 3, description: 'Азиатский хаб для коллекционеров люкса' }
      ],
      materials: [
        { id: 'crocodile', name: 'Крокодиловая кожа', price: 'от $30,000', rarity: 'Эксклюзивная' },
        { id: 'ostrich', name: 'Страусовая кожа', price: 'от $25,000', rarity: 'Редкая' },
        { id: 'calf', name: 'Телячья кожа', price: 'от $12,000', rarity: 'Классическая' },
        { id: 'lizard', name: 'Кожа ящерицы', price: 'от $20,000', rarity: 'Особая' },
        { id: 'goat', name: 'Козья кожа', price: 'от $15,000', rarity: 'Традиционная' },
        { id: 'canvas', name: 'Холст и кожа', price: 'от $10,000', rarity: 'Повседневная' }
      ],
      sizes: [
        { id: '25', name: '25 см', capacity: 'Мини', description: 'Идеально для вечерних мероприятий' },
        { id: '30', name: '30 см', capacity: 'Маленькая', description: 'Универсальный размер для повседневного использования' },
        { id: '35', name: '35 см', capacity: 'Средняя', description: 'Самый популярный и практичный размер' },
        { id: '40', name: '40 см', capacity: 'Большая', description: 'Для тех, кто ценит вместительность' }
      ],
      collections: [
        { id: 'classic', name: 'Классическая коллекция', year: '1984', description: 'Вечные модели в традиционных материалах' },
        { id: 'limited', name: 'Лимитированная серия', year: 'Ежегодно', description: 'Эксклюзивные модели с уникальным дизайном' },
        { id: 'special', name: 'Специальные выпуски', year: 'По случаю', description: 'Модели, созданные к особым событиям' },
        { id: 'vintage', name: 'Винтажные модели', year: '1980-1990', description: 'Раритетные сумки из архивных коллекций' }
      ],
      // Данные для новых заданий с select в цикле
      selectedWeekDay: '',
      weekDays: [
        { id: 'mon', name: 'Понедельник', fr: 'Lundi' },
        { id: 'tue', name: 'Вторник', fr: 'Mardi' },
        { id: 'wed', name: 'Среда', fr: 'Mercredi' },
        { id: 'thu', name: 'Четверг', fr: 'Jeudi' },
        { id: 'fri', name: 'Пятница', fr: 'Vendredi' },
        { id: 'sat', name: 'Суббота', fr: 'Samedi' },
        { id: 'sun', name: 'Воскресенье', fr: 'Dimanche' }
      ],
      selectedDay: currentDay,
      selectedMonth: currentMonth,
      selectedYear: currentYear,
      // Генерация дней, месяцев и годов
      days: Array.from({ length: 31 }, (_, i) => i + 1),
      months: [
        { id: 1, name: 'Январь', fr: 'Janvier', season: 'Зима' },
        { id: 2, name: 'Февраль', fr: 'Février', season: 'Зима' },
        { id: 3, name: 'Март', fr: 'Mars', season: 'Весна' },
        { id: 4, name: 'Апрель', fr: 'Avril', season: 'Весна' },
        { id: 5, name: 'Май', fr: 'Mai', season: 'Весна' },
        { id: 6, name: 'Июнь', fr: 'Juin', season: 'Лето' },
        { id: 7, name: 'Июль', fr: 'Juillet', season: 'Лето' },
        { id: 8, name: 'Август', fr: 'Août', season: 'Лето' },
        { id: 9, name: 'Сентябрь', fr: 'Septembre', season: 'Осень' },
        { id: 10, name: 'Октябрь', fr: 'Octobre', season: 'Осень' },
        { id: 11, name: 'Ноябрь', fr: 'Novembre', season: 'Осень' },
        { id: 12, name: 'Декабрь', fr: 'Décembre', season: 'Зима' }
      ],
      years: Array.from({ length: 21 }, (_, i) => currentYear - 10 + i), // 10 лет назад - 10 лет вперед
      // Данные для даты доставки
      deliveryDate: {
        day: currentDay,
        month: currentMonth,
        year: currentYear
      },
      deliveryEstimate: ''
    }
  },
  methods: {
    toggleItem: function() {
      this.styles.hidden = !this.styles.hidden;
      this.showStatus = this.styles.hidden ? 'скрыта' : 'показана';
    },
    // Задание с textarea: получение массива слов
    getWords: function() {
      this.wordsList = this.textareaText.trim().split(/\s+/).filter(word => word.length > 0);
    },
    // Метод для получения названия особенности по ID
    getFeatureName: function(featureId) {
      const feature = this.availableFeatures.find(f => f.id === featureId);
      return feature ? feature.name : featureId;
    },
    // Метод для правильного склонения слова "особенность"
    getWordForm: function(count) {
      if (count % 10 === 1 && count % 100 !== 11) {
        return 'особенность';
      } else if ([2, 3, 4].includes(count % 10) && ![12, 13, 14].includes(count % 100)) {
        return 'особенности';
      } else {
        return 'особенностей';
      }
    },
    // Метод для получения приветствия на выбранном языке
    getGreeting: function(langId) {
      const lang = this.availableLanguages.find(l => l.id === langId);
      return lang ? lang.greeting : 'Выберите язык для приветствия';
    },
    // Метод для получения информации о выбранной стране
    getCountryInfo: function(countryId) {
      const country = this.availableCountries.find(c => c.id === countryId);
      return country || null;
    },
    // Метод для получения названия языка по ID
    getLanguageName: function(langId) {
      const lang = this.availableLanguages.find(l => l.id === langId);
      return lang ? lang.name : langId;
    },
    // Метод для получения названия страны по ID
    getCountryName: function(countryId) {
      const country = this.availableCountries.find(c => c.id === countryId);
      return country ? country.name : countryId;
    },
    // Метод для получения информации о выбранном городе
    getCityInfo: function(cityId) {
      const city = this.cities.find(c => c.id === cityId);
      return city || null;
    },
    // Метод для получения информации о выбранном материале
    getMaterialInfo: function(materialId) {
      const material = this.materials.find(m => m.id === materialId);
      return material || null;
    },
    // Метод для получения информации о выбранном размере
    getSizeInfo: function(sizeId) {
      const size = this.sizes.find(s => s.id === sizeId);
      return size || null;
    },
    // Метод для получения информации о выбранной коллекции
    getCollectionInfo: function(collectionId) {
      const collection = this.collections.find(c => c.id === collectionId);
      return collection || null;
    },
    // Метод для получения названия дня недели по ID
    getWeekDayName: function(dayId) {
      const day = this.weekDays.find(d => d.id === dayId);
      return day ? day.name : dayId;
    },
    // Метод для получения названия месяца по ID
    getMonthName: function(monthId) {
      const month = this.months.find(m => m.id === monthId);
      return month ? month.name : monthId;
    },
    // Метод для получения сезона по месяцу
    getSeason: function(monthId) {
      const month = this.months.find(m => m.id === monthId);
      return month ? month.season : 'Не определен';
    },
    // Метод для расчета даты доставки
    calculateDelivery: function() {
      const today = new Date();
      const delivery = new Date(this.deliveryDate.year, this.deliveryDate.month - 1, this.deliveryDate.day);
      
      // Расчет времени изготовления в зависимости от выбранных параметров
      let productionTime = 180; // 6 месяцев по умолчанию
      
      if (this.selectedMaterial === 'crocodile') productionTime = 360; // 12 месяцев
      if (this.selectedMaterial === 'ostrich') productionTime = 300; // 10 месяцев
      
      const deliveryDate = new Date(today.getTime() + productionTime * 24 * 60 * 60 * 1000);
      
      // Форматирование даты доставки
      const options = { year: 'numeric', month: 'long', day: 'numeric' };
      this.deliveryEstimate = deliveryDate.toLocaleDateString('ru-RU', options);
      
      return this.deliveryEstimate;
    },
    // Метод для получения французского названия дня недели
    getWeekDayFrench: function(dayId) {
      const day = this.weekDays.find(d => d.id === dayId);
      return day ? day.fr : '';
    },
    // Метод для получения французского названия месяца
    getMonthFrench: function(monthId) {
      const month = this.months.find(m => m.id === monthId);
      return month ? month.fr : '';
    }
  },
  computed: {
    // Вычисляемое свойство для форматирования текущей даты
    formattedCurrentDate() {
      const today = new Date();
      const options = { year: 'numeric', month: 'long', day: 'numeric', weekday: 'long' };
      return today.toLocaleDateString('ru-RU', options);
    },
    // Вычисляемое свойство для выбранной даты
    formattedSelectedDate() {
      const monthName = this.getMonthName(this.selectedMonth);
      const dayOfWeek = this.getWeekDayName(this.selectedWeekDay);
      return `${this.selectedDay} ${monthName} ${this.selectedYear} года${dayOfWeek ? ` (${dayOfWeek})` : ''}`;
    },
    // Вычисляемое свойство для даты доставки
    formattedDeliveryDate() {
      if (!this.deliveryDate.day || !this.deliveryDate.month || !this.deliveryDate.year) {
        return 'Выберите дату';
      }
      const monthName = this.getMonthName(this.deliveryDate.month);
      return `${this.deliveryDate.day} ${monthName} ${this.deliveryDate.year} года`;
    },
    // Вычисляемое свойство для французской даты
    frenchDate() {
      const dayFrench = this.getWeekDayFrench(this.selectedWeekDay);
      const monthFrench = this.getMonthFrench(this.selectedMonth);
      return `${dayFrench ? dayFrench + ', ' : ''}${this.selectedDay} ${monthFrench} ${this.selectedYear}`;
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
    
    <!-- Задание с одиночным checkbox -->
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
    
    <!-- Задание с массивом checkbox -->
    <div class="checkbox-array-section">
      <h2>Особенности сумки Birkin</h2>
      
      <div class="checkbox-array-task">
        <h3>Задание 1: Выбор особенностей</h3>
        <p>Выберите особенности, которые вас интересуют в сумке Birkin:</p>
        
        <div class="features-checkbox-group">
          <div class="checkbox-item" v-for="feature in availableFeatures" :key="feature.id">
            <label class="checkbox-label">
              <input type="checkbox" v-model="selectedFeatures" :value="feature.id">
              {{ feature.name }}
            </label>
          </div>
        </div>
        
        <div class="checkbox-status">
          <p>Выбранные особенности (массив): {{ selectedFeatures }}</p>
          <p>Количество выбранных особенностей: {{ selectedFeatures.length }}</p>
        </div>
      </div>
      
      <div class="checkbox-array-task">
        <h3>Задание 2: Список выбранных особенностей</h3>
        <p>Ваш выбор особенностей сумки Birkin:</p>
        
        <div v-if="selectedFeatures.length > 0">
          <ul class="features-list">
            <li v-for="featureId in selectedFeatures" :key="featureId">
              {{ getFeatureName(featureId) }}
            </li>
          </ul>
          
          <p class="selected-count">
            Всего выбрано: {{ selectedFeatures.length }} {{ getWordForm(selectedFeatures.length) }}
          </p>
        </div>
        
        <div v-else class="no-selection">
          <p>Вы еще не выбрали ни одной особенности.</p>
          <p>Отметьте особенности, которые вас интересуют, в форме выше.</p>
        </div>
      </div>
    </div>
    
    <!-- Задание с радио-кнопками (языки) -->
    <div class="radio-section">
      <h2>Международный мир Hermès</h2>
      
      <div class="radio-task">
        <h3>Задание 1: Выбор родного языка</h3>
        <p>Выберите ваш родной язык для персонализированного приветствия:</p>
        
        <div class="radio-group">
          <div class="radio-item" v-for="lang in availableLanguages" :key="lang.id">
            <label class="radio-label">
              <input 
                type="radio" 
                v-model="selectedLanguage" 
                :value="lang.id"
                name="language"
              >
              <span class="radio-custom"></span>
              {{ lang.name }}
            </label>
          </div>
        </div>
        
        <div class="selection-result">
          <p v-if="selectedLanguage">
            <strong>Вы выбрали язык:</strong> {{ getLanguageName(selectedLanguage) }}
          </p>
          <p v-else class="no-selection-msg">
            Пожалуйста, выберите ваш родной язык
          </p>
        </div>
        
        <!-- Задание 2: Приветствие на выбранном языке -->
        <div class="greeting-section" v-if="selectedLanguage">
          <h4>Приветствие на выбранном языке:</h4>
          <div class="greeting-box">
            <p class="greeting-text">{{ getGreeting(selectedLanguage) }}</p>
            <p class="language-info">
              Вы видите приветствие на языке: <strong>{{ getLanguageName(selectedLanguage) }}</strong>
            </p>
          </div>
          
          <!-- Дополнительно: показываем все приветствия для сравнения -->
          <div class="all-greetings">
            <h5>Все доступные приветствия:</h5>
            <div class="greeting-comparison">
              <div 
                v-for="lang in availableLanguages" 
                :key="lang.id"
                :class="['greeting-item', { active: selectedLanguage === lang.id }]"
              >
                <p class="lang-name">{{ lang.name }}:</p>
                <p class="greeting">{{ lang.greeting }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Дополнительное задание с радио-кнопками (страны) -->
      <div class="radio-task">
        <h3>Задание 2: Выбор страны происхождения клиента</h3>
        <p>Выберите страну, из которой вы чаще всего покупаете изделия Hermès:</p>
        
        <div class="radio-group">
          <div class="radio-item" v-for="country in availableCountries" :key="country.id">
            <label class="radio-label">
              <input 
                type="radio" 
                v-model="selectedCountry" 
                :value="country.id"
                name="country"
              >
              <span class="radio-custom"></span>
              {{ country.name }}
            </label>
          </div>
        </div>
        
        <!-- Информация о выбранной стране -->
        <div v-if="selectedCountry" class="country-info-section">
          <div class="country-info-card">
            <h4>Информация о {{ getCountryName(selectedCountry) }}:</h4>
            <div class="country-details">
              <p><strong>Столица:</strong> {{ getCountryInfo(selectedCountry).capital }}</p>
              <p><strong>Описание:</strong> {{ getCountryInfo(selectedCountry).description }}</p>
              <p><strong>Статус в мире Hermès:</strong> 
                <span :class="{
                  'high-status': selectedCountry === 'france',
                  'medium-status': ['usa', 'japan'].includes(selectedCountry),
                  'low-status': ['uae', 'china'].includes(selectedCountry)
                }">
                  {{
                    selectedCountry === 'france' ? 'Ведущий рынок (родина бренда)' :
                    ['usa', 'japan'].includes(selectedCountry) ? 'Ключевой рынок' :
                    'Развивающийся рынок'
                  }}
                </span>
              </p>
            </div>
          </div>
        </div>
        
        <div v-else class="no-selection">
          <p>Выберите страну, чтобы увидеть информацию о её роли в мире Hermès</p>
        </div>
      </div>
    </div>
    
    <!-- Задание с select -->
    <div class="select-section">
      <h2>Конфигуратор вашей сумки Birkin</h2>
      
      <!-- Задание 1: Выбор города -->
      <div class="select-task">
        <h3>Задание 1: Выбор города проживания</h3>
        <p>В каком городе вы живете? Выберите город из списка:</p>
        
        <div class="select-control">
          <label class="select-label">
            <span class="label-text">Ваш город:</span>
            <select v-model="selectedCity" class="custom-select">
              <option value="" disabled>Выберите город</option>
              <option v-for="city in cities" :key="city.id" :value="city.id">
                {{ city.name }}
              </option>
            </select>
          </label>
          
          <div class="select-status">
            <p v-if="selectedCity">
              <strong>Вы выбрали город:</strong> {{ getCityInfo(selectedCity).name }}
            </p>
            <p v-else class="no-selection-msg">
              Пожалуйста, выберите ваш город
            </p>
          </div>
        </div>
        
        <!-- Информация о выбранном городе -->
        <div v-if="selectedCity" class="city-info-section">
          <div class="info-card">
            <h4>Информация о {{ getCityInfo(selectedCity).name }} в мире Hermès:</h4>
            <div class="info-details">
              <p><strong>Описание:</strong> {{ getCityInfo(selectedCity).description }}</p>
              <p><strong>Количество бутиков Hermès:</strong> {{ getCityInfo(selectedCity).boutiqueCount }}</p>
              <p><strong>Доступность сумок Birkin:</strong> 
                <span :class="{
                  'high-availability': ['paris', 'newyork', 'tokyo'].includes(selectedCity),
                  'medium-availability': ['london', 'dubai', 'hongkong'].includes(selectedCity),
                  'low-availability': ['moscow', 'milan'].includes(selectedCity)
                }">
                  {{
                    ['paris', 'newyork', 'tokyo'].includes(selectedCity) ? 'Высокая (приоритетный город)' :
                    ['london', 'dubai', 'hongkong'].includes(selectedCity) ? 'Средняя (ключевой рынок)' :
                    'Ограниченная (специальные заказы)'
                  }}
                </span>
              </p>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Дополнительные задания с select -->
      <div class="select-configuration">
        <h3>Задание 2: Конфигурация вашей идеальной сумки Birkin</h3>
        <p>Создайте конфигурацию вашей будущей сумки Birkin:</p>
        
        <div class="configuration-form">
          <div class="form-group">
            <label class="form-label">
              <span class="label-text">Выберите материал:</span>
              <select v-model="selectedMaterial" class="custom-select">
                <option value="" disabled>Выберите материал</option>
                <option v-for="material in materials" :key="material.id" :value="material.id">
                  {{ material.name }}
                </option>
              </select>
            </label>
          </div>
          
          <div class="form-group">
            <label class="form-label">
              <span class="label-text">Выберите размер:</span>
              <select v-model="selectedSize" class="custom-select">
                <option value="" disabled>Выберите размер</option>
                <option v-for="size in sizes" :key="size.id" :value="size.id">
                  {{ size.name }}
                </option>
              </select>
            </label>
          </div>
          
          <div class="form-group">
            <label class="form-label">
              <span class="label-text">Выберите коллекцию:</span>
              <select v-model="selectedCollection" class="custom-select">
                <option value="" disabled>Выберите коллекцию</option>
                <option v-for="collection in collections" :key="collection.id" :value="collection.id">
                  {{ collection.name }}
                </option>
              </select>
            </label>
          </div>
        </div>
        
        <!-- Сводка выбранной конфигурации -->
        <div v-if="selectedMaterial || selectedSize || selectedCollection" class="configuration-summary">
          <h4>Ваша конфигурация:</h4>
          
          <div class="summary-details">
            <div v-if="selectedMaterial" class="summary-item">
              <p><strong>Материал:</strong> {{ getMaterialInfo(selectedMaterial).name }}</p>
              <p class="detail-info">Ценовой диапазон: {{ getMaterialInfo(selectedMaterial).price }}</p>
              <p class="detail-info">Редкость: {{ getMaterialInfo(selectedMaterial).rarity }}</p>
            </div>
            
            <div v-if="selectedSize" class="summary-item">
              <p><strong>Размер:</strong> {{ getSizeInfo(selectedSize).name }}</p>
              <p class="detail-info">Вместимость: {{ getSizeInfo(selectedSize).capacity }}</p>
              <p class="detail-info">Описание: {{ getSizeInfo(selectedSize).description }}</p>
            </div>
            
            <div v-if="selectedCollection" class="summary-item">
              <p><strong>Коллекция:</strong> {{ getCollectionInfo(selectedCollection).name }}</p>
              <p class="detail-info">Год: {{ getCollectionInfo(selectedCollection).year }}</p>
              <p class="detail-info">Особенности: {{ getCollectionInfo(selectedCollection).description }}</p>
            </div>
            
            <!-- Итоговая информация -->
            <div v-if="selectedMaterial && selectedSize && selectedCollection" class="total-summary">
              <div class="total-card">
                <h5>Итоговая конфигурация:</h5>
                <p class="total-text">
                  Вы выбрали сумку Birkin {{ getSizeInfo(selectedSize).name }} 
                  из {{ getMaterialInfo(selectedMaterial).name.toLowerCase() }} 
                  из коллекции "{{ getCollectionInfo(selectedCollection).name }}"
                </p>
                <p class="total-status">
                  <span :class="{
                    'exclusive': getMaterialInfo(selectedMaterial).rarity === 'Эксклюзивная',
                    'rare': getMaterialInfo(selectedMaterial).rarity === 'Редкая',
                    'classic': getMaterialInfo(selectedMaterial).rarity === 'Классическая'
                  }">
                    {{
                      getMaterialInfo(selectedMaterial).rarity === 'Эксклюзивная' ? 'Эксклюзивная конфигурация' :
                      getMaterialInfo(selectedMaterial).rarity === 'Редкая' ? 'Редкая конфигурация' :
                      'Классическая конфигурация'
                    }}
                  </span>
                </p>
                <p class="waiting-time">
                  <strong>Ожидание изготовления:</strong> 
                  {{
                    getMaterialInfo(selectedMaterial).rarity === 'Эксклюзивная' ? '12-24 месяца' :
                    getMaterialInfo(selectedMaterial).rarity === 'Редкая' ? '8-16 месяцев' :
                    '6-12 месяцев'
                  }}
                </p>
              </div>
            </div>
          </div>
        </div>
        
        <div v-else class="no-configuration">
          <p>Настройте параметры вашей будущей сумки Birkin</p>
        </div>
      </div>
    </div>
    
    <!-- Новые задания с select в цикле -->
    <div class="select-loop-section">
      <h2>Календарь Hermès: планирование покупки</h2>
      
      <!-- Задание 1: Дни недели -->
      <div class="select-loop-task">
        <h3>Задание 1: Выбор дня недели</h3>
        <p>Выберите день недели для визита в бутик Hermès:</p>
        
        <div class="select-loop-control">
          <label class="select-loop-label">
            <span class="label-text">День недели:</span>
            <select v-model="selectedWeekDay" class="custom-select">
              <option value="" disabled>Выберите день недели</option>
              <option v-for="day in weekDays" :key="day.id" :value="day.id">
                {{ day.name }}
              </option>
            </select>
          </label>
          
          <div class="select-loop-status">
            <p v-if="selectedWeekDay">
              <strong>Вы выбрали:</strong> {{ getWeekDayName(selectedWeekDay) }}
            </p>
            <p v-else class="no-selection-msg">
              Пожалуйста, выберите день недели
            </p>
          </div>
        </div>
        
        <!-- Информация о выбранном дне -->
        <div v-if="selectedWeekDay" class="day-info-section">
          <div class="info-card">
            <h4>Информация о {{ getWeekDayName(selectedWeekDay) }}:</h4>
            <div class="info-details">
              <p><strong>Французское название:</strong> {{ getWeekDayFrench(selectedWeekDay) }}</p>
              <p><strong>Рекомендация по посещению:</strong> 
                <span :class="{
                  'best-day': ['tue', 'wed', 'thu'].includes(selectedWeekDay),
                  'good-day': ['mon', 'fri'].includes(selectedWeekDay),
                  'weekend': ['sat', 'sun'].includes(selectedWeekDay)
                }">
                  {{
                    ['tue', 'wed', 'thu'].includes(selectedWeekDay) ? 'Лучшие дни для посещения (меньше очередей)' :
                    ['mon', 'fri'].includes(selectedWeekDay) ? 'Хорошие дни для посещения' :
                    'Выходные - возможно больше посетителей'
                  }}
                </span>
              </p>
              <p><strong>График работы бутиков Hermès:</strong> 10:00 - 19:00 (пн-сб), 11:00 - 18:00 (вс)</p>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Задание 2 и 3: Выбор даты -->
      <div class="select-loop-task">
        <h3>Задание 2 и 3: Выбор даты планируемой покупки</h3>
        <p>Выберите дату, когда вы планируете приобрести сумку Birkin:</p>
        
        <div class="current-date-info">
          <p><strong>Сегодняшняя дата:</strong> {{ formattedCurrentDate }}</p>
          <p><strong>Дата по умолчанию (текущая):</strong> {{ formattedSelectedDate }}</p>
        </div>
        
        <div class="date-selectors">
          <div class="date-selector-group">
            <label class="date-selector-label">
              <span class="label-text">День:</span>
              <select v-model="selectedDay" class="custom-select date-select">
                <option v-for="day in days" :key="day" :value="day">
                  {{ day }}
                </option>
              </select>
            </label>
          </div>
          
          <div class="date-selector-group">
            <label class="date-selector-label">
              <span class="label-text">Месяц:</span>
              <select v-model="selectedMonth" class="custom-select date-select">
                <option v-for="month in months" :key="month.id" :value="month.id">
                  {{ month.name }}
                </option>
              </select>
            </label>
          </div>
          
          <div class="date-selector-group">
            <label class="date-selector-label">
              <span class="label-text">Год:</span>
              <select v-model="selectedYear" class="custom-select date-select">
                <option v-for="year in years" :key="year" :value="year">
                  {{ year }}
                </option>
              </select>
            </label>
          </div>
        </div>
        
        <div class="date-result-section">
          <div class="date-result-card">
            <h4>Выбранная дата:</h4>
            <div class="date-details">
              <p class="selected-date">{{ formattedSelectedDate }}</p>
              <p><strong>Сезон:</strong> {{ getSeason(selectedMonth) }}</p>
              <p><strong>Французская дата:</strong> {{ frenchDate }}</p>
              
              <!-- Расчетное время доставки -->
              <div v-if="selectedMaterial" class="delivery-estimate">
                <p><strong>Расчетное время изготовления:</strong> 
                  {{
                    selectedMaterial === 'crocodile' ? '12-24 месяца' :
                    selectedMaterial === 'ostrich' ? '8-16 месяцев' :
                    '6-12 месяцев'
                  }}
                </p>
                <p><strong>Примерная дата получения:</strong> 
                  <button @click="calculateDelivery" class="calculate-btn">
                    Рассчитать
                  </button>
                  <span v-if="deliveryEstimate" class="delivery-date">{{ deliveryEstimate }}</span>
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Дополнительное задание: Выбор даты доставки -->
      <div class="select-loop-task">
        <h3>Дополнительное задание: Выбор желаемой даты доставки</h3>
        <p>Выберите дату, к которой вы хотели бы получить вашу сумку Birkin:</p>
        
        <div class="delivery-date-selectors">
          <div class="date-selector-group">
            <label class="date-selector-label">
              <span class="label-text">День доставки:</span>
              <select v-model="deliveryDate.day" class="custom-select date-select">
                <option v-for="day in days" :key="'delivery-' + day" :value="day">
                  {{ day }}
                </option>
              </select>
            </label>
          </div>
          
          <div class="date-selector-group">
            <label class="date-selector-label">
              <span class="label-text">Месяц доставки:</span>
              <select v-model="deliveryDate.month" class="custom-select date-select">
                <option v-for="month in months" :key="'delivery-' + month.id" :value="month.id">
                  {{ month.name }}
                </option>
              </select>
            </label>
          </div>
          
          <div class="date-selector-group">
            <label class="date-selector-label">
              <span class="label-text">Год доставки:</span>
              <select v-model="deliveryDate.year" class="custom-select date-select">
                <option v-for="year in years" :key="'delivery-' + year" :value="year">
                  {{ year }}
                </option>
              </select>
            </label>
          </div>
        </div>
        
        <div class="delivery-result">
          <div class="delivery-info-card">
            <h4>Желаемая дата доставки:</h4>
            <div class="delivery-details">
              <p class="delivery-date-text">{{ formattedDeliveryDate }}</p>
              
              <!-- Проверка на реалистичность даты -->
              <div v-if="deliveryDate.year && deliveryDate.month && deliveryDate.day" class="date-validation">
                <p :class="{
                  'realistic-date': new Date(deliveryDate.year, deliveryDate.month - 1, deliveryDate.day) > new Date(new Date().getFullYear() + 1, new Date().getMonth(), new Date().getDate()),
                  'unrealistic-date': new Date(deliveryDate.year, deliveryDate.month - 1, deliveryDate.day) <= new Date(new Date().getFullYear() + 1, new Date().getMonth(), new Date().getDate())
                }">
                  <strong>Реалистичность даты:</strong> 
                  {{
                    new Date(deliveryDate.year, deliveryDate.month - 1, deliveryDate.day) > new Date(new Date().getFullYear() + 1, new Date().getMonth(), new Date().getDate()) 
                    ? '✅ Реалистичная дата (учитывая время изготовления)' 
                    : '❌ Не очень реалистичная дата (слишком скоро)'
                  }}
                </p>
              </div>
            </div>
          </div>
        </div>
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
        <h3>Задание: Редактор описания</h3>
        <p>Введите подробное описание сумки Birkin:</p>
        <textarea v-model="textareaText" placeholder="Опишите особенности, материалы и историю сумки..."></textarea>
        <p class="output">Ваше описание: {{ textareaText }}</p>
        
        <button @click="getWords" class="toggle-btn" style="width: auto; margin: 15px 0;">
          Разбить на слова
        </button>
        
        <div v-if="wordsList.length > 0" class="words-section">
          <h4>Слова в описании:</h4>
          <ul class="words-list">
            <li v-for="(word, index) in wordsList" :key="index">
              {{ word }} ({{ word.length }} символов)
            </li>
          </ul>
          <p class="word-count">Всего слов: {{ wordsList.length }}</p>
        </div>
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

h1, h2, h3, h4, h5 {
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

h5 {
  color: #8b7355;
  font-size: 16px;
  margin-top: 15px;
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
  margin: 20px 0;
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

/* Стили для раздела с одиночным checkbox */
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

/* Стили для раздела с массивом checkbox */
.checkbox-array-section {
  margin-top: 40px;
  padding: 25px;
  background-color: #fffefb;
  border-radius: 12px;
  border: 1px solid #e8d4b2;
}

.checkbox-array-task {
  margin: 20px 0;
  padding: 20px;
  background-color: #f9f7f3;
  border-radius: 10px;
  border-left: 4px solid #8b7355;
}

.checkbox-array-task p {
  padding: 10px;
  margin: 10px 0;
  background-color: #fffefb;
}

.features-checkbox-group {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 15px;
  margin: 20px 0;
  padding: 20px;
  background-color: white;
  border-radius: 8px;
}

.features-checkbox-group .checkbox-item {
  padding: 10px;
  background-color: #f9f9f9;
  border-radius: 6px;
  border: 1px solid #e8d4b2;
  transition: all 0.3s;
}

.features-checkbox-group .checkbox-item:hover {
  background-color: #f5f0e6;
  border-color: #a0522d;
}

.features-list {
  list-style-type: none;
  padding: 0;
  margin: 20px 0;
}

.features-list li {
  padding: 12px 20px;
  margin: 8px 0;
  background-color: white;
  border-left: 4px solid #a0522d;
  border-radius: 4px;
  font-size: 16px;
  color: #5d4037;
  box-shadow: 0 2px 5px rgba(139, 115, 85, 0.1);
  transition: transform 0.2s;
}

.features-list li:hover {
  transform: translateX(5px);
  background-color: #f5f0e6;
}

.selected-count {
  background-color: #e3f2fd !important;
  border-left: 4px solid #2196f3 !important;
  color: #0d47a1 !important;
  font-weight: 500;
  text-align: center;
}

.no-selection {
  padding: 25px;
  background-color: #fff3cd;
  border-radius: 8px;
  border-left: 4px solid #ffc107;
  text-align: center;
}

.no-selection p {
  background-color: transparent !important;
  color: #856404 !important;
  font-style: italic;
}

/* Стили для раздела с радио-кнопками */
.radio-section {
  margin-top: 40px;
  padding: 25px;
  background-color: #fffefb;
  border-radius: 12px;
  border: 1px solid #e8d4b2;
}

.radio-task {
  margin: 20px 0;
  padding: 20px;
  background-color: #f9f7f3;
  border-radius: 10px;
  border-left: 4px solid #8b7355;
}

.radio-task p {
  padding: 10px;
  margin: 10px 0;
  background-color: #fffefb;
}

.radio-group {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 12px;
  margin: 20px 0;
  padding: 20px;
  background-color: white;
  border-radius: 8px;
}

.radio-item {
  padding: 10px;
  background-color: #f9f9f9;
  border-radius: 6px;
  border: 1px solid #e8d4b2;
  transition: all 0.3s;
}

.radio-item:hover {
  background-color: #f5f0e6;
  border-color: #a0522d;
}

.radio-label {
  display: flex;
  align-items: center;
  font-size: 16px;
  font-weight: 500;
  color: #5d4037;
  cursor: pointer;
  position: relative;
}

.radio-label input[type="radio"] {
  position: absolute;
  opacity: 0;
  cursor: pointer;
}

.radio-custom {
  position: relative;
  display: inline-block;
  width: 20px;
  height: 20px;
  margin-right: 12px;
  background-color: white;
  border: 2px solid #8b7355;
  border-radius: 50%;
  transition: all 0.3s;
}

.radio-label input[type="radio"]:checked ~ .radio-custom {
  background-color: #a0522d;
  border-color: #a0522d;
}

.radio-label input[type="radio"]:checked ~ .radio-custom::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 8px;
  height: 8px;
  background-color: white;
  border-radius: 50%;
}

.selection-result {
  padding: 15px;
  background-color: #f0f9eb;
  border-radius: 8px;
  border-left: 4px solid #67c23a;
  margin: 15px 0;
}

.selection-result p {
  background-color: transparent !important;
  margin: 5px 0 !important;
  padding: 0 !important;
  color: #3c763d !important;
  font-family: 'Arial', sans-serif;
}

.no-selection-msg {
  color: #856404 !important;
  font-style: italic;
  text-align: center;
  background-color: #fff3cd !important;
  padding: 15px !important;
  margin: 10px 0 !important;
}

.greeting-section {
  margin-top: 25px;
  padding: 20px;
  background-color: #f5f0e6;
  border-radius: 10px;
}

.greeting-box {
  padding: 20px;
  background-color: white;
  border-radius: 8px;
  border-left: 4px solid #a0522d;
  margin-bottom: 20px;
}

.greeting-text {
  font-size: 20px !important;
  font-weight: bold !important;
  color: #a0522d !important;
  text-align: center;
  font-style: italic;
}

.language-info {
  text-align: center;
  color: #8b7355 !important;
  font-size: 14px !important;
  margin-top: 10px !important;
}

.all-greetings {
  margin-top: 20px;
}

.greeting-comparison {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 15px;
  margin-top: 15px;
}

.greeting-item {
  padding: 15px;
  background-color: white;
  border-radius: 6px;
  border: 1px solid #e8d4b2;
  transition: all 0.3s;
}

.greeting-item.active {
  border-color: #a0522d;
  background-color: #f5f0e6;
  box-shadow: 0 0 10px rgba(160, 82, 45, 0.2);
}

.greeting-item .lang-name {
  font-weight: bold !important;
  color: #8b7355 !important;
  margin-bottom: 5px !important;
  padding: 0 !important;
}

.greeting-item .greeting {
  font-size: 14px !important;
  color: #5d4037 !important;
  padding: 0 !important;
  margin: 0 !important;
}

.country-info-section {
  margin-top: 25px;
}

.country-info-card {
  padding: 25px;
  background-color: #e3f2fd;
  border-radius: 10px;
  border-left: 4px solid #2196f3;
}

.country-details {
  padding: 15px;
  background-color: white;
  border-radius: 8px;
  margin-top: 15px;
}

.country-details p {
  padding: 8px 0 !important;
  margin: 5px 0 !important;
  background-color: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

.high-status {
  color: #a0522d;
  font-weight: bold;
}

.medium-status {
  color: #8b7355;
  font-weight: bold;
}

.low-status {
  color: #5d4037;
  font-weight: bold;
}

/* Стили для раздела с select */
.select-section {
  margin-top: 40px;
  padding: 25px;
  background-color: #fffefb;
  border-radius: 12px;
  border: 1px solid #e8d4b2;
}

.select-task {
  margin: 20px 0;
  padding: 20px;
  background-color: #f9f7f3;
  border-radius: 10px;
  border-left: 4px solid #8b7355;
}

.select-task p {
  padding: 10px;
  margin: 10px 0;
  background-color: #fffefb;
}

.select-control {
  padding: 20px;
  background-color: white;
  border-radius: 8px;
  margin-bottom: 20px;
}

.select-label {
  display: flex;
  flex-direction: column;
  font-size: 18px;
  font-weight: 500;
  color: #5d4037;
  margin-bottom: 15px;
}

.label-text {
  margin-bottom: 8px;
  font-weight: 600;
  color: #8b7355;
}

.custom-select {
  padding: 12px 15px;
  border: 1px solid #d4c5a8;
  border-radius: 6px;
  font-size: 16px;
  font-family: 'Arial', sans-serif;
  background-color: white;
  color: #5d4037;
  cursor: pointer;
  transition: all 0.3s;
  appearance: none;
  background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='%238b7355' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3e%3cpolyline points='6 9 12 15 18 9'%3e%3c/polyline%3e%3c/svg%3e");
  background-repeat: no-repeat;
  background-position: right 15px center;
  background-size: 16px;
  padding-right: 40px;
}

.custom-select:focus {
  outline: none;
  border-color: #a0522d;
  box-shadow: 0 0 0 2px rgba(160, 82, 45, 0.1);
}

.custom-select option {
  padding: 10px;
  background-color: white;
  color: #5d4037;
}

.select-status {
  margin-top: 15px;
}

.select-status p {
  background-color: #f0f9eb !important;
  border-left: 4px solid #67c23a !important;
  color: #3c763d !important;
  padding: 15px !important;
  margin: 10px 0 !important;
}

.city-info-section {
  margin-top: 25px;
}

.info-card {
  padding: 25px;
  background-color: #f5f0e6;
  border-radius: 10px;
  border-left: 4px solid #a0522d;
}

.info-details {
  padding: 15px;
  background-color: white;
  border-radius: 8px;
  margin-top: 15px;
}

.info-details p {
  padding: 8px 0 !important;
  margin: 5px 0 !important;
  background-color: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

.high-availability {
  color: #67c23a;
  font-weight: bold;
}

.medium-availability {
  color: #e6a23c;
  font-weight: bold;
}

.low-availability {
  color: #f56c6c;
  font-weight: bold;
}

.select-configuration {
  margin: 20px 0;
  padding: 20px;
  background-color: #f9f7f3;
  border-radius: 10px;
  border-left: 4px solid #8b7355;
}

.configuration-form {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin: 20px 0;
  padding: 20px;
  background-color: white;
  border-radius: 8px;
}

.form-group {
  margin-bottom: 15px;
}

.form-label {
  display: flex;
  flex-direction: column;
  font-size: 16px;
  font-weight: 500;
  color: #5d4037;
}

.configuration-summary {
  margin-top: 25px;
}

.summary-details {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin-top: 15px;
}

.summary-item {
  padding: 20px;
  background-color: #f5f0e6;
  border-radius: 8px;
  border-left: 4px solid #8b7355;
}

.summary-item p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
}

.detail-info {
  font-size: 14px !important;
  color: #8b7355 !important;
  font-style: italic;
}

.total-summary {
  grid-column: 1 / -1;
  margin-top: 20px;
}

.total-card {
  padding: 25px;
  background-color: #e3f2fd;
  border-radius: 10px;
  border-left: 4px solid #2196f3;
}

.total-text {
  background-color: white !important;
  padding: 15px !important;
  border-radius: 6px;
  font-size: 18px !important;
  color: #0d47a1 !important;
}

.total-status {
  margin-top: 15px !important;
  text-align: center;
}

.exclusive {
  color: #a0522d;
  font-weight: bold;
  font-size: 18px;
}

.rare {
  color: #8b7355;
  font-weight: bold;
  font-size: 18px;
}

.classic {
  color: #5d4037;
  font-weight: bold;
  font-size: 18px;
}

.waiting-time {
  background-color: white !important;
  padding: 12px !important;
  border-radius: 6px;
  text-align: center;
  margin-top: 15px !important;
  color: #5d4037 !important;
}

.no-configuration {
  padding: 25px;
  background-color: #fff3cd;
  border-radius: 8px;
  border-left: 4px solid #ffc107;
  text-align: center;
  margin-top: 20px;
}

.no-configuration p {
  background-color: transparent !important;
  color: #856404 !important;
  font-style: italic;
}

/* Стили для новых заданий с select в цикле */
.select-loop-section {
  margin-top: 40px;
  padding: 25px;
  background-color: #fffefb;
  border-radius: 12px;
  border: 1px solid #e8d4b2;
}

.select-loop-task {
  margin: 20px 0;
  padding: 20px;
  background-color: #f9f7f3;
  border-radius: 10px;
  border-left: 4px solid #8b7355;
}

.select-loop-task p {
  padding: 10px;
  margin: 10px 0;
  background-color: #fffefb;
}

.select-loop-control {
  padding: 20px;
  background-color: white;
  border-radius: 8px;
  margin-bottom: 20px;
}

.select-loop-label {
  display: flex;
  flex-direction: column;
  font-size: 18px;
  font-weight: 500;
  color: #5d4037;
  margin-bottom: 15px;
}

.select-loop-status {
  margin-top: 15px;
}

.day-info-section {
  margin-top: 25px;
}

.best-day {
  color: #67c23a;
  font-weight: bold;
}

.good-day {
  color: #e6a23c;
  font-weight: bold;
}

.weekend {
  color: #f56c6c;
  font-weight: bold;
}

.current-date-info {
  padding: 20px;
  background-color: #e3f2fd;
  border-radius: 8px;
  margin-bottom: 20px;
}

.current-date-info p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
}

.date-selectors {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 15px;
  margin: 20px 0;
  padding: 20px;
  background-color: white;
  border-radius: 8px;
}

.delivery-date-selectors {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 15px;
  margin: 20px 0;
  padding: 20px;
  background-color: white;
  border-radius: 8px;
}

.date-selector-group {
  margin-bottom: 15px;
}

.date-selector-label {
  display: flex;
  flex-direction: column;
  font-size: 16px;
  font-weight: 500;
  color: #5d4037;
}

.date-select {
  padding: 10px 12px;
  font-size: 16px;
}

.date-result-section {
  margin-top: 25px;
}

.date-result-card {
  padding: 25px;
  background-color: #f5f0e6;
  border-radius: 10px;
  border-left: 4px solid #a0522d;
}

.date-details {
  padding: 15px;
  background-color: white;
  border-radius: 8px;
  margin-top: 15px;
}

.selected-date {
  font-size: 20px !important;
  font-weight: bold !important;
  color: #a0522d !important;
  text-align: center;
  padding: 15px !important;
  background-color: #f0f9eb !important;
  border-left: 4px solid #67c23a !important;
}

.delivery-estimate {
  margin-top: 15px;
  padding: 15px;
  background-color: #e3f2fd;
  border-radius: 8px;
}

.delivery-estimate p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
}

.calculate-btn {
  background-color: #a0522d;
  color: white;
  padding: 8px 15px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  margin-left: 10px;
  transition: background-color 0.3s;
}

.calculate-btn:hover {
  background-color: #8b4513;
}

.delivery-date {
  margin-left: 10px;
  font-weight: bold;
  color: #0d47a1;
}

.delivery-result {
  margin-top: 25px;
}

.delivery-info-card {
  padding: 25px;
  background-color: #e3f2fd;
  border-radius: 10px;
  border-left: 4px solid #2196f3;
}

.delivery-details {
  padding: 15px;
  background-color: white;
  border-radius: 8px;
  margin-top: 15px;
}

.delivery-date-text {
  font-size: 18px !important;
  font-weight: bold !important;
  color: #0d47a1 !important;
  text-align: center;
  padding: 15px !important;
  background-color: white !important;
  border: 2px solid #2196f3 !important;
}

.date-validation {
  margin-top: 15px;
  padding: 15px;
  border-radius: 6px;
}

.realistic-date {
  color: #67c23a !important;
  background-color: #f0f9eb !important;
  border-left: 4px solid #67c23a !important;
}

.unrealistic-date {
  color: #f56c6c !important;
  background-color: #fef0f0 !important;
  border-left: 4px solid #f56c6c !important;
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

.words-section {
  margin-top: 20px;
  padding: 20px;
  background-color: #f5f0e6;
  border-radius: 8px;
}

.words-list {
  list-style-type: none;
  padding: 0;
  margin: 15px 0;
}

.words-list li {
  padding: 10px 15px;
  margin: 5px 0;
  background-color: white;
  border-left: 3px solid #8b7355;
  border-radius: 4px;
  font-family: 'Courier New', monospace;
  color: #5d4037;
}

.word-count {
  background-color: #e3f2fd !important;
  border-left: 4px solid #2196f3 !important;
  color: #0d47a1 !important;
  font-weight: 500;
  text-align: center;
  margin-top: 15px !important;
}
</style>