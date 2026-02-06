<script>
export default {
  name: 'App',
  data() {
    const today = new Date();
    const currentDay = today.getDate();
    const currentMonth = today.getMonth() + 1;
    const currentYear = today.getFullYear();
    
    return {
      // ... существующие данные ...
      
      // НОВЫЕ ДАННЫЕ ДЛЯ ДОБАВЛЕНИЯ ЭЛЕМЕНТОВ В МАССИВ
      wishlist: [
        'Birkin 25 в коже Togo',
        'Birkin 30 в коже Clemence',
        'Birkin 35 в экзотической коже',
        'Birkin 40 для путешествий'
      ],
      newWishItem: '',
      
      desiredFeatures: [
        'Ручная работа мастера',
        'Эксклюзивная фурнитура',
        'Шелковая подкладка',
        'Индивидуальное клеймо'
      ],
      newFeature: '',
      
      priorityList: [
        { id: 1, name: 'Срочный заказ', priority: 'Высокий' },
        { id: 2, name: 'Стандартный заказ', priority: 'Средний' },
        { id: 3, name: 'Долгосрочный заказ', priority: 'Низкий' }
      ],
      newOrderName: '',
      selectedPriority: 'Средний',
      
      // Массив для демонстрации быстрого добавления
      quickItems: [],
      quickInput: '',
      
      // Массив для истории добавлений
      additionHistory: [],
      
      // Массив для демонстрации добавления объектов
      bagCollection: [
        { id: 1, name: 'Birkin 25 Noir', year: '2023', material: 'Togo' },
        { id: 2, name: 'Birkin 30 Gold', year: '2022', material: 'Clemence' },
        { id: 3, name: 'Birkin 35 Rouge', year: '2021', material: 'Epsom' }
      ],
      newBagName: '',
      newBagYear: '',
      newBagMaterial: 'Togo'
    }
  },
  methods: {
    // ... существующие методы ...
    
    // НОВЫЕ МЕТОДЫ ДЛЯ ДОБАВЛЕНИЯ ЭЛЕМЕНТОВ В МАССИВ
    
    // Задание 1: Добавление в конец списка (wishlist)
    addToWishlist: function() {
      if (this.newWishItem.trim() !== '') {
        this.wishlist.push(this.newWishItem.trim());
        this.recordAddition('В конец списка желаний', this.newWishItem.trim());
        this.newWishItem = '';
      }
    },
    
    addToWishlistEnter: function(event) {
      if (event.key === 'Enter' && this.newWishItem.trim() !== '') {
        this.addToWishlist();
      }
    },
    
    // Задание 2: Добавление в начало списка (features)
    addFeatureToBeginning: function() {
      if (this.newFeature.trim() !== '') {
        this.desiredFeatures.unshift(this.newFeature.trim());
        this.recordAddition('В начало списка особенностей', this.newFeature.trim());
        this.newFeature = '';
      }
    },
    
    addFeatureEnter: function(event) {
      if (event.key === 'Enter' && this.newFeature.trim() !== '') {
        this.addFeatureToBeginning();
      }
    },
    
    // Дополнительные методы для демонстрации
    
    // Добавление с приоритетом
    addPriorityOrder: function() {
      if (this.newOrderName.trim() !== '') {
        const newId = this.priorityList.length > 0 
          ? Math.max(...this.priorityList.map(item => item.id)) + 1 
          : 1;
        
        this.priorityList.push({
          id: newId,
          name: this.newOrderName.trim(),
          priority: this.selectedPriority
        });
        
        this.recordAddition('Заказ с приоритетом', `${this.newOrderName.trim()} (${this.selectedPriority})`);
        this.newOrderName = '';
      }
    },
    
    // Быстрое добавление нескольких элементов
    addQuickItem: function() {
      if (this.quickInput.trim() !== '') {
        this.quickItems.push(this.quickInput.trim());
        this.quickInput = '';
      }
    },
    
    addMultipleItems: function() {
      const items = ['Birkin Mini', 'Kelly 25', 'Constance 18', 'Picotin 22'];
      items.forEach(item => {
        this.quickItems.push(item);
        this.recordAddition('Быстрое добавление', item);
      });
    },
    
    clearQuickItems: function() {
      this.quickItems = [];
    },
    
    // Удаление элементов из массивов
    removeWishlistItem: function(index) {
      const removedItem = this.wishlist[index];
      this.wishlist.splice(index, 1);
      this.recordRemoval('Из списка желаний', removedItem);
    },
    
    removeFeature: function(index) {
      const removedFeature = this.desiredFeatures[index];
      this.desiredFeatures.splice(index, 1);
      this.recordRemoval('Из списка особенностей', removedFeature);
    },
    
    removePriorityOrder: function(id) {
      const index = this.priorityList.findIndex(item => item.id === id);
      if (index !== -1) {
        const removedOrder = this.priorityList[index];
        this.priorityList.splice(index, 1);
        this.recordRemoval('Из списка заказов', removedOrder.name);
      }
    },
    
    // Добавление объектов в массив
    addBagToCollection: function() {
      if (this.newBagName.trim() !== '' && this.newBagYear.trim() !== '') {
        const newId = this.bagCollection.length > 0 
          ? Math.max(...this.bagCollection.map(bag => bag.id)) + 1 
          : 1;
        
        const newBag = {
          id: newId,
          name: this.newBagName.trim(),
          year: this.newBagYear.trim(),
          material: this.newBagMaterial
        };
        
        this.bagCollection.push(newBag);
        this.recordAddition('В коллекцию сумок', newBag.name);
        
        // Сброс формы
        this.newBagName = '';
        this.newBagYear = '';
        this.newBagMaterial = 'Togo';
      }
    },
    
    removeBagFromCollection: function(id) {
      const index = this.bagCollection.findIndex(bag => bag.id === id);
      if (index !== -1) {
        const removedBag = this.bagCollection[index];
        this.bagCollection.splice(index, 1);
        this.recordRemoval('Из коллекции сумок', removedBag.name);
      }
    },
    
    // Вспомогательные методы
    recordAddition: function(listName, item) {
      const timestamp = new Date().toLocaleTimeString();
      this.additionHistory.unshift({
        action: 'Добавление',
        list: listName,
        item: item,
        time: timestamp,
        type: 'success'
      });
      
      // Ограничиваем историю 15 записями
      if (this.additionHistory.length > 15) {
        this.additionHistory = this.additionHistory.slice(0, 15);
      }
    },
    
    recordRemoval: function(listName, item) {
      const timestamp = new Date().toLocaleTimeString();
      this.additionHistory.unshift({
        action: 'Удаление',
        list: listName,
        item: item,
        time: timestamp,
        type: 'danger'
      });
      
      if (this.additionHistory.length > 15) {
        this.additionHistory = this.additionHistory.slice(0, 15);
      }
    },
    
    clearHistory: function() {
      this.additionHistory = [];
    },
    
    // Метод для демонстрации массива по умолчанию
    resetToDefault: function() {
      this.wishlist = [
        'Birkin 25 в коже Togo',
        'Birkin 30 в коже Clemence',
        'Birkin 35 в экзотической коже',
        'Birkin 40 для путешествий'
      ];
      
      this.desiredFeatures = [
        'Ручная работа мастера',
        'Эксклюзивная фурнитура',
        'Шелковая подкладка',
        'Индивидуальное клеймо'
      ];
      
      this.priorityList = [
        { id: 1, name: 'Срочный заказ', priority: 'Высокий' },
        { id: 2, name: 'Стандартный заказ', priority: 'Средний' },
        { id: 3, name: 'Долгосрочный заказ', priority: 'Низкий' }
      ];
      
      this.recordAddition('Сброс', 'Все списки восстановлены до начального состояния');
    }
  },
  computed: {
    // ... существующие computed свойства ...
    
    // Новые computed свойства
    wishlistCount: function() {
      return this.wishlist.length;
    },
    
    featuresCount: function() {
      return this.desiredFeatures.length;
    },
    
    priorityCount: function() {
      return this.priorityList.length;
    },
    
    quickItemsCount: function() {
      return this.quickItems.length;
    },
    
    collectionCount: function() {
      return this.bagCollection.length;
    },
    
    // Статистика по добавлениям
    additionStats: function() {
      const additions = this.additionHistory.filter(item => item.action === 'Добавление').length;
      const removals = this.additionHistory.filter(item => item.action === 'Удаление').length;
      
      return {
        additions: additions,
        removals: removals,
        total: this.additionHistory.length
      };
    },
    
    // Подсчет по приоритетам
    priorityStats: function() {
      const high = this.priorityList.filter(item => item.priority === 'Высокий').length;
      const medium = this.priorityList.filter(item => item.priority === 'Средний').length;
      const low = this.priorityList.filter(item => item.priority === 'Низкий').length;
      
      return { high, medium, low };
    }
  }
}
</script>

