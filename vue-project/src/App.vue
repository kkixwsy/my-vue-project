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
      // Данные для новых заданий по блокировке
      inputDisabled: true,
      contactInfoDisabled: true,
      contactInfo: '',
      bagQuantity: 1,
      
      // Данные для остального кода остаются без изменений
      checked: true,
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
      textareaText: '',
      wordsList: [],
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
      years: Array.from({ length: 21 }, (_, i) => currentYear - 10 + i),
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
    
    // Методы для новых заданий по блокировке
    toggleInputDisabled: function() {
      this.inputDisabled = !this.inputDisabled;
    },
    
    increaseQuantity: function() {
      if (!this.inputDisabled && this.bagQuantity < 10) {
        this.bagQuantity++;
      }
    },
    
    decreaseQuantity: function() {
      if (!this.inputDisabled && this.bagQuantity > 1) {
        this.bagQuantity--;
      }
    },
    
    resetQuantity: function() {
      this.bagQuantity = 1;
    },
    
    submitContactRequest: function() {
      if (!this.contactInfoDisabled && this.contactInfo.trim() !== '') {
        alert(`Ваш запрос на консультацию отправлен!\nКонтакты: ${this.contactInfo}\n\nМы свяжемся с вами в ближайшее время для обсуждения доступности сумок Birkin.`);
        this.contactInfo = '';
      }
    },
    
    // Остальные методы остаются без изменений
    getWords: function() {
      this.wordsList = this.textareaText.trim().split(/\s+/).filter(word => word.length > 0);
    },
    
    getFeatureName: function(featureId) {
      const feature = this.availableFeatures.find(f => f.id === featureId);
      return feature ? feature.name : featureId;
    },
    
    getWordForm: function(count) {
      if (count % 10 === 1 && count % 100 !== 11) {
        return 'особенность';
      } else if ([2, 3, 4].includes(count % 10) && ![12, 13, 14].includes(count % 100)) {
        return 'особенности';
      } else {
        return 'особенностей';
      }
    },
    
    getGreeting: function(langId) {
      const lang = this.availableLanguages.find(l => l.id === langId);
      return lang ? lang.greeting : 'Выберите язык для приветствия';
    },
    
    getCountryInfo: function(countryId) {
      const country = this.availableCountries.find(c => c.id === countryId);
      return country || null;
    },
    
    getLanguageName: function(langId) {
      const lang = this.availableLanguages.find(l => l.id === langId);
      return lang ? lang.name : langId;
    },
    
    getCountryName: function(countryId) {
      const country = this.availableCountries.find(c => c.id === countryId);
      return country ? country.name : countryId;
    },
    
    getCityInfo: function(cityId) {
      const city = this.cities.find(c => c.id === cityId);
      return city || null;
    },
    
    getMaterialInfo: function(materialId) {
      const material = this.materials.find(m => m.id === materialId);
      return material || null;
    },
    
    getSizeInfo: function(sizeId) {
      const size = this.sizes.find(s => s.id === sizeId);
      return size || null;
    },
    
    getCollectionInfo: function(collectionId) {
      const collection = this.collections.find(c => c.id === collectionId);
      return collection || null;
    },
    
    getWeekDayName: function(dayId) {
      const day = this.weekDays.find(d => d.id === dayId);
      return day ? day.name : dayId;
    },
    
    getMonthName: function(monthId) {
      const month = this.months.find(m => m.id === monthId);
      return month ? month.name : monthId;
    },
    
    getSeason: function(monthId) {
      const month = this.months.find(m => m.id === monthId);
      return month ? month.season : 'Не определен';
    },
    
    calculateDelivery: function() {
      const today = new Date();
      const delivery = new Date(this.deliveryDate.year, this.deliveryDate.month - 1, this.deliveryDate.day);
      
      let productionTime = 180;
      if (this.selectedMaterial === 'crocodile') productionTime = 360;
      if (this.selectedMaterial === 'ostrich') productionTime = 300;
      
      const deliveryDate = new Date(today.getTime() + productionTime * 24 * 60 * 60 * 1000);
      
      const options = { year: 'numeric', month: 'long', day: 'numeric' };
      this.deliveryEstimate = deliveryDate.toLocaleDateString('ru-RU', options);
      
      return this.deliveryEstimate;
    },
    
    getWeekDayFrench: function(dayId) {
      const day = this.weekDays.find(d => d.id === dayId);
      return day ? day.fr : '';
    },
    
    getMonthFrench: function(monthId) {
      const month = this.months.find(m => m.id === monthId);
      return month ? month.fr : '';
    }
  },
  computed: {
    formattedCurrentDate() {
      const today = new Date();
      const options = { year: 'numeric', month: 'long', day: 'numeric', weekday: 'long' };
      return today.toLocaleDateString('ru-RU', options);
    },
    
    formattedSelectedDate() {
      const monthName = this.getMonthName(this.selectedMonth);
      const dayOfWeek = this.getWeekDayName(this.selectedWeekDay);
      return `${this.selectedDay} ${monthName} ${this.selectedYear} года${dayOfWeek ? ` (${dayOfWeek})` : ''}`;
    },
    
    formattedDeliveryDate() {
      if (!this.deliveryDate.day || !this.deliveryDate.month || !this.deliveryDate.year) {
        return 'Выберите дату';
      }
      const monthName = this.getMonthName(this.deliveryDate.month);
      return `${this.deliveryDate.day} ${monthName} ${this.deliveryDate.year} года`;
    },
    
    frenchDate() {
      const dayFrench = this.getWeekDayFrench(this.selectedWeekDay);
      const monthFrench = this.getMonthFrench(this.selectedMonth);
      return `${dayFrench ? dayFrench + ', ' : ''}${this.selectedDay} ${monthFrench} ${this.selectedYear}`;
    },
    
    // Вычисляемое свойство для статуса кнопки блокировки
    buttonText() {
      return this.inputDisabled ? 'Разблокировать поле ввода' : 'Заблокировать поле ввода';
    },
    
    buttonClass() {
      return {
        'toggle-btn': true,
        'disabled-btn': this.inputDisabled,
        'enabled-btn': !this.inputDisabled
      };
    },
    
    // Вычисляемое свойство для статуса поля ввода
    inputStatus() {
      return this.inputDisabled ? 'заблокировано' : 'доступно для ввода';
    },
    
    inputClass() {
      return {
        'quantity-input': true,
        'disabled-input': this.inputDisabled,
        'enabled-input': !this.inputDisabled
      };
    },
    
    // Вычисляемое свойство для кнопок управления количеством
    controlsDisabled() {
      return this.inputDisabled;
    },
    
    // Вычисляемое свойство для поля контактной информации
    contactInputStatus() {
      return this.contactInfoDisabled ? 'заблокировано' : 'доступно для ввода';
    },
    
    contactInputClass() {
      return {
        'contact-input': true,
        'disabled-contact-input': this.contactInfoDisabled,
        'enabled-contact-input': !this.contactInfoDisabled
      };
    },
    
    // Вычисляемое свойство для кнопки отправки
    submitDisabled() {
      return this.contactInfoDisabled || this.contactInfo.trim() === '';
    },
    
    submitButtonClass() {
      return {
        'submit-btn': true,
        'disabled-submit-btn': this.submitDisabled,
        'enabled-submit-btn': !this.submitDisabled
      };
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
    
    <!-- НОВЫЕ ЗАДАНИЯ ПО БЛОКИРОВКЕ ЭЛЕМЕНТОВ -->
    <div class="disabled-section">
      <h2>Управление доступностью элементов формы</h2>
      
      <!-- Задание 1: Кнопка для блокировки/разблокировки инпута -->
      <div class="disabled-task">
        <h3>Задание 1: Управление количеством сумок</h3>
        
        <div class="task-description">
          <p>Используйте кнопку, чтобы поочередно заблокировать и разблокировать поле ввода количества сумок Birkin.</p>
          <p class="status-info">Текущий статус поля ввода: <span :class="{'status-disabled': inputDisabled, 'status-enabled': !inputDisabled}">{{ inputStatus }}</span></p>
        </div>
        
        <div class="input-controls">
          <div class="quantity-control-group">
            <label class="quantity-label">
              <span class="label-text">Количество сумок Birkin:</span>
              <input 
                type="number" 
                v-model="bagQuantity" 
                :disabled="inputDisabled"
                :class="inputClass"
                min="1"
                max="10"
              >
            </label>
            
            <div class="quantity-buttons">
              <button 
                @click="increaseQuantity" 
                :disabled="controlsDisabled"
                class="quantity-btn"
              >
                +
              </button>
              <button 
                @click="decreaseQuantity" 
                :disabled="controlsDisabled"
                class="quantity-btn"
              >
                -
              </button>
              <button 
                @click="resetQuantity" 
                :disabled="controlsDisabled"
                class="reset-btn"
              >
                Сброс
              </button>
            </div>
          </div>
          
          <div class="input-status-display">
            <p>Текущее значение: <span class="quantity-value">{{ bagQuantity }}</span></p>
            <p>Максимально допустимое количество: 10</p>
            <p>Для VIP-клиентов доступно до 3 сумок в год</p>
          </div>
        </div>
        
        <div class="toggle-controls">
          <button 
            @click="toggleInputDisabled" 
            :class="buttonClass"
          >
            {{ buttonText }}
          </button>
          
          <div class="toggle-status">
            <p>Значение свойства inputDisabled: <code>{{ inputDisabled }}</code></p>
            <p>Привязка атрибута disabled: <code>:disabled="inputDisabled"</code></p>
          </div>
        </div>
        
        <div class="explanation">
          <h4>Как это работает:</h4>
          <p>Свойство <code>inputDisabled</code> в data() управляет состоянием поля ввода.</p>
          <p>Метод <code>toggleInputDisabled()</code> меняет значение этого свойства на противоположное.</p>
          <p>Атрибут <code>:disabled</code> на инпуте привязан к этому свойству через директиву <code>v-bind</code>.</p>
          <p>Кнопки управления количеством также используют это свойство для блокировки.</p>
        </div>
      </div>
      
      <!-- Задание 2: Чекбокс для управления блокировкой -->
      <div class="disabled-task">
        <h3>Задание 2: Контактная информация для консультации</h3>
        
        <div class="task-description">
          <p>Отметьте чекбокс, чтобы разблокировать поле для ввода контактной информации.</p>
          <p class="status-info">Текущий статус поля контактов: <span :class="{'status-disabled': contactInfoDisabled, 'status-enabled': !contactInfoDisabled}">{{ contactInputStatus }}</span></p>
        </div>
        
        <div class="checkbox-control-group">
          <label class="permission-checkbox">
            <input 
              type="checkbox" 
              v-model="contactInfoDisabled"
            >
            <span class="checkbox-custom"></span>
            <span class="checkbox-text">Заблокировать поле ввода контактной информации</span>
          </label>
          
          <p class="checkbox-hint">
            <span v-if="contactInfoDisabled">
              ⚠️ Поле заблокировано. Снимите отметку, чтобы ввести контакты.
            </span>
            <span v-else>
              ✅ Поле разблокировано. Теперь вы можете ввести контактную информацию.
            </span>
          </p>
        </div>
        
        <div class="contact-form">
          <div class="contact-input-group">
            <label class="contact-label">
              <span class="label-text">Ваши контакты (email или телефон):</span>
              <input 
                type="text" 
                v-model="contactInfo"
                :disabled="contactInfoDisabled"
                :class="contactInputClass"
                placeholder="Введите email или телефон для консультации"
              >
            </label>
            
            <div class="contact-input-status">
              <p>Введенные данные: <span class="contact-value">{{ contactInfo || 'не введено' }}</span></p>
              <p>Длина текста: {{ contactInfo.length }} символов</p>
              <p>Статус чекбокса: {{ contactInfoDisabled ? 'отмечен (поле заблокировано)' : 'не отмечен (поле доступно)' }}</p>
            </div>
          </div>
          
          <div class="contact-submit">
            <button 
              @click="submitContactRequest"
              :disabled="submitDisabled"
              :class="submitButtonClass"
            >
              Отправить запрос на консультацию
            </button>
            
            <div class="submit-hint">
              <p v-if="contactInfoDisabled">
                ⚠️ Для отправки запроса сначала разблокируйте поле ввода.
              </p>
              <p v-else-if="!contactInfo && !contactInfoDisabled">
                ⚠️ Введите контактную информацию, чтобы отправить запрос.
              </p>
              <p v-else>
                ✅ Все готово для отправки запроса на консультацию по сумке Birkin.
              </p>
            </div>
          </div>
        </div>
        
        <div class="explanation">
          <h4>Как это работает:</h4>
          <p>Чекбокс привязан к свойству <code>contactInfoDisabled</code> через <code>v-model</code>.</p>
          <p>Когда чекбокс отмечен, свойство имеет значение <code>true</code>, и поле ввода блокируется.</p>
          <p>Кнопка отправки также использует это свойство для блокировки, чтобы предотвратить отправку пустой формы.</p>
          <p>Это демонстрирует, как можно связать несколько элементов формы с одним реактивным свойством.</p>
        </div>
      </div>
      
      <!-- Демонстрация привязки disabled в разных элементах -->
      <div class="disabled-demo">
        <h3>Демонстрация: Привязка disabled в разных элементах</h3>
        
        <div class="demo-grid">
          <div class="demo-item">
            <h4>Текстовое поле</h4>
            <input 
              type="text" 
              :disabled="inputDisabled"
              placeholder="Текстовое поле"
              class="demo-input"
            >
          </div>
          
          <div class="demo-item">
            <h4>Числовое поле</h4>
            <input 
              type="number" 
              :disabled="inputDisabled"
              placeholder="Числовое поле"
              class="demo-input"
            >
          </div>
          
          <div class="demo-item">
            <h4>Выпадающий список</h4>
            <select :disabled="inputDisabled" class="demo-select">
              <option value="">Выберите вариант</option>
              <option value="1">Вариант 1</option>
              <option value="2">Вариант 2</option>
            </select>
          </div>
          
          <div class="demo-item">
            <h4>Текстовая область</h4>
            <textarea 
              :disabled="inputDisabled"
              placeholder="Текстовая область"
              class="demo-textarea"
            ></textarea>
          </div>
          
          <div class="demo-item">
            <h4>Кнопка</h4>
            <button :disabled="inputDisabled" class="demo-button">
              Нажми меня
            </button>
          </div>
          
          <div class="demo-item">
            <h4>Радио-кнопки</h4>
            <div class="demo-radio-group">
              <label class="demo-radio-label">
                <input type="radio" name="demo" :disabled="inputDisabled">
                <span>Вариант A</span>
              </label>
              <label class="demo-radio-label">
                <input type="radio" name="demo" :disabled="inputDisabled">
                <span>Вариант B</span>
              </label>
            </div>
          </div>
        </div>
        
        <div class="demo-control">
          <p>Все демонстрационные элементы выше управляются одним свойством <code>inputDisabled</code></p>
          <p>Текущее значение: <code>{{ inputDisabled }}</code></p>
          <button @click="toggleInputDisabled" class="demo-toggle-btn">
            Переключить состояние всех элементов
          </button>
        </div>
      </div>
    </div>
    
    <!-- ОСТАЛЬНОЙ СУЩЕСТВУЮЩИЙ КОД -->
    <p :class="{valid: isValid, disabled: isDisabled}">
      Сумка Birkin: валидный объект коллекционирования с ограниченной доступностью.
    </p>
    
    <!-- Остальной существующий код остается без изменений -->
    <p :style="{fontWeight: 'bold', fontStyle: 'italic'}">
      Эксклюзивная коллекция сумок Birkin доступна только избранным клиентам.
    </p>
    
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
    
    <!-- Остальные секции остаются без изменений -->
    <div class="checkbox-array-section">
      <!-- ... -->
    </div>
    
    <div class="radio-section">
      <!-- ... -->
    </div>
    
    <div class="select-section">
      <!-- ... -->
    </div>
    
    <div class="select-loop-section">
      <!-- ... -->
    </div>
    
    <p :class="styles">
      Эксклюзивная информация о коллекционных сумках Birkin
    </p>
    
    <button @click="toggleItem" class="toggle-btn">
      {{ styles.hidden ? 'Показать' : 'Скрыть' }} информацию
    </button>
    
    <p class="status">Статус: {{ showStatus }}</p>
    
    <div class="textarea-section">
      <!-- ... -->
    </div>
  </div>
</template>

<style>
/* Основные стили остаются без изменений */
.birkin-container {
  max-width: 1000px;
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

/* Стили для новых заданий по блокировке */
.disabled-section {
  margin-top: 40px;
  padding: 25px;
  background-color: #fffefb;
  border-radius: 12px;
  border: 1px solid #e8d4b2;
  border-left: 4px solid #a0522d;
}

.disabled-task {
  margin: 30px 0;
  padding: 25px;
  background-color: #f9f7f3;
  border-radius: 10px;
  border-left: 4px solid #8b7355;
}

.task-description {
  margin-bottom: 25px;
}

.task-description p {
  padding: 12px 15px;
  margin: 8px 0;
  background-color: white;
  border-radius: 6px;
  border: 1px solid #e8d4b2;
}

.status-info {
  font-weight: 600 !important;
  color: #5d4037 !important;
}

.status-disabled {
  color: #f56c6c;
  font-weight: bold;
}

.status-enabled {
  color: #67c23a;
  font-weight: bold;
}

.input-controls {
  margin: 25px 0;
  padding: 25px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
}

.quantity-control-group {
  margin-bottom: 20px;
}

.quantity-label {
  display: flex;
  flex-direction: column;
  margin-bottom: 20px;
}

.quantity-input {
  padding: 14px 16px;
  border: 2px solid #d4c5a8;
  border-radius: 8px;
  font-size: 18px;
  font-family: 'Arial', sans-serif;
  background-color: white;
  color: #5d4037;
  width: 100%;
  max-width: 200px;
  transition: all 0.3s;
}

.quantity-input:focus {
  outline: none;
  border-color: #a0522d;
  box-shadow: 0 0 0 3px rgba(160, 82, 45, 0.1);
}

.disabled-input {
  background-color: #f5f5f5 !important;
  color: #999 !important;
  border-color: #ddd !important;
  cursor: not-allowed !important;
}

.enabled-input {
  background-color: #f0f9eb !important;
  border-color: #c2e7b0 !important;
}

.quantity-buttons {
  display: flex;
  gap: 12px;
  margin-top: 15px;
}

.quantity-btn {
  width: 50px;
  height: 50px;
  border-radius: 8px;
  border: none;
  background-color: #a0522d;
  color: white;
  font-size: 24px;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  justify-content: center;
}

.quantity-btn:hover:not(:disabled) {
  background-color: #8b4513;
  transform: scale(1.05);
}

.quantity-btn:disabled {
  background-color: #ddd;
  cursor: not-allowed;
  opacity: 0.6;
}

.reset-btn {
  padding: 12px 24px;
  border-radius: 8px;
  border: none;
  background-color: #8b7355;
  color: white;
  font-size: 16px;
  cursor: pointer;
  transition: all 0.3s;
}

.reset-btn:hover:not(:disabled) {
  background-color: #6b5c45;
}

.reset-btn:disabled {
  background-color: #ddd;
  cursor: not-allowed;
  opacity: 0.6;
}

.input-status-display {
  padding: 20px;
  background-color: #f0f9eb;
  border-radius: 8px;
  border-left: 4px solid #67c23a;
}

.input-status-display p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  color: #3c763d !important;
}

.quantity-value {
  font-size: 24px;
  font-weight: bold;
  color: #a0522d;
}

.toggle-controls {
  margin: 25px 0;
  padding: 25px;
  background-color: #e3f2fd;
  border-radius: 8px;
  border: 1px solid #bbdefb;
}

.toggle-btn {
  background-color: #a0522d;
  color: white;
  padding: 15px 30px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 18px;
  font-weight: 500;
  transition: all 0.3s;
  margin-bottom: 20px;
}

.disabled-btn {
  background-color: #f56c6c !important;
}

.enabled-btn {
  background-color: #67c23a !important;
}

.toggle-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.toggle-status {
  padding: 15px;
  background-color: white;
  border-radius: 6px;
}

.toggle-status p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  font-family: 'Courier New', monospace;
  color: #5d4037 !important;
}

.checkbox-control-group {
  margin: 25px 0;
  padding: 25px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
}

.permission-checkbox {
  display: flex;
  align-items: center;
  font-size: 18px;
  font-weight: 500;
  color: #5d4037;
  cursor: pointer;
  margin-bottom: 15px;
}

.permission-checkbox input[type="checkbox"] {
  width: 22px;
  height: 22px;
  margin-right: 15px;
  cursor: pointer;
  accent-color: #a0522d;
}

.checkbox-hint {
  padding: 15px !important;
  background-color: #fff3cd !important;
  border-left: 4px solid #ffc107 !important;
  color: #856404 !important;
  font-style: italic;
}

.contact-form {
  margin: 25px 0;
  padding: 25px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
}

.contact-input-group {
  margin-bottom: 25px;
}

.contact-label {
  display: flex;
  flex-direction: column;
  margin-bottom: 20px;
}

.contact-input {
  padding: 14px 16px;
  border: 2px solid #d4c5a8;
  border-radius: 8px;
  font-size: 18px;
  font-family: 'Arial', sans-serif;
  background-color: white;
  color: #5d4037;
  width: 100%;
  transition: all 0.3s;
}

.contact-input:focus {
  outline: none;
  border-color: #a0522d;
  box-shadow: 0 0 0 3px rgba(160, 82, 45, 0.1);
}

.disabled-contact-input {
  background-color: #f5f5f5 !important;
  color: #999 !important;
  border-color: #ddd !important;
  cursor: not-allowed !important;
}

.enabled-contact-input {
  background-color: #e3f2fd !important;
  border-color: #90caf9 !important;
}

.contact-input-status {
  padding: 20px;
  background-color: #f5f0e6;
  border-radius: 8px;
}

.contact-input-status p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  color: #5d4037 !important;
}

