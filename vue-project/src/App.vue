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
      
      // НОВЫЕ ДАННЫЕ ДЛЯ УДАЛЕНИЯ ЭЛЕМЕНТОВ ИЗ МАССИВА
      
      // Массив моделей сумок для удаления по клику
      bagModels: [
        'Birkin 25 в коже Togo',
        'Birkin 30 в коже Clemence', 
        'Birkin 35 в коже Epsom',
        'Birkin 40 в коже Swift',
        'Birkin Mini в экзотической коже',
        'Birkin Sellier в жесткой коже',
        'Birkin Retourne в мягкой коже'
      ],
      
      // Массив цветов для удаления с подтверждением
      bagColors: [
        { id: 1, name: 'Noir (черный)', popularity: 'Очень популярный' },
        { id: 2, name: 'Gold (золотой)', popularity: 'Классический' },
        { id: 3, name: 'Rouge (красный)', popularity: 'Эксклюзивный' },
        { id: 4, name: 'Blue (синий)', popularity: 'Современный' },
        { id: 5, name: 'Vert (зеленый)', popularity: 'Редкий' },
        { id: 6, name: 'Rose (розовый)', popularity: 'Женственный' }
      ],
      
      // Массив материалов для массового удаления
      bagMaterials: [
        { id: 1, name: 'Кожа Togo', durability: 'Высокая' },
        { id: 2, name: 'Кожа Clemence', durability: 'Средняя' },
        { id: 3, name: 'Кожа Epsom', durability: 'Высокая' },
        { id: 4, name: 'Кожа Swift', durability: 'Средняя' },
        { id: 5, name: 'Экзотическая кожа', durability: 'Очень высокая' },
        { id: 6, name: 'Страусовая кожа', durability: 'Высокая' }
      ],
      selectedMaterials: [],
      
      // Массив особенностей для удаления с анимацией
      bagFeatures: [
        { id: 1, name: 'Ручная работа мастера', essential: true },
        { id: 2, name: 'Эксклюзивная фурнитура', essential: true },
        { id: 3, name: 'Шелковая подкладка', essential: false },
        { id: 4, name: 'Индивидуальное клеймо', essential: false },
        { id: 5, name: 'Сертификат подлинности', essential: true },
        { id: 6, name: 'Фирменный чехол', essential: false }
      ],
      
      // Массив для демонстрации разных способов удаления
      demonstrationItems: [
        { id: 1, text: 'Удалить по индексу (метод splice)', type: 'basic' },
        { id: 2, text: 'Удалить по ID (метод findIndex + splice)', type: 'advanced' },
        { id: 3, text: 'Удалить несколько элементов (фильтрация)', type: 'bulk' },
        { id: 4, text: 'Удалить с подтверждением', type: 'confirm' },
        { id: 5, text: 'Удалить с анимацией', type: 'animated' },
        { id: 6, text: 'Удалить и сохранить в историю', type: 'history' }
      ],
      
      // Массив для удаления по условию
      conditionalItems: [
        { id: 1, name: 'Birkin 25', price: 12000, available: true },
        { id: 2, name: 'Birkin 30', price: 15000, available: true },
        { id: 3, name: 'Birkin 35', price: 18000, available: false },
        { id: 4, name: 'Kelly 25', price: 11000, available: true },
        { id: 5, name: 'Kelly 28', price: 13000, available: false },
        { id: 6, name: 'Constance 18', price: 10000, available: true }
      ],
      
      // История удалений
      removalHistory: [],
      
      // Корзина удаленных элементов
      removalBin: [],
      
      // Статистика
      removalStats: {
        totalRemoved: 0,
        lastRemoved: null,
        byType: {}
      },
      
      // Настройки удаления
      removalSettings: {
        requireConfirmation: true,
        enableAnimations: true,
        keepHistory: true,
        moveToBin: true
      },
      
      // Новый элемент для добавления
      newBagModel: '',
      newColorName: '',
      newColorPopularity: 'Средний'
    }
  },
  methods: {
    // ... существующие методы ...
    
    // НОВЫЕ МЕТОДЫ ДЛЯ УДАЛЕНИЯ ЭЛЕМЕНТОВ ИЗ МАССИВА
    
    // Задание 1: Удаление по клику на элемент списка
    removeBagModel: function(index) {
      if (this.bagModels.length > 0) {
        const removedItem = this.bagModels[index];
        this.bagModels.splice(index, 1);
        this.recordRemoval('Модель сумки', removedItem, 'click');
        this.updateStats('Модель сумки', removedItem);
      }
    },
    
    // Задание 2: Удаление по ID с кнопкой
    removeColorById: function(id) {
      if (this.removalSettings.requireConfirmation) {
        const color = this.bagColors.find(c => c.id === id);
        if (color && !confirm(`Вы уверены, что хотите удалить цвет "${color.name}"?`)) {
          return;
        }
      }
      
      const index = this.bagColors.findIndex(color => color.id === id);
      if (index !== -1) {
        const removedColor = this.bagColors[index];
        
        // Анимация удаления
        if (this.removalSettings.enableAnimations) {
          this.animateRemoval('color-' + id);
          setTimeout(() => {
            this.performColorRemoval(index, removedColor);
          }, 300);
        } else {
          this.performColorRemoval(index, removedColor);
        }
      }
    },
    
    performColorRemoval: function(index, color) {
      this.bagColors.splice(index, 1);
      
      // Сохранение в корзину
      if (this.removalSettings.moveToBin) {
        this.removalBin.push({
          ...color,
          removedAt: new Date().toLocaleTimeString(),
          type: 'Цвет'
        });
      }
      
      this.recordRemoval('Цвет сумки', color.name, 'button');
      this.updateStats('Цвет сумки', color.name);
    },
    
    // Задание 3: Массовое удаление выбранных материалов
    toggleMaterialSelection: function(id) {
      const index = this.selectedMaterials.indexOf(id);
      if (index === -1) {
        this.selectedMaterials.push(id);
      } else {
        this.selectedMaterials.splice(index, 1);
      }
    },
    
    removeSelectedMaterials: function() {
      if (this.selectedMaterials.length === 0) {
        alert('Выберите материалы для удаления');
        return;
      }
      
      if (this.removalSettings.requireConfirmation) {
        const count = this.selectedMaterials.length;
        if (!confirm(`Удалить выбранные материалы (${count} шт.)?`)) {
          return;
        }
      }
      
      // Удаляем в обратном порядке, чтобы индексы не сбивались
      const sortedIds = [...this.selectedMaterials].sort((a, b) => b - a);
      
      sortedIds.forEach(id => {
        const index = this.bagMaterials.findIndex(m => m.id === id);
        if (index !== -1) {
          const removedMaterial = this.bagMaterials[index];
          this.bagMaterials.splice(index, 1);
          
          this.recordRemoval('Материал', removedMaterial.name, 'bulk');
          this.updateStats('Материал', removedMaterial.name);
          
          // Анимация
          if (this.removalSettings.enableAnimations) {
            this.animateRemoval('material-' + id);
          }
        }
      });
      
      this.selectedMaterials = [];
    },
    
    removeAllMaterials: function() {
      if (this.bagMaterials.length === 0) return;
      
      if (this.removalSettings.requireConfirmation) {
        if (!confirm(`Удалить все материалы (${this.bagMaterials.length} шт.)?`)) {
          return;
        }
      }
      
      // Сохраняем копию для корзины
      const removedMaterials = [...this.bagMaterials];
      
      // Очищаем массив
      this.bagMaterials = [];
      this.selectedMaterials = [];
      
      // Записываем в историю
      removedMaterials.forEach(material => {
        this.recordRemoval('Материал', material.name, 'all');
        this.updateStats('Материал', material.name);
      });
    },
    
    // Задание 4: Удаление особенностей по условию
    removeNonEssentialFeatures: function() {
      const nonEssentialFeatures = this.bagFeatures.filter(f => !f.essential);
      
      if (nonEssentialFeatures.length === 0) {
        alert('Нет необязательных особенностей для удаления');
        return;
      }
      
      if (this.removalSettings.requireConfirmation) {
        const featureNames = nonEssentialFeatures.map(f => f.name).join(', ');
        if (!confirm(`Удалить необязательные особенности:\n${featureNames}`)) {
          return;
        }
      }
      
      // Удаляем необязательные особенности
      this.bagFeatures = this.bagFeatures.filter(f => f.essential);
      
      // Записываем в историю
      nonEssentialFeatures.forEach(feature => {
        this.recordRemoval('Особенность', feature.name, 'conditional');
        this.updateStats('Особенность', feature.name);
      });
    },
    
    removeFeatureById: function(id) {
      const index = this.bagFeatures.findIndex(f => f.id === id);
      if (index !== -1) {
        const removedFeature = this.bagFeatures[index];
        this.bagFeatures.splice(index, 1);
        this.recordRemoval('Особенность', removedFeature.name, 'single');
        this.updateStats('Особенность', removedFeature.name);
      }
    },
    
    // Задание 5: Удаление по условию (цена, доступность)
    removeExpensiveBags: function() {
      const expensiveBags = this.conditionalItems.filter(item => item.price > 12000);
      
      if (expensiveBags.length === 0) {
        alert('Нет сумок дороже $12,000');
        return;
      }
      
      if (this.removalSettings.requireConfirmation) {
        const bagNames = expensiveBags.map(b => `${b.name} ($${b.price})`).join('\n');
        if (!confirm(`Удалить дорогие сумки:\n${bagNames}`)) {
          return;
        }
      }
      
      // Удаляем дорогие сумки
      this.conditionalItems = this.conditionalItems.filter(item => item.price <= 12000);
      
      expensiveBags.forEach(bag => {
        this.recordRemoval('Сумка', `${bag.name} ($${bag.price})`, 'price');
        this.updateStats('Сумка', bag.name);
      });
    },
    
    removeUnavailableBags: function() {
      const unavailableBags = this.conditionalItems.filter(item => !item.available);
      
      if (unavailableBags.length === 0) {
        alert('Все сумки доступны');
        return;
      }
      
      if (this.removalSettings.requireConfirmation) {
        const bagNames = unavailableBags.map(b => b.name).join(', ');
        if (!confirm(`Удалить недоступные сумки:\n${bagNames}`)) {
          return;
        }
      }
      
      // Удаляем недоступные сумки
      this.conditionalItems = this.conditionalItems.filter(item => item.available);
      
      unavailableBags.forEach(bag => {
        this.recordRemoval('Сумка', `${bag.name} (недоступна)`, 'availability');
        this.updateStats('Сумка', bag.name);
      });
    },
    
    removeBagById: function(id) {
      const index = this.conditionalItems.findIndex(item => item.id === id);
      if (index !== -1) {
        const removedBag = this.conditionalItems[index];
        this.conditionalItems.splice(index, 1);
        this.recordRemoval('Сумка', `${removedBag.name} ($${removedBag.price})`, 'single');
        this.updateStats('Сумка', removedBag.name);
      }
    },
    
    // Демонстрационные методы удаления
    demonstrateRemoval: function(type, index) {
      switch(type) {
        case 'basic':
          this.demonstrateSpliceRemoval(index);
          break;
        case 'advanced':
          this.demonstrateFindIndexRemoval(index);
          break;
        case 'bulk':
          this.demonstrateBulkRemoval();
          break;
        case 'confirm':
          this.demonstrateConfirmRemoval(index);
          break;
        case 'animated':
          this.demonstrateAnimatedRemoval(index);
          break;
        case 'history':
          this.demonstrateHistoryRemoval(index);
          break;
      }
    },
    
    demonstrateSpliceRemoval: function(index) {
      const removedItem = this.demonstrationItems[index];
      this.demonstrationItems.splice(index, 1);
      alert(`Удалено методом splice: "${removedItem.text}"`);
      
      // Восстанавливаем через 2 секунды
      setTimeout(() => {
        this.demonstrationItems.splice(index, 0, removedItem);
      }, 2000);
    },
    
    demonstrateFindIndexRemoval: function(index) {
      const item = this.demonstrationItems[index];
      const itemIndex = this.demonstrationItems.findIndex(d => d.id === item.id);
      
      if (itemIndex !== -1) {
        const removedItem = this.demonstrationItems[itemIndex];
        this.demonstrationItems.splice(itemIndex, 1);
        alert(`Удалено методом findIndex + splice: "${removedItem.text}"`);
        
        setTimeout(() => {
          this.demonstrationItems.splice(itemIndex, 0, removedItem);
        }, 2000);
      }
    },
    
    demonstrateBulkRemoval: function() {
      const itemsToRemove = this.demonstrationItems.filter(item => 
        item.type === 'basic' || item.type === 'advanced'
      );
      
      if (itemsToRemove.length === 0) {
        alert('Нет элементов для массового удаления');
        return;
      }
      
      // Удаляем через фильтрацию
      const originalLength = this.demonstrationItems.length;
      this.demonstrationItems = this.demonstrationItems.filter(item => 
        !(item.type === 'basic' || item.type === 'advanced')
      );
      
      alert(`Массовое удаление: удалено ${originalLength - this.demonstrationItems.length} элементов`);
      
      setTimeout(() => {
        // Восстанавливаем оригинальный массив
        this.demonstrationItems = [
          { id: 1, text: 'Удалить по индексу (метод splice)', type: 'basic' },
          { id: 2, text: 'Удалить по ID (метод findIndex + splice)', type: 'advanced' },
          { id: 3, text: 'Удалить несколько элементов (фильтрация)', type: 'bulk' },
          { id: 4, text: 'Удалить с подтверждением', type: 'confirm' },
          { id: 5, text: 'Удалить с анимацией', type: 'animated' },
          { id: 6, text: 'Удалить и сохранить в историю', type: 'history' }
        ];
      }, 2000);
    },
    
    demonstrateConfirmRemoval: function(index) {
      if (confirm('Вы уверены, что хотите удалить этот элемент?')) {
        const removedItem = this.demonstrationItems[index];
        this.demonstrationItems.splice(index, 1);
        alert(`Элемент "${removedItem.text}" удален с подтверждением`);
        
        setTimeout(() => {
          this.demonstrationItems.splice(index, 0, removedItem);
        }, 2000);
      }
    },
    
    demonstrateAnimatedRemoval: function(index) {
      this.animateRemoval('demo-' + index);
      
      setTimeout(() => {
        const removedItem = this.demonstrationItems[index];
        this.demonstrationItems.splice(index, 1);
        alert(`Элемент "${removedItem.text}" удален с анимацией`);
        
        setTimeout(() => {
          this.demonstrationItems.splice(index, 0, removedItem);
        }, 2000);
      }, 300);
    },
    
    demonstrateHistoryRemoval: function(index) {
      const removedItem = this.demonstrationItems[index];
      this.demonstrationItems.splice(index, 1);
      
      this.recordRemoval('Демо-элемент', removedItem.text, 'demo');
      alert(`Элемент "${removedItem.text}" удален и записан в историю`);
      
      setTimeout(() => {
        this.demonstrationItems.splice(index, 0, removedItem);
      }, 2000);
    },
    
    // Вспомогательные методы
    animateRemoval: function(elementId) {
      const element = document.getElementById(elementId);
      if (element) {
        element.classList.add('removing');
        setTimeout(() => {
          element.classList.remove('removing');
        }, 500);
      }
    },
    
    recordRemoval: function(category, item, method) {
      if (!this.removalSettings.keepHistory) return;
      
      const timestamp = new Date().toLocaleTimeString();
      this.removalHistory.unshift({
        category: category,
        item: item,
        method: method,
        time: timestamp
      });
      
      // Ограничиваем историю 20 записями
      if (this.removalHistory.length > 20) {
        this.removalHistory = this.removalHistory.slice(0, 20);
      }
    },
    
    updateStats: function(category, item) {
      this.removalStats.totalRemoved++;
      this.removalStats.lastRemoved = {
        item: item,
        category: category,
        time: new Date().toLocaleTimeString()
      };
      
      // Обновляем статистику по категориям
      if (!this.removalStats.byType[category]) {
        this.removalStats.byType[category] = 0;
      }
      this.removalStats.byType[category]++;
    },
    
    // Методы для восстановления из корзины
    restoreFromBin: function(index) {
      const itemToRestore = this.removalBin[index];
      
      if (itemToRestore.type === 'Цвет') {
        this.bagColors.push({
          id: this.bagColors.length > 0 ? Math.max(...this.bagColors.map(c => c.id)) + 1 : 1,
          name: itemToRestore.name,
          popularity: itemToRestore.popularity || 'Средний'
        });
      }
      
      this.removalBin.splice(index, 1);
      this.recordRemoval('Восстановление', itemToRestore.name, 'restore');
    },
    
    clearBin: function() {
      if (this.removalBin.length === 0) return;
      
      if (confirm(`Очистить корзину (${this.removalBin.length} элементов)?`)) {
        this.removalBin = [];
      }
    },
    
    // Методы для добавления новых элементов
    addNewBagModel: function() {
      if (this.newBagModel.trim() !== '') {
        this.bagModels.push(this.newBagModel.trim());
        this.newBagModel = '';
      }
    },
    
    addNewColor: function() {
      if (this.newColorName.trim() !== '') {
        const newId = this.bagColors.length > 0 ? Math.max(...this.bagColors.map(c => c.id)) + 1 : 1;
        
        this.bagColors.push({
          id: newId,
          name: this.newColorName.trim(),
          popularity: this.newColorPopularity
        });
        
        this.newColorName = '';
        this.newColorPopularity = 'Средний';
      }
    },
    
    // Сброс всех данных
    resetAllData: function() {
      if (confirm('Сбросить все данные к исходному состоянию?')) {
        // Восстанавливаем исходные массивы
        this.bagModels = [
          'Birkin 25 в коже Togo',
          'Birkin 30 в коже Clemence', 
          'Birkin 35 в коже Epsom',
          'Birkin 40 в коже Swift',
          'Birkin Mini в экзотической коже',
          'Birkin Sellier в жесткой коже',
          'Birkin Retourne в мягкой коже'
        ];
        
        this.bagColors = [
          { id: 1, name: 'Noir (черный)', popularity: 'Очень популярный' },
          { id: 2, name: 'Gold (золотой)', popularity: 'Классический' },
          { id: 3, name: 'Rouge (красный)', popularity: 'Эксклюзивный' },
          { id: 4, name: 'Blue (синий)', popularity: 'Современный' },
          { id: 5, name: 'Vert (зеленый)', popularity: 'Редкий' },
          { id: 6, name: 'Rose (розовый)', popularity: 'Женственный' }
        ];
        
        this.bagMaterials = [
          { id: 1, name: 'Кожа Togo', durability: 'Высокая' },
          { id: 2, name: 'Кожа Clemence', durability: 'Средняя' },
          { id: 3, name: 'Кожа Epsom', durability: 'Высокая' },
          { id: 4, name: 'Кожа Swift', durability: 'Средняя' },
          { id: 5, name: 'Экзотическая кожа', durability: 'Очень высокая' },
          { id: 6, name: 'Страусовая кожа', durability: 'Высокая' }
        ];
        
        this.bagFeatures = [
          { id: 1, name: 'Ручная работа мастера', essential: true },
          { id: 2, name: 'Эксклюзивная фурнитура', essential: true },
          { id: 3, name: 'Шелковая подкладка', essential: false },
          { id: 4, name: 'Индивидуальное клеймо', essential: false },
          { id: 5, name: 'Сертификат подлинности', essential: true },
          { id: 6, name: 'Фирменный чехол', essential: false }
        ];
        
        this.conditionalItems = [
          { id: 1, name: 'Birkin 25', price: 12000, available: true },
          { id: 2, name: 'Birkin 30', price: 15000, available: true },
          { id: 3, name: 'Birkin 35', price: 18000, available: false },
          { id: 4, name: 'Kelly 25', price: 11000, available: true },
          { id: 5, name: 'Kelly 28', price: 13000, available: false },
          { id: 6, name: 'Constance 18', price: 10000, available: true }
        ];
        
        this.selectedMaterials = [];
        this.removalHistory = [];
        this.removalBin = [];
        
        this.removalStats = {
          totalRemoved: 0,
          lastRemoved: null,
          byType: {}
        };
      }
    }
  },
  computed: {
    // ... существующие computed свойства ...
    
    // Новые computed свойства для удаления
    bagModelsCount: function() {
      return this.bagModels.length;
    },
    
    bagColorsCount: function() {
      return this.bagColors.length;
    },
    
    bagMaterialsCount: function() {
      return this.bagMaterials.length;
    },
    
    bagFeaturesCount: function() {
      return this.bagFeatures.length;
    },
    
    selectedMaterialsCount: function() {
      return this.selectedMaterials.length;
    },
    
    conditionalItemsCount: function() {
      return this.conditionalItems.length;
    },
    
    unavailableBagsCount: function() {
      return this.conditionalItems.filter(item => !item.available).length;
    },
    
    expensiveBagsCount: function() {
      return this.conditionalItems.filter(item => item.price > 12000).length;
    },
    
    removalHistoryCount: function() {
      return this.removalHistory.length;
    },
    
    removalBinCount: function() {
      return this.removalBin.length;
    },
    
    // Статистика в удобном формате
    formattedStats: function() {
      return {
        total: this.removalStats.totalRemoved,
        last: this.removalStats.lastRemoved ? 
          `${this.removalStats.lastRemoved.item} (${this.removalStats.lastRemoved.time})` : 
          'Нет удалений',
        byCategory: Object.entries(this.removalStats.byType).map(([category, count]) => ({
          category: category,
          count: count
        }))
      };
    },
    
    // Доступные особенности (необязательные)
    nonEssentialFeaturesCount: function() {
      return this.bagFeatures.filter(f => !f.essential).length;
    },
    
    // Статистика по материалам
    materialsByDurability: function() {
      const groups = {};
      this.bagMaterials.forEach(material => {
        if (!groups[material.durability]) {
          groups[material.durability] = [];
        }
        groups[material.durability].push(material);
      });
      return groups;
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
    
    <div class="array-manipulation-section">
      <!-- ... -->
    </div>
    
    <!-- НОВАЯ СЕКЦИЯ: УДАЛЕНИЕ ЭЛЕМЕНТОВ ИЗ МАССИВА -->
    <div class="removal-section">
      <h2>Удаление элементов из массивов в Vue</h2>
      <p class="section-description">
        Изучите различные способы удаления элементов из массивов на примере управления коллекциями Hermès.
      </p>
      
      <!-- Настройки удаления -->
      <div class="removal-settings">
        <h3>Настройки удаления</h3>
        <div class="settings-grid">
          <label class="setting-option">
            <input type="checkbox" v-model="removalSettings.requireConfirmation">
            <span>Требовать подтверждение удаления</span>
          </label>
          <label class="setting-option">
            <input type="checkbox" v-model="removalSettings.enableAnimations">
            <span>Включить анимации удаления</span>
          </label>
          <label class="setting-option">
            <input type="checkbox" v-model="removalSettings.keepHistory">
            <span>Сохранять историю удалений</span>
          </label>
          <label class="setting-option">
            <input type="checkbox" v-model="removalSettings.moveToBin">
            <span>Перемещать в корзину</span>
          </label>
        </div>
      </div>
      
      <!-- Статистика -->
      <div class="removal-stats">
        <h3>Статистика удалений</h3>
        <div class="stats-grid">
          <div class="stat-card">
            <div class="stat-value">{{ removalStats.totalRemoved }}</div>
            <div class="stat-label">Всего удалено</div>
          </div>
          <div class="stat-card">
            <div class="stat-value">{{ removalHistoryCount }}</div>
            <div class="stat-label">Записей в истории</div>
          </div>
          <div class="stat-card">
            <div class="stat-value">{{ removalBinCount }}</div>
            <div class="stat-label">В корзине</div>
          </div>
          <div class="stat-card">
            <div class="stat-value">{{ formattedStats.last.split('(')[0] }}</div>
            <div class="stat-label">Последнее удаление</div>
          </div>
        </div>
      </div>
      
      <!-- Задание 1: Удаление по клику на элемент списка -->
      <div class="removal-task">
        <h3>Задание 1: Удаление моделей сумок по клику</h3>
        
        <div class="task-description">
          <p>Кликните на любую модель сумки, чтобы удалить её из списка.</p>
          <p>Используется метод <code>splice(index, 1)</code> для удаления по индексу.</p>
          <p>Всего моделей: <span class="count-badge">{{ bagModelsCount }}</span></p>
        </div>
        
        <div class="task-controls">
          <div class="add-control">
            <input 
              type="text" 
              v-model="newBagModel"
              @keyup.enter="addNewBagModel"
              placeholder="Добавить новую модель..."
              class="add-input"
            >
            <button 
              @click="addNewBagModel"
              :disabled="!newBagModel.trim()"
              class="add-btn"
            >
              Добавить
            </button>
          </div>
        </div>
        
        <div class="array-display">
          <h4>Доступные модели сумок Birkin:</h4>
          
          <div v-if="bagModels.length > 0" class="clickable-list">
            <div 
              v-for="(model, index) in bagModels" 
              :key="index"
              @click="removeBagModel(index)"
              class="clickable-item"
              :title="`Кликните, чтобы удалить "${model}"`"
            >
              <span class="item-text">{{ model }}</span>
              <span class="click-hint">(клик для удаления)</span>
            </div>
          </div>
          
          <div v-else class="empty-state">
            <p>Все модели удалены. Добавьте новые модели!</p>
          </div>
        </div>
        
        <div class="explanation">
          <h4>Как это работает:</h4>
          <p>Метод <code>removeBagModel(index)</code> получает индекс элемента.</p>
          <p><code>this.bagModels.splice(index, 1)</code> удаляет один элемент по указанному индексу.</p>
          <p>Vue автоматически обновляет отображение списка после удаления.</p>
        </div>
      </div>
      
      <!-- Задание 2: Удаление с кнопкой и подтверждением -->
      <div class="removal-task">
        <h3>Задание 2: Удаление цветов с кнопкой и подтверждением</h3>
        
        <div class="task-description">
          <p>Используйте кнопку "Удалить" для удаления цвета с подтверждением.</p>
          <p>Используется метод <code>findIndex()</code> для поиска по ID, затем <code>splice()</code> для удаления.</p>
          <p>Всего цветов: <span class="count-badge">{{ bagColorsCount }}</span></p>
        </div>
        
        <div class="task-controls">
          <div class="add-control">
            <input 
              type="text" 
              v-model="newColorName"
              placeholder="Новый цвет..."
              class="add-input"
            >
            <select v-model="newColorPopularity" class="popularity-select">
              <option value="Очень популярный">Очень популярный</option>
              <option value="Классический">Классический</option>
              <option value="Эксклюзивный">Эксклюзивный</option>
              <option value="Современный">Современный</option>
              <option value="Редкий">Редкий</option>
              <option value="Женственный">Женственный</option>
            </select>
            <button 
              @click="addNewColor"
              :disabled="!newColorName.trim()"
              class="add-btn"
            >
              Добавить цвет
            </button>
          </div>
        </div>
        
        <div class="array-display">
          <h4>Цвета сумок Birkin:</h4>
          
          <div v-if="bagColors.length > 0" class="color-grid">
            <div 
              v-for="color in bagColors" 
              :key="color.id"
              :id="'color-' + color.id"
              class="color-card"
            >
              <div class="color-header">
                <h5>{{ color.name }}</h5>
                <span class="popularity-badge" :class="getPopularityClass(color.popularity)">
                  {{ color.popularity }}
                </span>
              </div>
              <div class="color-actions">
                <button 
                  @click="removeColorById(color.id)"
                  class="remove-button"
                >
                  Удалить цвет
                </button>
              </div>
            </div>
          </div>
          
          <div v-else class="empty-state">
            <p>Все цвета удалены. Добавьте новые цвета!</p>
          </div>
        </div>
        
        <div class="explanation">
          <h4>Как это работает:</h4>
          <p><code>findIndex(color => color.id === id)</code> находит индекс элемента по ID.</p>
          <p>Проверка <code>if (index !== -1)</code> гарантирует, что элемент найден.</p>
          <p><code>splice(index, 1)</code> удаляет найденный элемент.</p>
          <p>Подтверждение через <code>confirm()</code> предотвращает случайное удаление.</p>
        </div>
      </div>
      
      <!-- Задание 3: Массовое удаление -->
      <div class="removal-task">
        <h3>Задание 3: Массовое удаление материалов</h3>
        
        <div class="task-description">
          <p>Отметьте материалы для удаления и используйте кнопки для массового удаления.</p>
          <p>Выбрано материалов: <span class="count-badge">{{ selectedMaterialsCount }}</span> из {{ bagMaterialsCount }}</p>
        </div>
        
        <div class="bulk-controls">
          <button 
            @click="removeSelectedMaterials"
            :disabled="selectedMaterialsCount === 0"
            class="bulk-remove-btn"
          >
            Удалить выбранные ({{ selectedMaterialsCount }})
          </button>
          <button 
            @click="removeAllMaterials"
            :disabled="bagMaterialsCount === 0"
            class="remove-all-btn"
          >
            Удалить все материалы
          </button>
        </div>
        
        <div class="array-display">
          <h4>Материалы для сумок Birkin:</h4>
          
          <div v-if="bagMaterials.length > 0" class="materials-grid">
            <div 
              v-for="material in bagMaterials" 
              :key="material.id"
              :id="'material-' + material.id"
              class="material-card"
              :class="{ 'selected': selectedMaterials.includes(material.id) }"
            >
              <label class="material-select">
                <input 
                  type="checkbox" 
                  :checked="selectedMaterials.includes(material.id)"
                  @change="toggleMaterialSelection(material.id)"
                >
                <span class="checkmark"></span>
              </label>
              
              <div class="material-info">
                <h5>{{ material.name }}</h5>
                <p>Прочность: {{ material.durability }}</p>
              </div>
              
              <button 
                @click="toggleMaterialSelection(material.id)"
                class="select-btn"
              >
                {{ selectedMaterials.includes(material.id) ? 'Отменить' : 'Выбрать' }}
              </button>
            </div>
          </div>
          
          <div v-else class="empty-state">
            <p>Все материалы удалены</p>
          </div>
        </div>
        
        <div class="explanation">
          <h4>Как это работает:</h4>
          <p>Массив <code>selectedMaterials</code> хранит ID выбранных элементов.</p>
          <p>Метод <code>removeSelectedMaterials()</code> удаляет все выбранные элементы.</p>
          <p>Удаление в обратном порядке предотвращает проблемы с индексами.</p>
        </div>
      </div>
      
      <!-- Задание 4: Удаление по условию -->
      <div class="removal-task">
        <h3>Задание 4: Удаление особенностей и сумок по условию</h3>
        
        <div class="task-description">
          <p>Удаляйте элементы на основе условий: обязательность, цена, доступность.</p>
        </div>
        
        <div class="conditional-controls">
          <div class="control-group">
            <h4>Особенности сумок</h4>
            <p>Необязательных особенностей: {{ nonEssentialFeaturesCount }}</p>
            <button 
              @click="removeNonEssentialFeatures"
              :disabled="nonEssentialFeaturesCount === 0"
              class="conditional-btn"
            >
              Удалить необязательные особенности
            </button>
          </div>
          
          <div class="control-group">
            <h4>Сумки по цене</h4>
            <p>Сумок дороже $12,000: {{ expensiveBagsCount }}</p>
            <button 
              @click="removeExpensiveBags"
              :disabled="expensiveBagsCount === 0"
              class="conditional-btn"
            >
              Удалить дорогие сумки (> $12,000)
            </button>
          </div>
          
          <div class="control-group">
            <h4>Сумки по доступности</h4>
            <p>Недоступных сумок: {{ unavailableBagsCount }}</p>
            <button 
              @click="removeUnavailableBags"
              :disabled="unavailableBagsCount === 0"
              class="conditional-btn"
            >
              Удалить недоступные сумки
            </button>
          </div>
        </div>
        
        <div class="array-display-grid">
          <div class="display-column">
            <h4>Особенности сумок:</h4>
            <div v-if="bagFeatures.length > 0" class="features-list">
              <div 
                v-for="feature in bagFeatures" 
                :key="feature.id"
                class="feature-item"
                :class="{ 'essential': feature.essential }"
              >
                <span class="feature-name">{{ feature.name }}</span>
                <span class="feature-type" :class="{ 'essential': feature.essential }">
                  {{ feature.essential ? 'Обязательная' : 'Необязательная' }}
                </span>
                <button 
                  @click="removeFeatureById(feature.id)"
                  class="small-remove-btn"
                >
                  ×
                </button>
              </div>
            </div>
          </div>
          
          <div class="display-column">
            <h4>Сумки в каталоге:</h4>
            <div v-if="conditionalItems.length > 0" class="bags-list">
              <div 
                v-for="bag in conditionalItems" 
                :key="bag.id"
                class="bag-item"
                :class="{ 'unavailable': !bag.available }"
              >
                <div class="bag-info">
                  <h5>{{ bag.name }}</h5>
                  <p>Цена: ${{ bag.price.toLocaleString() }}</p>
                  <p :class="{ 'available': bag.available, 'unavailable': !bag.available }">
                    {{ bag.available ? 'Доступна' : 'Недоступна' }}
                  </p>
                </div>
                <button 
                  @click="removeBagById(bag.id)"
                  class="small-remove-btn"
                >
                  ×
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Демонстрация разных способов удаления -->
      <div class="demonstration-section">
        <h3>Демонстрация различных способов удаления</h3>
        
        <div class="demo-grid">
          <div 
            v-for="(item, index) in demonstrationItems" 
            :key="item.id"
            class="demo-card"
            :class="item.type"
          >
            <p>{{ item.text }}</p>
            <button 
              @click="demonstrateRemoval(item.type, index)"
              class="demo-btn"
            >
              Показать
            </button>
          </div>
        </div>
      </div>
      
      <!-- История удалений и корзина -->
      <div class="history-section">
        <div class="history-column">
          <h3>История удалений</h3>
          <div v-if="removalHistory.length > 0" class="history-list">
            <div 
              v-for="(record, index) in removalHistory" 
              :key="index"
              class="history-item"
            >
              <span class="history-time">{{ record.time }}</span>
              <span class="history-action">{{ record.action || 'Удаление' }}</span>
              <span class="history-category">{{ record.category }}</span>
              <span class="history-item-name">{{ record.item }}</span>
              <span class="history-method">{{ record.method }}</span>
            </div>
          </div>
          <div v-else class="empty-history">
            <p>История удалений пуста</p>
          </div>
        </div>
        
        <div class="history-column">
          <h3>Корзина удаленных элементов</h3>
          <div class="bin-controls">
            <button 
              @click="clearBin"
              :disabled="removalBinCount === 0"
              class="bin-clear-btn"
            >
              Очистить корзину
            </button>
          </div>
          
          <div v-if="removalBin.length > 0" class="bin-list">
            <div 
              v-for="(item, index) in removalBin" 
              :key="index"
              class="bin-item"
            >
              <div class="bin-item-info">
                <h5>{{ item.name }}</h5>
                <p>Тип: {{ item.type }}</p>
                <p>Удалено: {{ item.removedAt }}</p>
              </div>
              <button 
                @click="restoreFromBin(index)"
                class="restore-btn"
              >
                Восстановить
              </button>
            </div>
          </div>
          <div v-else class="empty-bin">
            <p>Корзина пуста</p>
          </div>
        </div>
      </div>
      
      <!-- Кнопка сброса -->
      <div class="reset-section">
        <button @click="resetAllData" class="reset-all-btn">
          Сбросить все данные к исходному состоянию
        </button>
      </div>
    </div>
    
    <!-- Остальные существующие секции -->
    <!-- ... -->
  </div>
</template>

<style>
/* Стили для новой секции удаления элементов */
.removal-section {
  margin-top: 40px;
  padding: 25px;
  background-color: #fffefb;
  border-radius: 12px;
  border: 1px solid #e8d4b2;
  border-left: 4px solid #f56c6c;
}

.removal-section h2 {
  color: #f56c6c;
}

.section-description {
  text-align: center;
  font-style: italic;
  color: #5d4037;
  margin-bottom: 30px;
  padding: 15px !important;
  background-color: #ffebee !important;
  border-left: 4px solid #f56c6c !important;
}

/* Настройки удаления */
.removal-settings {
  margin-bottom: 30px;
  padding: 20px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
}

.settings-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 15px;
  margin-top: 15px;
}

.setting-option {
  display: flex;
  align-items: center;
  padding: 10px;
  background-color: #f5f5f5;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s;
}

.setting-option:hover {
  background-color: #e0e0e0;
}

.setting-option input[type="checkbox"] {
  margin-right: 10px;
  width: 18px;
  height: 18px;
  cursor: pointer;
}

/* Статистика */
.removal-stats {
  margin-bottom: 30px;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
  margin-top: 15px;
}

.stat-card {
  padding: 20px;
  background-color: white;
  border-radius: 10px;
  border: 1px solid #e8d4b2;
  text-align: center;
  box-shadow: 0 4px 12px rgba(0,0,0,0.05);
  transition: all 0.3s;
}

.stat-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 6px 20px rgba(0,0,0,0.1);
}