<template>
  <div class="birkin-container">
    <h1>Сумка Birkin от Hermès</h1>
    
    <!-- Существующие секции -->
    <div class="disabled-section">
      <!-- ... -->
    </div>
    
    <div class="key-modifiers-section">
      <!-- ... -->
    </div>
    
    <!-- НОВАЯ СЕКЦИЯ: ДОБАВЛЕНИЕ ЭЛЕМЕНТОВ В МАССИВ -->
    <div class="array-manipulation-section">
      <h2>Управление массивами в Vue</h2>
      <p class="section-description">
        Изучите реактивное добавление элементов в массивы на примере управления списками Hermès.
      </p>
      
      <!-- Статистика -->
      <div class="array-stats">
        <div class="stat-card">
          <h3>Статистика операций</h3>
          <div class="stat-grid">
            <div class="stat-item">
              <span class="stat-label">Добавлений:</span>
              <span class="stat-value">{{ additionStats.additions }}</span>
            </div>
            <div class="stat-item">
              <span class="stat-label">Удалений:</span>
              <span class="stat-value">{{ additionStats.removals }}</span>
            </div>
            <div class="stat-item">
              <span class="stat-label">Всего операций:</span>
              <span class="stat-value">{{ additionStats.total }}</span>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Задание 1: Добавление в конец списка -->
      <div class="array-task">
        <h3>Задание 1: Список желаемых сумок Birkin (добавление в конец)</h3>
        
        <div class="task-description">
          <p>Добавляйте новые модели сумок Birkin в конец списка желаний.</p>
          <p>Используйте кнопку "Добавить" или клавишу <kbd>Enter</kbd> для добавления.</p>
          <p>Каждый новый элемент добавляется в <strong>конец</strong> массива с помощью метода <code>.push()</code>.</p>
        </div>
        
        <div class="array-controls">
          <div class="input-group">
            <label class="input-label">
              <span class="label-text">Новая модель Birkin:</span>
              <input 
                type="text" 
                v-model="newWishItem"
                @keyup.enter="addToWishlistEnter"
                placeholder="Например: Birkin 25 в коже Crocodile"
                class="array-input"
              >
            </label>
            
            <button 
              @click="addToWishlist"
              :disabled="!newWishItem.trim()"
              class="add-btn"
            >
              Добавить в конец списка
            </button>
          </div>
          
          <div class="array-info">
            <p>Всего в списке: <span class="count-badge">{{ wishlistCount }}</span> элементов</p>
            <p>Последний элемент: <span class="last-item">{{ wishlist[wishlist.length - 1] || 'список пуст' }}</span></p>
          </div>
        </div>
        
        <div class="array-display">
          <h4>Список желаемых сумок Birkin:</h4>
          
          <div v-if="wishlist.length > 0" class="list-container">
            <ul class="styled-list">
              <li 
                v-for="(item, index) in wishlist" 
                :key="index"
                class="list-item"
              >
                <span class="item-index">#{{ index + 1 }}</span>
                <span class="item-content">{{ item }}</span>
                <button 
                  @click="removeWishlistItem(index)"
                  class="remove-btn"
                  title="Удалить из списка"
                >
                  ×
                </button>
              </li>
            </ul>
          </div>
          
          <div v-else class="empty-list">
            <p>Список желаний пуст. Добавьте первую модель Birkin!</p>
          </div>
        </div>
        
        <div class="explanation">
          <h4>Как это работает:</h4>
          <p>Метод <code>addToWishlist()</code> использует <code>this.wishlist.push(this.newWishItem)</code> для добавления в конец.</p>
          <p>Директива <code>v-for="(item, index) in wishlist"</code> автоматически обновляет список при изменении массива.</p>
          <p>Связка <code>v-model="newWishItem"</code> обеспечивает двустороннюю привязку данных.</p>
        </div>
      </div>
      
      <!-- Задание 2: Добавление в начало списка -->
      <div class="array-task">
        <h3>Задание 2: Список желаемых особенностей (добавление в начало)</h3>
        
        <div class="task-description">
          <p>Добавляйте новые особенности в начало списка приоритетных характеристик.</p>
          <p>Каждый новый элемент добавляется в <strong>начало</strong> массива с помощью метода <code>.unshift()</code>.</p>
          <p>Это полезно, когда новые элементы более важны, чем старые.</p>
        </div>
        
        <div class="array-controls">
          <div class="input-group">
            <label class="input-label">
              <span class="label-text">Новая особенность:</span>
              <input 
                type="text" 
                v-model="newFeature"
                @keyup.enter="addFeatureEnter"
                placeholder="Например: Эксклюзивный цвет 2024 года"
                class="array-input"
              >
            </label>
            
            <button 
              @click="addFeatureToBeginning"
              :disabled="!newFeature.trim()"
              class="add-btn add-to-beginning"
            >
              Добавить в начало списка
            </button>
          </div>
          
          <div class="array-info">
            <p>Всего особенностей: <span class="count-badge">{{ featuresCount }}</span></p>
            <p>Первый элемент: <span class="first-item">{{ desiredFeatures[0] || 'список пуст' }}</span></p>
          </div>
        </div>
        
        <div class="array-display">
          <h4>Список желаемых особенностей:</h4>
          
          <div v-if="desiredFeatures.length > 0" class="list-container">
            <ul class="styled-list features-list">
              <li 
                v-for="(feature, index) in desiredFeatures" 
                :key="index"
                class="list-item"
                :class="{ 'first-item-highlight': index === 0 }"
              >
                <span class="item-index">#{{ index + 1 }}</span>
                <span class="item-content">{{ feature }}</span>
                <span class="item-hint" v-if="index === 0">(самый приоритетный)</span>
                <button 
                  @click="removeFeature(index)"
                  class="remove-btn"
                  title="Удалить особенность"
                >
                  ×
                </button>
              </li>
            </ul>
          </div>
          
          <div v-else class="empty-list">
            <p>Список особенностей пуст. Добавьте первую особенность!</p>
          </div>
        </div>
        
        <div class="explanation">
          <h4>Как это работает:</h4>
          <p>Метод <code>addFeatureToBeginning()</code> использует <code>this.desiredFeatures.unshift(this.newFeature)</code>.</p>
          <p>Метод <code>.unshift()</code> добавляет элемент в начало массива, сдвигая существующие элементы.</p>
          <p>Это демонстрирует разницу между <code>.push()</code> (конец) и <code>.unshift()</code> (начало).</p>
        </div>
      </div>
      
      <!-- Дополнительные демонстрации -->
      <div class="array-demos">
        <h3>Дополнительные примеры работы с массивами</h3>
        
        <!-- Демо 1: Добавление объектов в массив -->
        <div class="demo-task">
          <h4>Добавление объектов в коллекцию сумок</h4>
          
          <div class="demo-controls">
            <div class="form-grid">
              <div class="form-group">
                <label>Название модели:</label>
                <input 
                  type="text" 
                  v-model="newBagName"
                  placeholder="Birkin 30 Gold"
                  class="demo-input"
                >
              </div>
              
              <div class="form-group">
                <label>Год выпуска:</label>
                <input 
                  type="text" 
                  v-model="newBagYear"
                  placeholder="2024"
                  class="demo-input"
                >
              </div>
              
              <div class="form-group">
                <label>Материал:</label>
                <select v-model="newBagMaterial" class="demo-select">
                  <option value="Togo">Togo</option>
                  <option value="Clemence">Clemence</option>
                  <option value="Epsom">Epsom</option>
                  <option value="Crocodile">Экзотическая кожа</option>
                  <option value="Ostrich">Страусовая кожа</option>
                </select>
              </div>
              
              <div class="form-group">
                <button 
                  @click="addBagToCollection"
                  :disabled="!newBagName.trim() || !newBagYear.trim()"
                  class="demo-add-btn"
                >
                  Добавить в коллекцию
                </button>
              </div>
            </div>
          </div>
          
          <div class="demo-display">
            <div v-if="bagCollection.length > 0" class="collection-grid">
              <div 
                v-for="bag in bagCollection" 
                :key="bag.id"
                class="collection-card"
              >
                <h5>{{ bag.name }}</h5>
                <p>Год: {{ bag.year }}</p>
                <p>Материал: {{ bag.material }}</p>
                <p>ID: {{ bag.id }}</p>
                <button 
                  @click="removeBagFromCollection(bag.id)"
                  class="card-remove-btn"
                >
                  Удалить
                </button>
              </div>
            </div>
            <div v-else class="empty-collection">
              <p>Коллекция пуста. Добавьте первую сумку!</p>
            </div>
          </div>
        </div>
        
        <!-- Демо 2: Быстрое добавление -->
        <div class="demo-task">
          <h4>Быстрое добавление элементов</h4>
          
          <div class="quick-add-controls">
            <input 
              type="text" 
              v-model="quickInput"
              @keyup.enter="addQuickItem"
              placeholder="Быстрое добавление..."
              class="quick-input"
            >
            <button @click="addQuickItem" class="quick-add-btn">+</button>
            <button @click="addMultipleItems" class="multiple-add-btn">Добавить несколько</button>
            <button @click="clearQuickItems" class="clear-btn">Очистить</button>
          </div>
          
          <div class="quick-display">
            <p>Количество элементов: {{ quickItemsCount }}</p>
            <div v-if="quickItems.length > 0" class="quick-items">
              <span 
                v-for="(item, index) in quickItems" 
                :key="index"
                class="quick-item"
              >
                {{ item }}
              </span>
            </div>
          </div>
        </div>
        
        <!-- Демо 3: Приоритетный список -->
        <div class="demo-task">
          <h4>Список заказов по приоритету</h4>
          
          <div class="priority-controls">
            <input 
              type="text" 
              v-model="newOrderName"
              @keyup.enter="addPriorityOrder"
              placeholder="Название заказа"
              class="priority-input"
            >
            
            <select v-model="selectedPriority" class="priority-select">
              <option value="Высокий">Высокий приоритет</option>
              <option value="Средний">Средний приоритет</option>
              <option value="Низкий">Низкий приоритет</option>
            </select>
            
            <button 
              @click="addPriorityOrder"
              :disabled="!newOrderName.trim()"
              class="priority-add-btn"
            >
              Добавить заказ
            </button>
          </div>
          
          <div class="priority-stats">
            <p>Статистика приоритетов:</p>
            <div class="priority-badges">
              <span class="priority-badge high">Высокий: {{ priorityStats.high }}</span>
              <span class="priority-badge medium">Средний: {{ priorityStats.medium }}</span>
              <span class="priority-badge low">Низкий: {{ priorityStats.low }}</span>
            </div>
          </div>
          
          <div class="priority-display">
            <div v-if="priorityList.length > 0" class="priority-table">
              <div class="table-header">
                <span>ID</span>
                <span>Название заказа</span>
                <span>Приоритет</span>
                <span>Действия</span>
              </div>
              
              <div 
                v-for="order in priorityList" 
                :key="order.id"
                class="table-row"
                :class="{
                  'high-priority': order.priority === 'Высокий',
                  'medium-priority': order.priority === 'Средний',
                  'low-priority': order.priority === 'Низкий'
                }"
              >
                <span>{{ order.id }}</span>
                <span>{{ order.name }}</span>
                <span class="priority-indicator">{{ order.priority }}</span>
                <span>
                  <button 
                    @click="removePriorityOrder(order.id)"
                    class="table-remove-btn"
                  >
                    Удалить
                  </button>
                </span>
              </div>
            </div>
          </div>
        </div>
      </div>
      
      <!-- История операций -->
      <div class="operations-history">
        <h3>История операций с массивами</h3>
        
        <div class="history-controls">
          <button @click="clearHistory" class="history-clear-btn">
            Очистить историю
          </button>
          <button @click="resetToDefault" class="reset-default-btn">
            Восстановить списки
          </button>
        </div>
        
        <div v-if="additionHistory.length > 0" class="history-list">
          <div 
            v-for="(record, index) in additionHistory" 
            :key="index"
            class="history-record"
            :class="record.type"
          >
            <span class="record-time">{{ record.time }}</span>
            <span class="record-action" :class="record.type">{{ record.action }}</span>
            <span class="record-list">{{ record.list }}</span>
            <span class="record-item">{{ record.item }}</span>
          </div>
        </div>
        
        <div v-else class="no-history">
          <p>История операций пуста</p>
        </div>
      </div>
      
      <!-- Объяснение ключевых моментов -->
      <div class="key-concepts">
        <h3>Ключевые концепции работы с массивами в Vue</h3>
        
        <div class="concepts-grid">
          <div class="concept-card">
            <h4>Метод .push()</h4>
            <p>Добавляет один или несколько элементов в <strong>конец</strong> массива</p>
            <code>this.items.push(newItem)</code>
          </div>
          
          <div class="concept-card">
            <h4>Метод .unshift()</h4>
            <p>Добавляет один или несколько элементов в <strong>начало</strong> массива</p>
            <code>this.items.unshift(newItem)</code>
          </div>
          
          <div class="concept-card">
            <h4>Метод .splice()</h4>
            <p>Изменяет содержимое массива, удаляя или заменяя существующие элементы</p>
            <code>this.items.splice(index, 1)</code>
          </div>
          
          <div class="concept-card">
            <h4>Реактивность Vue</h4>
            <p>Vue автоматически отслеживает изменения массива и обновляет DOM</p>
            <code>v-for="item in items"</code>
          </div>
        </div>
      </div>
    </div>
    
    <!-- Остальные существующие секции -->
    <!-- ... -->
  </div>