.contact-value {
  font-weight: bold;
  color: #a0522d;
}

.contact-submit {
  margin-top: 25px;
}

.submit-btn {
  background-color: #8b7355;
  color: white;
  padding: 18px 35px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 18px;
  font-weight: 500;
  transition: all 0.3s;
  width: 100%;
}

.disabled-submit-btn {
  background-color: #ddd !important;
  cursor: not-allowed !important;
  opacity: 0.6;
}

.enabled-submit-btn {
  background-color: #a0522d !important;
}

.submit-btn:hover:not(:disabled) {
  background-color: #8b4513;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.submit-hint {
  margin-top: 15px;
  padding: 15px;
  border-radius: 6px;
  text-align: center;
}

.submit-hint p {
  background-color: transparent !important;
  padding: 10px !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
}

.explanation {
  margin-top: 25px;
  padding: 25px;
  background-color: #f5f0e6;
  border-radius: 8px;
  border-left: 4px solid #a0522d;
}

.explanation p {
  background-color: white !important;
  padding: 12px 15px !important;
  margin: 8px 0 !important;
  border-radius: 6px;
  font-family: 'Courier New', monospace;
  color: #5d4037 !important;
}

/* Демонстрационная секция */
.disabled-demo {
  margin-top: 40px;
  padding: 25px;
  background-color: #f0f9eb;
  border-radius: 10px;
  border-left: 4px solid #67c23a;
}