.stat-value {
  font-size: 32px;
  font-weight: bold;
  color: #f56c6c;
  margin-bottom: 10px;
}

.stat-label {
  font-size: 14px;
  color: #8b7355;
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* Задания по удалению */
.removal-task {
  margin: 30px 0;
  padding: 25px;
  background-color: #f9f7f3;
  border-radius: 10px;
  border-left: 4px solid #8b7355;
}

.removal-task h3 {
  color: #f56c6c;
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

.count-badge {
  display: inline-block;
  background-color: #f56c6c;
  color: white;
  padding: 2px 8px;
  border-radius: 12px;
  font-size: 14px;
  font-weight: bold;
  margin: 0 5px;
}

/* Элементы управления */
.task-controls {
  margin: 20px 0;
}

.add-control {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.add-input {
  flex-grow: 1;
  padding: 12px 15px;
  border: 2px solid #d4c5a8;
  border-radius: 8px;
  font-size: 16px;
  min-width: 200px;
}

.add-input:focus {
  outline: none;
  border-color: #f56c6c;
}

.popularity-select {
  padding: 12px 15px;
  border: 2px solid #d4c5a8;
  border-radius: 8px;
  background-color: white;
  color: #5d4037;
  min-width: 180px;
}

.add-btn {
  background-color: #4caf50;
  color: white;
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 500;
  transition: all 0.3s;
}

.add-btn:hover:not(:disabled) {
  background-color: #3d8b40;
  transform: translateY(-2px);
}

.add-btn:disabled {
  background-color: #ddd;
  cursor: not-allowed;
}

/* Списки для удаления по клику */
.clickable-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-top: 20px;
}

.clickable-item {
  padding: 15px 20px;
  background-color: white;
  border: 2px solid #e8d4b2;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.clickable-item:hover {
  background-color: #ffebee;
  border-color: #f56c6c;
  transform: translateX(5px);
}

.clickable-item:active {
  transform: translateX(5px) scale(0.98);
}

.item-text {
  font-weight: 500;
  color: #5d4037;
}

.click-hint {
  font-size: 12px;
  color: #f56c6c;
  font-style: italic;
}

.empty-state {
  padding: 40px;
  text-align: center;
  background-color: #f5f5f5;
  border-radius: 8px;
  border: 2px dashed #ddd;
  margin-top: 20px;
}

.empty-state p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  color: #999 !important;
  font-style: italic;
}

/* Сетка цветов */
.color-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.color-card {
  padding: 20px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
  transition: all 0.3s;
}

.color-card.removing {
  animation: fadeOut 0.5s forwards;
}

@keyframes fadeOut {
  from { opacity: 1; transform: scale(1); }
  to { opacity: 0; transform: scale(0.9); }
}

.color-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 15px;
}