</template>

<style>
/* Стили для новой секции массивов */
.array-manipulation-section {
  margin-top: 40px;
  padding: 25px;
  background-color: #fffefb;
  border-radius: 12px;
  border: 1px solid #e8d4b2;
  border-left: 4px solid #4caf50;
}

.array-manipulation-section h2 {
  color: #4caf50;
}

.section-description {
  text-align: center;
  font-style: italic;
  color: #5d4037;
  margin-bottom: 30px;
  padding: 15px !important;
  background-color: #f0f9eb !important;
  border-left: 4px solid #4caf50 !important;
}

/* Статистика */
.array-stats {
  margin-bottom: 30px;
}

.stat-card {
  padding: 20px;
  background-color: white;
  border-radius: 10px;
  border: 1px solid #e8d4b2;
  box-shadow: 0 4px 12px rgba(0,0,0,0.05);
}

.stat-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
  margin-top: 15px;
}

.stat-item {
  padding: 15px;
  background-color: #f5f0e6;
  border-radius: 8px;
  text-align: center;
}

.stat-label {
  display: block;
  font-size: 14px;
  color: #8b7355;
  margin-bottom: 5px;
}

.stat-value {
  display: block;
  font-size: 24px;
  font-weight: bold;
  color: #4caf50;
}

/* Задания с массивами */
.array-task {
  margin: 30px 0;
  padding: 25px;
  background-color: #f9f7f3;
  border-radius: 10px;
  border-left: 4px solid #8b7355;
}