.demo-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 20px;
  margin: 25px 0;
}

.demo-item {
  padding: 20px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
}

.demo-item h4 {
  margin-top: 0;
  color: #8b7355;
  font-size: 16px;
}

.demo-input,
.demo-select,
.demo-textarea {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #d4c5a8;
  border-radius: 6px;
  font-size: 14px;
  background-color: white;
  color: #5d4037;
  box-sizing: border-box;
}

.demo-input:disabled,
.demo-select:disabled,
.demo-textarea:disabled {
  background-color: #f5f5f5;
  color: #999;
  cursor: not-allowed;
}

.demo-textarea {
  min-height: 80px;
  resize: vertical;
}

.demo-button {
  padding: 12px 20px;
  background-color: #a0522d;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  width: 100%;
  transition: all 0.3s;
}

.demo-button:disabled {
  background-color: #ddd;
  cursor: not-allowed;
  opacity: 0.6;
}

.demo-button:not(:disabled):hover {
  background-color: #8b4513;
}

.demo-radio-group {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.demo-radio-label {
  display: flex;
  align-items: center;
  font-size: 14px;
  color: #5d4037;
  cursor: pointer;
}

.demo-radio-label input[type="radio"] {
  margin-right: 8px;
}

.demo-radio-label input[type="radio"]:disabled {
  cursor: not-allowed;
}

.demo-control {
  padding: 20px;
  background-color: white;
  border-radius: 8px;
  text-align: center;
  margin-top: 25px;
}

.demo-control p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
}

.demo-toggle-btn {
  background-color: #a0522d;
  color: white;
  padding: 12px 25px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 16px;
  margin-top: 15px;
  transition: all 0.3s;
}

.demo-toggle-btn:hover {
  background-color: #8b4513;
  transform: translateY(-2px);
}

/* Остальные стили остаются без изменений */
/* ... */
</style>