.color-header h5 {
  margin: 0;
  color: #5d4037;
  font-size: 16px;
}

.popularity-badge {
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 500;
}

.popularity-badge.Очень\ популярный {
  background-color: #f56c6c;
  color: white;
}

.popularity-badge.Классический {
  background-color: #8b7355;
  color: white;
}

.popularity-badge.Эксклюзивный {
  background-color: #a0522d;
  color: white;
}

.popularity-badge.Современный {
  background-color: #2196f3;
  color: white;
}

.popularity-badge.Редкий {
  background-color: #9c27b0;
  color: white;
}

.popularity-badge.Женственный {
  background-color: #e91e63;
  color: white;
}

.color-actions {
  text-align: center;
}

.remove-button {
  background-color: #f56c6c;
  color: white;
  padding: 8px 16px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.3s;
  width: 100%;
}

.remove-button:hover {
  background-color: #f44336;
  transform: translateY(-2px);
}

/* Массовое удаление */
.bulk-controls {
  display: flex;
  gap: 15px;
  margin: 20px 0;
  flex-wrap: wrap;
}

.bulk-remove-btn, .remove-all-btn {
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 500;
  transition: all 0.3s;
}

.bulk-remove-btn {
  background-color: #f56c6c;
  color: white;
}

.bulk-remove-btn:hover:not(:disabled) {
  background-color: #f44336;
  transform: translateY(-2px);
}