.array-task h3 {
  color: #4caf50;
  margin-top: 0;
}

.task-description {
  margin-bottom: 25px;
}

.task-description p {
  padding: 10px 15px;
  margin: 5px 0;
  background-color: white;
  border-radius: 6px;
  border: 1px solid #e8d4b2;
  color: #5d4037 !important;
}

/* Элементы управления */
.array-controls {
  margin: 25px 0;
  padding: 25px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
}

.input-group {
  margin-bottom: 20px;
}

.input-label {
  display: flex;
  flex-direction: column;
  margin-bottom: 20px;
}

.array-input {
  padding: 14px 16px;
  border: 2px solid #d4c5a8;
  border-radius: 8px;
  font-size: 16px;
  font-family: 'Arial', sans-serif;
  background-color: white;
  color: #5d4037;
  width: 100%;
  transition: all 0.3s;
}

.array-input:focus {
  outline: none;
  border-color: #4caf50;
  box-shadow: 0 0 0 3px rgba(76, 175, 80, 0.1);
}

.add-btn {
  background-color: #4caf50;
  color: white;
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s;
  margin-top: 15px;
}

.add-btn:hover:not(:disabled) {
  background-color: #3d8b40;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(76, 175, 80, 0.2);
}

.add-btn:disabled {
  background-color: #ddd;
  cursor: not-allowed;
  opacity: 0.6;
}