.remove-all-btn {
  background-color: #ff9800;
  color: white;
}

.remove-all-btn:hover:not(:disabled) {
  background-color: #f57c00;
  transform: translateY(-2px);
}

.bulk-remove-btn:disabled, .remove-all-btn:disabled {
  background-color: #ddd;
  cursor: not-allowed;
}

/* Материалы */
.materials-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 15px;
  margin-top: 20px;
}

.material-card {
  padding: 20px;
  background-color: white;
  border: 2px solid #e8d4b2;
  border-radius: 8px;
  display: flex;
  align-items: center;
  gap: 15px;
  transition: all 0.3s;
}

.material-card.selected {
  background-color: #ffebee;
  border-color: #f56c6c;
}

.material-card.removing {
  animation: fadeOut 0.5s forwards;
}

.material-select {
  position: relative;
  cursor: pointer;
}

.material-select input[type="checkbox"] {
  position: absolute;
  opacity: 0;
  cursor: pointer;
  width: 20px;
  height: 20px;
}

.checkmark {
  position: relative;
  display: block;
  width: 20px;
  height: 20px;
  background-color: white;
  border: 2px solid #d4c5a8;
  border-radius: 4px;
}

.material-select input:checked ~ .checkmark {
  background-color: #f56c6c;
  border-color: #f56c6c;
}

.material-select input:checked ~ .checkmark::after {
  content: '';
  position: absolute;
  left: 6px;
  top: 2px;
  width: 6px;
  height: 10px;
  border: solid white;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}

.material-info {
  flex-grow: 1;
}

.material-info h5 {
  margin: 0 0 5px 0;
  color: #5d4037;
}

.material-info p {
  background-color: transparent !important;
  padding: 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  font-size: 14px !important;
  color: #8b7355 !important;
}

.select-btn {
  background-color: #e0e0e0;
  color: #5d4037;
  padding: 6px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  white-space: nowrap;
}

.material-card.selected .select-btn {
  background-color: #f56c6c;
  color: white;
}

/* Условное удаление */
.conditional-controls {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin: 25px 0;
}

.control-group {
  padding: 20px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
  text-align: center;
}

.control-group h4 {
  margin-top: 0;
  color: #5d4037;
}

.control-group p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 10px 0 !important;
  border: none !important;
  box-shadow: none !important;
  color: #8b7355 !important;
}

.conditional-btn {
  background-color: #ff9800;
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  width: 100%;
  transition: all 0.3s;
}

.conditional-btn:hover:not(:disabled) {
  background-color: #f57c00;
  transform: translateY(-2px);
}

.conditional-btn:disabled {
  background-color: #ddd;
  cursor: not-allowed;
}