.add-to-beginning {
  background-color: #2196f3;
}

.add-to-beginning:hover:not(:disabled) {
  background-color: #0d8bf2;
  box-shadow: 0 4px 12px rgba(33, 150, 243, 0.2);
}

.array-info {
  padding: 15px;
  background-color: #f0f9eb;
  border-radius: 6px;
  border-left: 4px solid #4caf50;
}

.array-info p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  color: #3c763d !important;
}

.count-badge {
  display: inline-block;
  background-color: #4caf50;
  color: white;
  padding: 2px 8px;
  border-radius: 12px;
  font-size: 14px;
  font-weight: bold;
  margin: 0 5px;
}

.last-item, .first-item {
  font-weight: bold;
  color: #a0522d;
  font-style: italic;
}

/* Отображение списков */
.array-display {
  margin: 25px 0;
}

.list-container {
  margin-top: 20px;
}

.styled-list {
  list-style: none;
  padding: 0;
  margin: 0;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid #e8d4b2;
}

.list-item {
  display: flex;
  align-items: center;
  padding: 15px 20px;
  background-color: white;
  border-bottom: 1px solid #f0f0f0;
  transition: all 0.3s;
  position: relative;
}

.list-item:hover {
  background-color: #f9f9f9;
  transform: translateX(5px);
}