/* Сетка отображения */
.array-display-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
  margin-top: 25px;
}

@media (max-width: 768px) {
  .array-display-grid {
    grid-template-columns: 1fr;
  }
}

.display-column {
  padding: 20px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
}

.features-list, .bags-list {
  margin-top: 15px;
}

.feature-item, .bag-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 15px;
  margin: 8px 0;
  background-color: #f5f5f5;
  border-radius: 6px;
  border-left: 4px solid #e8d4b2;
}

.feature-item.essential {
  background-color: #f0f9eb;
  border-left-color: #4caf50;
}

.bag-item.unavailable {
  background-color: #ffebee;
  border-left-color: #f56c6c;
}

.feature-name, .bag-info h5 {
  margin: 0;
  color: #5d4037;
  font-size: 14px;
}

.feature-type {
  font-size: 12px;
  padding: 2px 8px;
  border-radius: 12px;
  background-color: #e0e0e0;
  color: #5d4037;
}

.feature-type.essential {
  background-color: #4caf50;
  color: white;
}

.bag-info p {
  background-color: transparent !important;
  padding: 2px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  font-size: 12px !important;
}

.available {
  color: #4caf50 !important;
}

.unavailable {
  color: #f56c6c !important;
}

.small-remove-btn {
  background-color: #f56c6c;
  color: white;
  border: none;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
}