.list-item:last-child {
  border-bottom: none;
}

.item-index {
  background-color: #f5f0e6;
  color: #8b7355;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  margin-right: 15px;
  flex-shrink: 0;
}

.item-content {
  flex-grow: 1;
  color: #5d4037;
  font-size: 16px;
}

.item-hint {
  font-size: 12px;
  color: #8b7355;
  font-style: italic;
  margin-right: 15px;
}

.remove-btn {
  background-color: #f56c6c;
  color: white;
  border: none;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
  flex-shrink: 0;
}

.remove-btn:hover {
  background-color: #f44336;
  transform: scale(1.1);
}

.first-item-highlight {
  background-color: #e3f2fd !important;
  border-left: 4px solid #2196f3 !important;
}

.first-item-highlight .item-index {
  background-color: #2196f3 !important;
  color: white !important;
}

.empty-list {
  padding: 40px;
  text-align: center;
  background-color: #f5f5f5;
  border-radius: 8px;
  border: 2px dashed #ddd;
}

.empty-list p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  color: #999 !important;
  font-style: italic;
}

.features-list .list-item {
  padding-left: 60px;
}

/* Демонстрационные блоки */
.array-demos {
  margin: 40px 0;
}

.demo-task {
  margin: 30px 0;
  padding: 25px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
}