.small-remove-btn:hover {
  background-color: #f44336;
  transform: scale(1.1);
}

/* Демонстрационная секция */
.demonstration-section {
  margin: 40px 0;
}

.demo-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.demo-card {
  padding: 25px;
  background-color: white;
  border-radius: 8px;
  border: 2px solid;
  transition: all 0.3s;
  text-align: center;
}

.demo-card.basic {
  border-color: #2196f3;
}

.demo-card.advanced {
  border-color: #4caf50;
}

.demo-card.bulk {
  border-color: #ff9800;
}

.demo-card.confirm {
  border-color: #9c27b0;
}

.demo-card.animated {
  border-color: #e91e63;
}

.demo-card.history {
  border-color: #607d8b;
}

.demo-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
}

.demo-card p {
  background-color: transparent !important;
  padding: 0 !important;
  margin: 0 0 15px 0 !important;
  border: none !important;
  box-shadow: none !important;
  color: #5d4037 !important;
  font-weight: 500;
}

.demo-btn {
  background-color: #2196f3;
  color: white;
  padding: 8px 16px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s;
}

.demo-btn:hover {
  background-color: #0d8bf2;
  transform: translateY(-2px);
}

/* История удалений */
.history-section {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
  margin: 40px 0;
}

@media (max-width: 768px) {
  .history-section {
    grid-template-columns: 1fr;
  }
}