.demo-task h4 {
  color: #8b7355;
  margin-top: 0;
}

/* Форма добавления объектов */
.form-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
  margin: 20px 0;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-group label {
  margin-bottom: 8px;
  font-weight: 500;
  color: #5d4037;
}

.demo-input, .demo-select {
  padding: 10px 12px;
  border: 1px solid #d4c5a8;
  border-radius: 6px;
  font-size: 14px;
  background-color: white;
  color: #5d4037;
}

.demo-input:focus, .demo-select:focus {
  outline: none;
  border-color: #4caf50;
}

.demo-add-btn {
  background-color: #2196f3;
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  margin-top: 24px;
}

.demo-add-btn:hover:not(:disabled) {
  background-color: #0d8bf2;
}

/* Коллекция сумок */
.collection-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.collection-card {
  padding: 20px;
  background-color: #f5f0e6;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
  position: relative;
  transition: all 0.3s;
}

.collection-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
}

.collection-card h5 {
  margin-top: 0;
  color: #a0522d;
}

.collection-card p {
  background-color: transparent !important;
  padding: 3px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  font-size: 14px !important;
}

.card-remove-btn {
  position: absolute;
  top: 10px;
  right: 10px;
  background-color: #f56c6c;
  color: white;
  border: none;
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 12px;
  cursor: pointer;
}

.empty-collection {
  padding: 30px;
  text-align: center;
  background-color: #f5f5f5;
  border-radius: 8px;
  margin-top: 20px;
}

/* Быстрое добавление */
.quick-add-controls {
  display: flex;
  gap: 10px;
  margin: 20px 0;
  align-items: center;
}

.quick-input {
  flex-grow: 1;
  padding: 10px 12px;
  border: 1px solid #d4c5a8;
  border-radius: 6px;
}

.quick-add-btn, .multiple-add-btn, .clear-btn {
  padding: 10px 15px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  white-space: nowrap;
}

.quick-add-btn {
  background-color: #4caf50;
  color: white;
  font-size: 18px;
  width: 40px;
}

.multiple-add-btn {
  background-color: #2196f3;
  color: white;
}

.clear-btn {
  background-color: #f56c6c;
  color: white;
}

.quick-display {
  margin-top: 20px;
}

.quick-display p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
}

.quick-items {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 15px;
}

.quick-item {
  background-color: #e3f2fd;
  padding: 6px 12px;
  border-radius: 20px;
  font-size: 14px;
  border: 1px solid #bbdefb;
}

/* Приоритетный список */
.priority-controls {
  display: flex;
  gap: 10px;
  margin: 20px 0;
  align-items: flex-end;
}

.priority-input {
  flex-grow: 1;
  padding: 10px 12px;
  border: 1px solid #d4c5a8;
  border-radius: 6px;
}

.priority-select {
  padding: 10px 12px;
  border: 1px solid #d4c5a8;
  border-radius: 6px;
  background-color: white;
}