.history-column {
  padding: 25px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
}

.bin-controls {
  margin-bottom: 20px;
}

.bin-clear-btn {
  background-color: #f56c6c;
  color: white;
  padding: 8px 16px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

.bin-clear-btn:hover:not(:disabled) {
  background-color: #f44336;
}

.history-list, .bin-list {
  max-height: 300px;
  overflow-y: auto;
  border: 1px solid #e8d4b2;
  border-radius: 6px;
}

.history-item {
  display: grid;
  grid-template-columns: 80px 100px 120px 1fr 80px;
  gap: 10px;
  padding: 12px 15px;
  border-bottom: 1px solid #f0f0f0;
  font-size: 12px;
  align-items: center;
}

.history-item:last-child {
  border-bottom: none;
}

.history-time {
  color: #8b7355;
  font-family: 'Courier New', monospace;
}

.history-action {
  background-color: #f56c6c;
  color: white;
  padding: 2px 6px;
  border-radius: 4px;
  text-align: center;
}

.history-category {
  color: #5d4037;
  font-weight: 500;
}

.history-item-name {
  color: #a0522d;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.history-method {
  color: #8b7355;
  font-style: italic;
  text-align: right;
}

.bin-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px;
  border-bottom: 1px solid #f0f0f0;
}

.bin-item:last-child {
  border-bottom: none;
}

.bin-item-info h5 {
  margin: 0 0 5px 0;
  color: #5d4037;
}

.bin-item-info p {
  background-color: transparent !important;
  padding: 0 !important;
  margin: 2px 0 !important;
  border: none !important;
  box-shadow: none !important;
  font-size: 12px !important;
  color: #8b7355 !important;
}

.restore-btn {
  background-color: #4caf50;
  color: white;
  padding: 6px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  white-space: nowrap;
}

.restore-btn:hover {
  background-color: #3d8b40;
}

.empty-history, .empty-bin {
  padding: 40px;
  text-align: center;
  border: 2px dashed #ddd;
  border-radius: 6px;
  background-color: #f5f5f5;
}

.empty-history p, .empty-bin p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  color: #999 !important;
  font-style: italic;
}

/* Кнопка сброса */
.reset-section {
  text-align: center;
  margin-top: 30px;
}

.reset-all-btn {
  background-color: #ff5722;
  color: white;
  padding: 15px 30px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
  font-weight: 500;
  transition: all 0.3s;
}

.reset-all-btn:hover {
  background-color: #e64a19;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(255, 87, 34, 0.3);
}

/* Вспомогательные классы для анимаций */
.removing {
  animation: fadeOut 0.5s forwards !important;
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

/* Вспомогательный метод для вычисления класса популярности */
.getPopularityClass: function(popularity) {
  const map = {
    'Очень популярный': 'very-popular',
    'Классический': 'classic',
    'Эксклюзивный': 'exclusive',
    'Современный': 'modern',
    'Редкий': 'rare',
    'Женственный': 'feminine'
  };
  return map[popularity] || 'default';
}
</style>