.priority-add-btn {
  background-color: #ff9800;
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

.priority-add-btn:hover:not(:disabled) {
  background-color: #f57c00;
}

.priority-stats {
  margin: 20px 0;
  padding: 15px;
  background-color: #f5f0e6;
  border-radius: 8px;
}

.priority-badges {
  display: flex;
  gap: 15px;
  margin-top: 10px;
}

.priority-badge {
  padding: 6px 12px;
  border-radius: 20px;
  font-size: 14px;
  font-weight: 500;
}

.priority-badge.high {
  background-color: #f56c6c;
  color: white;
}

.priority-badge.medium {
  background-color: #ff9800;
  color: white;
}

.priority-badge.low {
  background-color: #4caf50;
  color: white;
}

.priority-table {
  border: 1px solid #e8d4b2;
  border-radius: 8px;
  overflow: hidden;
  margin-top: 20px;
}

.table-header {
  display: grid;
  grid-template-columns: 80px 1fr 150px 100px;
  background-color: #8b7355;
  color: white;
  padding: 15px 20px;
  font-weight: 500;
}

.table-row {
  display: grid;
  grid-template-columns: 80px 1fr 150px 100px;
  padding: 15px 20px;
  background-color: white;
  border-bottom: 1px solid #f0f0f0;
  align-items: center;
}

.table-row:last-child {
  border-bottom: none;
}

.high-priority {
  background-color: #ffebee !important;
  border-left: 4px solid #f56c6c;
}

.medium-priority {
  background-color: #fff3e0 !important;
  border-left: 4px solid #ff9800;
}

.low-priority {
  background-color: #e8f5e9 !important;
  border-left: 4px solid #4caf50;
}

.priority-indicator {
  font-weight: bold;
}

.table-remove-btn {
  background-color: #f56c6c;
  color: white;
  border: none;
  padding: 6px 12px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
}

/* История операций */
.operations-history {
  margin: 40px 0;
  padding: 25px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
}

.history-controls {
  display: flex;
  gap: 15px;
  margin: 20px 0;
}

.history-clear-btn, .reset-default-btn {
  padding: 10px 20px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

.history-clear-btn {
  background-color: #f56c6c;
  color: white;
}

.reset-default-btn {
  background-color: #2196f3;
  color: white;
}

.history-list {
  max-height: 400px;
  overflow-y: auto;
  border: 1px solid #e8d4b2;
  border-radius: 8px;
}

.history-record {
  display: grid;
  grid-template-columns: 100px 100px 200px 1fr;
  gap: 15px;
  padding: 15px 20px;
  border-bottom: 1px solid #f0f0f0;
  align-items: center;
}

.history-record:last-child {
  border-bottom: none;
}

.history-record.success {
  background-color: #f0f9eb;
}

.history-record.danger {
  background-color: #ffebee;
}

.record-time {
  font-size: 12px;
  color: #8b7355;
}

.record-action {
  font-weight: bold;
  padding: 4px 8px;
  border-radius: 4px;
  text-align: center;
  font-size: 14px;
}

.record-action.success {
  background-color: #67c23a;
  color: white;
}

.record-action.danger {
  background-color: #f56c6c;
  color: white;
}

.record-list {
  color: #5d4037;
  font-style: italic;
}

.record-item {
  color: #a0522d;
  font-weight: 500;
}

.no-history {
  padding: 40px;
  text-align: center;
  background-color: #f5f5f5;
  border-radius: 8px;
  border: 2px dashed #ddd;
}

/* Ключевые концепции */
.key-concepts {
  margin-top: 40px;
}

.concepts-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.concept-card {
  padding: 20px;
  background-color: #f5f0e6;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
}

.concept-card h4 {
  color: #8b7355;
  margin-top: 0;
}

.concept-card p {
  background-color: transparent !important;
  padding: 10px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  color: #5d4037 !important;
  font-size: 14px !important;
}

.concept-card code {
  display: block;
  background-color: white;
  padding: 10px;
  border-radius: 6px;
  font-family: 'Courier New', monospace;
  color: #a0522d;
  margin-top: 10px;
  border: 1px solid #e8d4b2;
}

/* Общие стили для explanation */
.explanation {
  margin-top: 25px;
  padding: 25px;
  background-color: #e3f2fd;
  border-radius: 8px;
  border-left: 4px solid #2196f3;
}

.explanation h4 {
  color: #0d47a1;
  margin-top: 0;
}

.explanation p {
  background-color: white !important;
  padding: 10px 15px !important;
  margin: 8px 0 !important;
  border-radius: 6px;
  font-family: 'Courier New', monospace;
  color: #5d4037 !important;
  border: 1px solid #bbdefb !important;
}
</style>