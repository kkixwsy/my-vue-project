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
      
      // НОВЫЕ ДАННЫЕ ДЛЯ УДАЛЕНИЯ ОБЪЕКТОВ ИЗ МАССИВОВ
      
      // Массив VIP-клиентов Hermès
      vipClients: [
        {
          id: 1,
          name: 'Анна Иванова',
          email: 'anna@example.com',
          phone: '+7 (123) 456-7890',
          status: 'Platinum',
          totalSpent: 250000,
          joinDate: '2018-05-15',
          favoriteModel: 'Birkin 30'
        },
        {
          id: 2,
          name: 'Мария Петрова',
          email: 'maria@example.com',
          phone: '+7 (234) 567-8901',
          status: 'Gold',
          totalSpent: 150000,
          joinDate: '2019-08-22',
          favoriteModel: 'Kelly 25'
        },
        {
          id: 3,
          name: 'Елена Сидорова',
          email: 'elena@example.com',
          phone: '+7 (345) 678-9012',
          status: 'Silver',
          totalSpent: 80000,
          joinDate: '2020-02-10',
          favoriteModel: 'Constance 18'
        },
        {
          id: 4,
          name: 'Ольга Кузнецова',
          email: 'olga@example.com',
          phone: '+7 (456) 789-0123',
          status: 'Platinum',
          totalSpent: 300000,
          joinDate: '2017-11-30',
          favoriteModel: 'Birkin 35'
        },
        {
          id: 5,
          name: 'Татьяна Смирнова',
          email: 'tatiana@example.com',
          phone: '+7 (567) 890-1234',
          status: 'Gold',
          totalSpent: 120000,
          joinDate: '2021-01-15',
          favoriteModel: 'Birkin 25'
        }
      ],
      
      // Массив мастеров Hermès
      artisans: [
        {
          id: 101,
          name: 'Жан-Пьер Леброн',
          specialty: 'Кожаные изделия',
          experience: 25,
          status: 'Старший мастер',
          hourlyRate: 150,
          completedOrders: 420
        },
        {
          id: 102,
          name: 'Пьер Дюпон',
          specialty: 'Экзотическая кожа',
          experience: 18,
          status: 'Ведущий мастер',
          hourlyRate: 180,
          completedOrders: 315
        },
        {
          id: 103,
          name: 'Люк Мартен',
          specialty: 'Фурнитура и замки',
          experience: 12,
          status: 'Мастер',
          hourlyRate: 120,
          completedOrders: 210
        },
        {
          id: 104,
          name: 'Софи Бернар',
          specialty: 'Шелковая подкладка',
          experience: 8,
          status: 'Младший мастер',
          hourlyRate: 90,
          completedOrders: 125
        }
      ],
      
      // Массив текущих заказов
      currentOrders: [
        {
          id: 1001,
          clientName: 'Анна Иванова',
          bagModel: 'Birkin 30 Gold',
          material: 'Кожа Togo',
          orderDate: '2024-01-15',
          status: 'В производстве',
          estimatedCompletion: '2024-07-15',
          price: 25000
        },
        {
          id: 1002,
          clientName: 'Мария Петрова',
          bagModel: 'Kelly 25 Noir',
          material: 'Экзотическая кожа',
          orderDate: '2024-02-10',
          status: 'В ожидании',
          estimatedCompletion: '2024-09-10',
          price: 35000
        },
        {
          id: 1003,
          clientName: 'Елена Сидорова',
          bagModel: 'Constance 18 Rouge',
          material: 'Кожа Epsom',
          orderDate: '2024-03-05',
          status: 'Проектирование',
          estimatedCompletion: '2024-08-05',
          price: 18000
        },
        {
          id: 1004,
          clientName: 'Ольга Кузнецова',
          bagModel: 'Birkin 35 Blue',
          material: 'Кожа Clemence',
          orderDate: '2024-01-30',
          status: 'Завершен',
          estimatedCompletion: '2024-06-30',
          price: 28000
        }
      ],
      
      // Массив бутиков Hermès
      boutiques: [
        {
          id: 201,
          city: 'Париж',
          address: '24 Rue du Faubourg Saint-Honoré',
          manager: 'Изабель Марсо',
          openingYear: 1837,
          size: 'Флагманский',
          monthlyRevenue: 5000000
        },
        {
          id: 202,
          city: 'Нью-Йорк',
          address: '691 Madison Avenue',
          manager: 'Роберт Смит',
          openingYear: 1978,
          size: 'Крупный',
          monthlyRevenue: 3500000
        },
        {
          id: 203,
          city: 'Токио',
          address: '5-4-30 Minami-Aoyama',
          manager: 'Юки Танака',
          openingYear: 1985,
          size: 'Средний',
          monthlyRevenue: 2800000
        },
        {
          id: 204,
          city: 'Москва',
          address: 'ул. Тверская, 10',
          manager: 'Алексей Волков',
          openingYear: 2005,
          size: 'Малый',
          monthlyRevenue: 1500000
        }
      ],
      
      // Новые данные для добавления
      newClient: {
        name: '',
        email: '',
        phone: '',
        status: 'Silver',
        favoriteModel: 'Birkin 25'
      },
      
      newArtisan: {
        name: '',
        specialty: 'Кожаные изделия',
        experience: 5,
        status: 'Младший мастер',
        hourlyRate: 80
      },
      
      newOrder: {
        clientName: '',
        bagModel: '',
        material: 'Кожа Togo',
        status: 'В ожидании'
      },
      
      newBoutique: {
        city: '',
        address: '',
        manager: '',
        openingYear: new Date().getFullYear(),
        size: 'Малый'
      },
      
      // Фильтры и поиск
      searchQuery: '',
      selectedStatus: 'all',
      sortBy: 'name',
      sortOrder: 'asc',
      
      // Выбранные элементы для массового удаления
      selectedClients: [],
      selectedArtisans: [],
      selectedOrders: [],
      selectedBoutiques: [],
      
      // История удалений объектов
      objectRemovalHistory: [],
      
      // Статистика
      objectStats: {
        totalClients: 5,
        totalArtisans: 4,
        totalOrders: 4,
        totalBoutiques: 4,
        totalRemoved: 0
      }
    }
  },
  methods: {
    // ... существующие методы ...
    
    // НОВЫЕ МЕТОДЫ ДЛЯ УДАЛЕНИЯ ОБЪЕКТОВ ИЗ МАССИВОВ
    
    // Удаление клиента по ID
    removeClient: function(id) {
      const client = this.vipClients.find(c => c.id === id);
      if (!client) return;
      
      if (confirm(`Удалить клиента "${client.name}"? Эта операция необратима.`)) {
        // Используем filter для создания нового массива без удаленного элемента
        this.vipClients = this.vipClients.filter(client => client.id !== id);
        
        // Записываем в историю
        this.recordObjectRemoval('Клиент', client.name, 'single');
        
        // Обновляем статистику
        this.updateObjectStats();
        
        // Удаляем из выбранных
        const index = this.selectedClients.indexOf(id);
        if (index !== -1) {
          this.selectedClients.splice(index, 1);
        }
      }
    },
    
    // Удаление мастера по ID
    removeArtisan: function(id) {
      const artisan = this.artisans.find(a => a.id === id);
      if (!artisan) return;
      
      if (confirm(`Удалить мастера "${artisan.name}"?`)) {
        // Альтернативный способ: находим индекс и удаляем через splice
        const index = this.artisans.findIndex(artisan => artisan.id === id);
        if (index !== -1) {
          const removedArtisan = this.artisans[index];
          this.artisans.splice(index, 1);
          
          this.recordObjectRemoval('Мастер', removedArtisan.name, 'single');
          this.updateObjectStats();
          
          // Удаляем из выбранных
          const selectedIndex = this.selectedArtisans.indexOf(id);
          if (selectedIndex !== -1) {
            this.selectedArtisans.splice(selectedIndex, 1);
          }
        }
      }
    },
    
    // Удаление заказа по ID
    removeOrder: function(id) {
      const order = this.currentOrders.find(o => o.id === id);
      if (!order) return;
      
      if (confirm(`Отменить заказ #${id} на "${order.bagModel}"?`)) {
        // Еще один способ: используем for и splice
        for (let i = 0; i < this.currentOrders.length; i++) {
          if (this.currentOrders[i].id === id) {
            const removedOrder = this.currentOrders[i];
            this.currentOrders.splice(i, 1);
            
            this.recordObjectRemoval('Заказ', `#${id} - ${order.bagModel}`, 'single');
            this.updateObjectStats();
            
            // Удаляем из выбранных
            const selectedIndex = this.selectedOrders.indexOf(id);
            if (selectedIndex !== -1) {
              this.selectedOrders.splice(selectedIndex, 1);
            }
            break;
          }
        }
      }
    },
    
    // Удаление бутика по ID
    removeBoutique: function(id) {
      const boutique = this.boutiques.find(b => b.id === id);
      if (!boutique) return;
      
      if (confirm(`Закрыть бутик в ${boutique.city}?`)) {
        // Используем filter
        this.boutiques = this.boutiques.filter(boutique => boutique.id !== id);
        
        this.recordObjectRemoval('Бутик', `${boutique.city} - ${boutique.address}`, 'single');
        this.updateObjectStats();
        
        // Удаляем из выбранных
        const index = this.selectedBoutiques.indexOf(id);
        if (index !== -1) {
          this.selectedBoutiques.splice(index, 1);
        }
      }
    },
    
    // Массовое удаление клиентов
    removeSelectedClients: function() {
      if (this.selectedClients.length === 0) {
        alert('Выберите клиентов для удаления');
        return;
      }
      
      const count = this.selectedClients.length;
      if (!confirm(`Удалить выбранных клиентов (${count} человек)?`)) {
        return;
      }
      
      // Удаляем в обратном порядке
      const clientsToRemove = [...this.selectedClients].sort((a, b) => b - a);
      
      clientsToRemove.forEach(id => {
        const client = this.vipClients.find(c => c.id === id);
        if (client) {
          this.vipClients = this.vipClients.filter(c => c.id !== id);
          this.recordObjectRemoval('Клиент', client.name, 'bulk');
        }
      });
      
      this.selectedClients = [];
      this.updateObjectStats();
    },
    
    // Массовое удаление мастеров
    removeSelectedArtisans: function() {
      if (this.selectedArtisans.length === 0) {
        alert('Выберите мастеров для удаления');
        return;
      }
      
      const count = this.selectedArtisans.length;
      if (!confirm(`Удалить выбранных мастеров (${count} человек)?`)) {
        return;
      }
      
      // Удаляем через фильтрацию
      this.artisans = this.artisans.filter(artisan => 
        !this.selectedArtisans.includes(artisan.id)
      );
      
      // Записываем в историю
      this.selectedArtisans.forEach(id => {
        const artisan = this.artisans.find(a => a.id === id);
        if (artisan) {
          this.recordObjectRemoval('Мастер', artisan.name, 'bulk');
        }
      });
      
      this.selectedArtisans = [];
      this.updateObjectStats();
    },
    
    // Удаление по условию (статус)
    removeByStatus: function(status) {
      const clientsToRemove = this.vipClients.filter(client => client.status === status);
      
      if (clientsToRemove.length === 0) {
        alert(`Нет клиентов со статусом "${status}"`);
        return;
      }
      
      if (!confirm(`Удалить всех клиентов со статусом "${status}" (${clientsToRemove.length} человек)?`)) {
        return;
      }
      
      // Удаляем через filter
      this.vipClients = this.vipClients.filter(client => client.status !== status);
      
      // Записываем в историю
      clientsToRemove.forEach(client => {
        this.recordObjectRemoval('Клиент', `${client.name} (${status})`, 'status');
      });
      
      this.updateObjectStats();
    },
    
    // Удаление мастеров с небольшим опытом
    removeJuniorArtisans: function() {
      const juniorArtisans = this.artisans.filter(artisan => artisan.experience < 10);
      
      if (juniorArtisans.length === 0) {
        alert('Нет мастеров с опытом менее 10 лет');
        return;
      }
      
      const names = juniorArtisans.map(a => a.name).join(', ');
      if (!confirm(`Удалить мастеров с опытом < 10 лет:\n${names}`)) {
        return;
      }
      
      this.artisans = this.artisans.filter(artisan => artisan.experience >= 10);
      
      juniorArtisans.forEach(artisan => {
        this.recordObjectRemoval('Мастер', `${artisan.name} (опыт: ${artisan.experience} лет)`, 'experience');
      });
      
      this.updateObjectStats();
    },
    
    // Удаление завершенных заказов
    removeCompletedOrders: function() {
      const completedOrders = this.currentOrders.filter(order => order.status === 'Завершен');
      
      if (completedOrders.length === 0) {
        alert('Нет завершенных заказов');
        return;
      }
      
      if (!confirm(`Удалить завершенные заказы (${completedOrders.length} шт.)?`)) {
        return;
      }
      
      this.currentOrders = this.currentOrders.filter(order => order.status !== 'Завершен');
      
      completedOrders.forEach(order => {
        this.recordObjectRemoval('Заказ', `#${order.id} - ${order.bagModel}`, 'completed');
      });
      
      this.updateObjectStats();
    },
    
    // Восстановление последнего удаления
    restoreLastRemoval: function() {
      if (this.objectRemovalHistory.length === 0) {
        alert('Нет операций для восстановления');
        return;
      }
      
      const lastRemoval = this.objectRemovalHistory[0];
      alert(`Последнее удаление: ${lastRemoval.type} - "${lastRemoval.name}"\n\nВосстановление из истории еще не реализовано.`);
    },
    
    // Добавление новых объектов
    addNewClient: function() {
      if (!this.newClient.name.trim()) {
        alert('Введите имя клиента');
        return;
      }
      
      const newId = this.vipClients.length > 0 
        ? Math.max(...this.vipClients.map(c => c.id)) + 1 
        : 1;
      
      const newClient = {
        id: newId,
        name: this.newClient.name.trim(),
        email: this.newClient.email.trim(),
        phone: this.newClient.phone.trim(),
        status: this.newClient.status,
        totalSpent: 0,
        joinDate: new Date().toISOString().split('T')[0],
        favoriteModel: this.newClient.favoriteModel
      };
      
      this.vipClients.push(newClient);
      
      // Сброс формы
      this.newClient = {
        name: '',
        email: '',
        phone: '',
        status: 'Silver',
        favoriteModel: 'Birkin 25'
      };
      
      this.updateObjectStats();
    },
    
    addNewArtisan: function() {
      if (!this.newArtisan.name.trim()) {
        alert('Введите имя мастера');
        return;
      }
      
      const newId = this.artisans.length > 0 
        ? Math.max(...this.artisans.map(a => a.id)) + 1 
        : 101;
      
      const newArtisan = {
        id: newId,
        name: this.newArtisan.name.trim(),
        specialty: this.newArtisan.specialty,
        experience: parseInt(this.newArtisan.experience) || 5,
        status: this.newArtisan.status,
        hourlyRate: parseInt(this.newArtisan.hourlyRate) || 80,
        completedOrders: 0
      };
      
      this.artisans.push(newArtisan);
      
      this.newArtisan = {
        name: '',
        specialty: 'Кожаные изделия',
        experience: 5,
        status: 'Младший мастер',
        hourlyRate: 80
      };
      
      this.updateObjectStats();
    },
    
    addNewOrder: function() {
      if (!this.newOrder.clientName.trim() || !this.newOrder.bagModel.trim()) {
        alert('Заполните обязательные поля');
        return;
      }
      
      const newId = this.currentOrders.length > 0 
        ? Math.max(...this.currentOrders.map(o => o.id)) + 1 
        : 1001;
      
      const newOrder = {
        id: newId,
        clientName: this.newOrder.clientName.trim(),
        bagModel: this.newOrder.bagModel.trim(),
        material: this.newOrder.material,
        orderDate: new Date().toISOString().split('T')[0],
        status: this.newOrder.status,
        estimatedCompletion: this.calculateCompletionDate(),
        price: this.calculatePrice(this.newOrder.material, this.newOrder.bagModel)
      };
      
      this.currentOrders.push(newOrder);
      
      this.newOrder = {
        clientName: '',
        bagModel: '',
        material: 'Кожа Togo',
        status: 'В ожидании'
      };
      
      this.updateObjectStats();
    },
    
    addNewBoutique: function() {
      if (!this.newBoutique.city.trim() || !this.newBoutique.address.trim()) {
        alert('Заполните город и адрес');
        return;
      }
      
      const newId = this.boutiques.length > 0 
        ? Math.max(...this.boutiques.map(b => b.id)) + 1 
        : 201;
      
      const newBoutique = {
        id: newId,
        city: this.newBoutique.city.trim(),
        address: this.newBoutique.address.trim(),
        manager: this.newBoutique.manager.trim(),
        openingYear: parseInt(this.newBoutique.openingYear) || new Date().getFullYear(),
        size: this.newBoutique.size,
        monthlyRevenue: this.calculateRevenue(this.newBoutique.size)
      };
      
      this.boutiques.push(newBoutique);
      
      this.newBoutique = {
        city: '',
        address: '',
        manager: '',
        openingYear: new Date().getFullYear(),
        size: 'Малый'
      };
      
      this.updateObjectStats();
    },
    
    // Вспомогательные методы
    calculateCompletionDate: function() {
      const today = new Date();
      const monthsToAdd = 6; // Стандартное время изготовления
      today.setMonth(today.getMonth() + monthsToAdd);
      return today.toISOString().split('T')[0];
    },
    
    calculatePrice: function(material, model) {
      let basePrice = 15000;
      
      if (model.includes('Birkin 25')) basePrice = 12000;
      if (model.includes('Birkin 30')) basePrice = 15000;
      if (model.includes('Birkin 35')) basePrice = 18000;
      if (model.includes('Birkin 40')) basePrice = 22000;
      if (model.includes('Kelly')) basePrice = 13000;
      if (model.includes('Constance')) basePrice = 10000;
      
      if (material.includes('Экзотическая')) basePrice *= 2;
      if (material.includes('Crocodile')) basePrice *= 3;
      if (material.includes('Ostrich')) basePrice *= 2.5;
      
      return basePrice;
    },
    
    calculateRevenue: function(size) {
      const revenues = {
        'Флагманский': 5000000,
        'Крупный': 3500000,
        'Средний': 2800000,
        'Малый': 1500000
      };
      return revenues[size] || 1000000;
    },
    
    recordObjectRemoval: function(type, name, method) {
      const timestamp = new Date().toLocaleTimeString();
      this.objectRemovalHistory.unshift({
        type: type,
        name: name,
        method: method,
        time: timestamp
      });
      
      if (this.objectRemovalHistory.length > 20) {
        this.objectRemovalHistory = this.objectRemovalHistory.slice(0, 20);
      }
      
      this.objectStats.totalRemoved++;
    },
    
    updateObjectStats: function() {
      this.objectStats.totalClients = this.vipClients.length;
      this.objectStats.totalArtisans = this.artisans.length;
      this.objectStats.totalOrders = this.currentOrders.length;
      this.objectStats.totalBoutiques = this.boutiques.length;
    },
    
    // Выбор/отмена выбора для массового удаления
    toggleClientSelection: function(id) {
      const index = this.selectedClients.indexOf(id);
      if (index === -1) {
        this.selectedClients.push(id);
      } else {
        this.selectedClients.splice(index, 1);
      }
    },
    
    toggleArtisanSelection: function(id) {
      const index = this.selectedArtisans.indexOf(id);
      if (index === -1) {
        this.selectedArtisans.push(id);
      } else {
        this.selectedArtisans.splice(index, 1);
      }
    },
    
    toggleOrderSelection: function(id) {
      const index = this.selectedOrders.indexOf(id);
      if (index === -1) {
        this.selectedOrders.push(id);
      } else {
        this.selectedOrders.splice(index, 1);
      }
    },
    
    toggleBoutiqueSelection: function(id) {
      const index = this.selectedBoutiques.indexOf(id);
      if (index === -1) {
        this.selectedBoutiques.push(id);
      } else {
        this.selectedBoutiques.splice(index, 1);
      }
    },
    
    // Выбор всех/отмена всех
    selectAllClients: function() {
      if (this.selectedClients.length === this.vipClients.length) {
        this.selectedClients = [];
      } else {
        this.selectedClients = this.vipClients.map(client => client.id);
      }
    },
    
    selectAllArtisans: function() {
      if (this.selectedArtisans.length === this.artisans.length) {
        this.selectedArtisans = [];
      } else {
        this.selectedArtisans = this.artisans.map(artisan => artisan.id);
      }
    },
    
    // Сортировка
    sortClients: function(by) {
      if (this.sortBy === by) {
        this.sortOrder = this.sortOrder === 'asc' ? 'desc' : 'asc';
      } else {
        this.sortBy = by;
        this.sortOrder = 'asc';
      }
      
      this.vipClients.sort((a, b) => {
        let aValue = a[by];
        let bValue = b[by];
        
        if (by === 'totalSpent') {
          aValue = parseInt(aValue);
          bValue = parseInt(bValue);
        }
        
        if (this.sortOrder === 'asc') {
          return aValue > bValue ? 1 : -1;
        } else {
          return aValue < bValue ? 1 : -1;
        }
      });
    },
    
    // Поиск
    filteredClients: function() {
      let filtered = this.vipClients;
      
      // Поиск по имени или email
      if (this.searchQuery) {
        const query = this.searchQuery.toLowerCase();
        filtered = filtered.filter(client => 
          client.name.toLowerCase().includes(query) ||
          client.email.toLowerCase().includes(query) ||
          client.favoriteModel.toLowerCase().includes(query)
        );
      }
      
      // Фильтрация по статусу
      if (this.selectedStatus !== 'all') {
        filtered = filtered.filter(client => client.status === this.selectedStatus);
      }
      
      return filtered;
    },
    
    // Сброс всех данных
    resetObjectData: function() {
      if (confirm('Восстановить исходные данные? Все изменения будут потеряны.')) {
        // Восстанавливаем исходные массивы
        this.vipClients = [
          {
            id: 1,
            name: 'Анна Иванова',
            email: 'anna@example.com',
            phone: '+7 (123) 456-7890',
            status: 'Platinum',
            totalSpent: 250000,
            joinDate: '2018-05-15',
            favoriteModel: 'Birkin 30'
          },
          {
            id: 2,
            name: 'Мария Петрова',
            email: 'maria@example.com',
            phone: '+7 (234) 567-8901',
            status: 'Gold',
            totalSpent: 150000,
            joinDate: '2019-08-22',
            favoriteModel: 'Kelly 25'
          },
          {
            id: 3,
            name: 'Елена Сидорова',
            email: 'elena@example.com',
            phone: '+7 (345) 678-9012',
            status: 'Silver',
            totalSpent: 80000,
            joinDate: '2020-02-10',
            favoriteModel: 'Constance 18'
          },
          {
            id: 4,
            name: 'Ольга Кузнецова',
            email: 'olga@example.com',
            phone: '+7 (456) 789-0123',
            status: 'Platinum',
            totalSpent: 300000,
            joinDate: '2017-11-30',
            favoriteModel: 'Birkin 35'
          },
          {
            id: 5,
            name: 'Татьяна Смирнова',
            email: 'tatiana@example.com',
            phone: '+7 (567) 890-1234',
            status: 'Gold',
            totalSpent: 120000,
            joinDate: '2021-01-15',
            favoriteModel: 'Birkin 25'
          }
        ];
        
        this.artisans = [
          {
            id: 101,
            name: 'Жан-Пьер Леброн',
            specialty: 'Кожаные изделия',
            experience: 25,
            status: 'Старший мастер',
            hourlyRate: 150,
            completedOrders: 420
          },
          {
            id: 102,
            name: 'Пьер Дюпон',
            specialty: 'Экзотическая кожа',
            experience: 18,
            status: 'Ведущий мастер',
            hourlyRate: 180,
            completedOrders: 315
          },
          {
            id: 103,
            name: 'Люк Мартен',
            specialty: 'Фурнитура и замки',
            experience: 12,
            status: 'Мастер',
            hourlyRate: 120,
            completedOrders: 210
          },
          {
            id: 104,
            name: 'Софи Бернар',
            specialty: 'Шелковая подкладка',
            experience: 8,
            status: 'Младший мастер',
            hourlyRate: 90,
            completedOrders: 125
          }
        ];
        
        this.currentOrders = [
          {
            id: 1001,
            clientName: 'Анна Иванова',
            bagModel: 'Birkin 30 Gold',
            material: 'Кожа Togo',
            orderDate: '2024-01-15',
            status: 'В производстве',
            estimatedCompletion: '2024-07-15',
            price: 25000
          },
          {
            id: 1002,
            clientName: 'Мария Петрова',
            bagModel: 'Kelly 25 Noir',
            material: 'Экзотическая кожа',
            orderDate: '2024-02-10',
            status: 'В ожидании',
            estimatedCompletion: '2024-09-10',
            price: 35000
          },
          {
            id: 1003,
            clientName: 'Елена Сидорова',
            bagModel: 'Constance 18 Rouge',
            material: 'Кожа Epsom',
            orderDate: '2024-03-05',
            status: 'Проектирование',
            estimatedCompletion: '2024-08-05',
            price: 18000
          },
          {
            id: 1004,
            clientName: 'Ольга Кузнецова',
            bagModel: 'Birkin 35 Blue',
            material: 'Кожа Clemence',
            orderDate: '2024-01-30',
            status: 'Завершен',
            estimatedCompletion: '2024-06-30',
            price: 28000
          }
        ];
        
        this.boutiques = [
          {
            id: 201,
            city: 'Париж',
            address: '24 Rue du Faubourg Saint-Honoré',
            manager: 'Изабель Марсо',
            openingYear: 1837,
            size: 'Флагманский',
            monthlyRevenue: 5000000
          },
          {
            id: 202,
            city: 'Нью-Йорк',
            address: '691 Madison Avenue',
            manager: 'Роберт Смит',
            openingYear: 1978,
            size: 'Крупный',
            monthlyRevenue: 3500000
          },
          {
            id: 203,
            city: 'Токио',
            address: '5-4-30 Minami-Aoyama',
            manager: 'Юки Танака',
            openingYear: 1985,
            size: 'Средний',
            monthlyRevenue: 2800000
          },
          {
            id: 204,
            city: 'Москва',
            address: 'ул. Тверская, 10',
            manager: 'Алексей Волков',
            openingYear: 2005,
            size: 'Малый',
            monthlyRevenue: 1500000
          }
        ];
        
        // Сброс выбранных элементов
        this.selectedClients = [];
        this.selectedArtisans = [];
        this.selectedOrders = [];
        this.selectedBoutiques = [];
        
        // Сброс форм
        this.newClient = {
          name: '',
          email: '',
          phone: '',
          status: 'Silver',
          favoriteModel: 'Birkin 25'
        };
        
        this.updateObjectStats();
      }
    }
  },
  computed: {
    // ... существующие computed свойства ...
    
    // Новые computed свойства для объектов
    filteredClientsComputed: function() {
      return this.filteredClients();
    },
    
    selectedClientsCount: function() {
      return this.selectedClients.length;
    },
    
    selectedArtisansCount: function() {
      return this.selectedArtisans.length;
    },
    
    selectedOrdersCount: function() {
      return this.selectedOrders.length;
    },
    
    selectedBoutiquesCount: function() {
      return this.selectedBoutiques.length;
    },
    
    allClientsSelected: function() {
      return this.selectedClients.length === this.vipClients.length && this.vipClients.length > 0;
    },
    
    allArtisansSelected: function() {
      return this.selectedArtisans.length === this.artisans.length && this.artisans.length > 0;
    },
    
    // Статистика по статусам
    clientsByStatus: function() {
      const groups = {};
      this.vipClients.forEach(client => {
        if (!groups[client.status]) {
          groups[client.status] = 0;
        }
        groups[client.status]++;
      });
      return groups;
    },
    
    ordersByStatus: function() {
      const groups = {};
      this.currentOrders.forEach(order => {
        if (!groups[order.status]) {
          groups[order.status] = 0;
        }
        groups[order.status]++;
      });
      return groups;
    },
    
    // Общая сумма заказов
    totalOrdersValue: function() {
      return this.currentOrders.reduce((total, order) => total + order.price, 0);
    },
    
    // Общий доход от клиентов
    totalClientsValue: function() {
      return this.vipClients.reduce((total, client) => total + client.totalSpent, 0);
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
    
    <div class="removal-section">
      <!-- ... -->
    </div>
    
    <!-- НОВАЯ СЕКЦИЯ: УДАЛЕНИЕ ОБЪЕКТОВ ИЗ МАССИВОВ -->
    <div class="objects-removal-section">
      <h2>Удаление объектов из массивов в Vue</h2>
      <p class="section-description">
        Управление сложными объектами: клиенты, мастера, заказы и бутики Hermès.
      </p>
      
      <!-- Статистика -->
      <div class="objects-stats">
        <h3>Статистика системы Hermès</h3>
        <div class="stats-grid">
          <div class="stat-card">
            <div class="stat-value">{{ objectStats.totalClients }}</div>
            <div class="stat-label">VIP-клиентов</div>
          </div>
          <div class="stat-card">
            <div class="stat-value">{{ objectStats.totalArtisans }}</div>
            <div class="stat-label">Мастеров</div>
          </div>
          <div class="stat-card">
            <div class="stat-value">{{ objectStats.totalOrders }}</div>
            <div class="stat-label">Текущих заказов</div>
          </div>
          <div class="stat-card">
            <div class="stat-value">{{ objectStats.totalBoutiques }}</div>
            <div class="stat-label">Бутиков</div>
          </div>
          <div class="stat-card">
            <div class="stat-value">${{ totalClientsValue.toLocaleString() }}</div>
            <div class="stat-label">Общий объем продаж</div>
          </div>
          <div class="stat-card">
            <div class="stat-value">${{ totalOrdersValue.toLocaleString() }}</div>
            <div class="stat-label">Стоимость текущих заказов</div>
          </div>
        </div>
      </div>
      
      <!-- Задание 1: Таблица клиентов -->
      <div class="objects-task">
        <h3>Задание 1: Управление VIP-клиентами Hermès</h3>
        
        <div class="task-description">
          <p>Таблица VIP-клиентов с возможностью удаления отдельных записей и массового удаления.</p>
          <p>Каждый клиент представлен объектом с полями: id, name, email, phone, status, totalSpent.</p>
        </div>
        
        <!-- Форма добавления нового клиента -->
        <div class="add-form">
          <h4>Добавить нового клиента</h4>
          <div class="form-grid">
            <div class="form-group">
              <input 
                type="text" 
                v-model="newClient.name"
                placeholder="Имя клиента"
                class="form-input"
              >
            </div>
            <div class="form-group">
              <input 
                type="email" 
                v-model="newClient.email"
                placeholder="Email"
                class="form-input"
              >
            </div>
            <div class="form-group">
              <input 
                type="text" 
                v-model="newClient.phone"
                placeholder="Телефон"
                class="form-input"
              >
            </div>
            <div class="form-group">
              <select v-model="newClient.status" class="form-select">
                <option value="Silver">Silver</option>
                <option value="Gold">Gold</option>
                <option value="Platinum">Platinum</option>
              </select>
            </div>
            <div class="form-group">
              <select v-model="newClient.favoriteModel" class="form-select">
                <option value="Birkin 25">Birkin 25</option>
                <option value="Birkin 30">Birkin 30</option>
                <option value="Birkin 35">Birkin 35</option>
                <option value="Kelly 25">Kelly 25</option>
                <option value="Constance 18">Constance 18</option>
              </select>
            </div>
            <div class="form-group">
              <button @click="addNewClient" class="form-add-btn">
                Добавить клиента
              </button>
            </div>
          </div>
        </div>
        
        <!-- Панель управления -->
        <div class="control-panel">
          <div class="search-filter">
            <input 
              type="text" 
              v-model="searchQuery"
              placeholder="Поиск клиентов..."
              class="search-input"
            >
            <select v-model="selectedStatus" class="filter-select">
              <option value="all">Все статусы</option>
              <option value="Silver">Silver</option>
              <option value="Gold">Gold</option>
              <option value="Platinum">Platinum</option>
            </select>
          </div>
          
          <div class="bulk-actions">
            <button 
              @click="selectAllClients"
              class="select-all-btn"
            >
              {{ allClientsSelected ? 'Отменить все' : 'Выбрать все' }}
            </button>
            <button 
              @click="removeSelectedClients"
              :disabled="selectedClientsCount === 0"
              class="bulk-remove-btn"
            >
              Удалить выбранных ({{ selectedClientsCount }})
            </button>
            <div class="status-removal">
              <span>Удалить по статусу:</span>
              <button @click="removeByStatus('Silver')" class="status-btn silver">Silver</button>
              <button @click="removeByStatus('Gold')" class="status-btn gold">Gold</button>
              <button @click="removeByStatus('Platinum')" class="status-btn platinum">Platinum</button>
            </div>
          </div>
        </div>
        
        <!-- Таблица клиентов -->
        <div class="table-container">
          <table class="objects-table">
            <thead>
              <tr>
                <th width="50">
                  <input 
                    type="checkbox" 
                    :checked="allClientsSelected"
                    @change="selectAllClients"
                  >
                </th>
                <th @click="sortClients('name')" class="sortable">
                  Имя клиента 
                  <span v-if="sortBy === 'name'">{{ sortOrder === 'asc' ? '↑' : '↓' }}</span>
                </th>
                <th>Email</th>
                <th>Телефон</th>
                <th @click="sortClients('status')" class="sortable">
                  Статус
                  <span v-if="sortBy === 'status'">{{ sortOrder === 'asc' ? '↑' : '↓' }}</span>
                </th>
                <th @click="sortClients('totalSpent')" class="sortable">
                  Потрачено, $
                  <span v-if="sortBy === 'totalSpent'">{{ sortOrder === 'asc' ? '↑' : '↓' }}</span>
                </th>
                <th>Любимая модель</th>
                <th>Дата регистрации</th>
                <th width="100">Действия</th>
              </tr>
            </thead>
            <tbody>
              <tr 
                v-for="client in filteredClientsComputed" 
                :key="client.id"
                :class="client.status.toLowerCase()"
              >
                <td>
                  <input 
                    type="checkbox" 
                    :checked="selectedClients.includes(client.id)"
                    @change="toggleClientSelection(client.id)"
                  >
                </td>
                <td>{{ client.name }}</td>
                <td>{{ client.email }}</td>
                <td>{{ client.phone }}</td>
                <td>
                  <span class="status-badge" :class="client.status.toLowerCase()">
                    {{ client.status }}
                  </span>
                </td>
                <td>${{ client.totalSpent.toLocaleString() }}</td>
                <td>{{ client.favoriteModel }}</td>
                <td>{{ client.joinDate }}</td>
                <td>
                  <button 
                    @click="removeClient(client.id)"
                    class="table-remove-btn"
                    title="Удалить клиента"
                  >
                    Удалить
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
          
          <div v-if="filteredClientsComputed.length === 0" class="empty-table">
            <p>Клиенты не найдены</p>
          </div>
        </div>
        
        <div class="explanation">
          <h4>Как это работает:</h4>
          <p>Метод <code>removeClient(id)</code> использует <code>filter()</code> для создания нового массива без удаленного объекта.</p>
          <p>Синтаксис: <code>this.vipClients = this.vipClients.filter(client => client.id !== id)</code></p>
          <p>Vue реактивно обновляет таблицу при изменении массива объектов.</p>
        </div>
      </div>
      
      <!-- Задание 2: Таблица мастеров -->
      <div class="objects-task">
        <h3>Задание 2: Управление мастерами Hermès</h3>
        
        <div class="task-description">
          <p>Таблица мастеров с разными способами удаления: по одному, массово, по условию (опыт).</p>
        </div>
        
        <!-- Форма добавления мастера -->
        <div class="add-form">
          <h4>Добавить нового мастера</h4>
          <div class="form-grid">
            <div class="form-group">
              <input 
                type="text" 
                v-model="newArtisan.name"
                placeholder="Имя мастера"
                class="form-input"
              >
            </div>
            <div class="form-group">
              <select v-model="newArtisan.specialty" class="form-select">
                <option value="Кожаные изделия">Кожаные изделия</option>
                <option value="Экзотическая кожа">Экзотическая кожа</option>
                <option value="Фурнитура и замки">Фурнитура и замки</option>
                <option value="Шелковая подкладка">Шелковая подкладка</option>
              </select>
            </div>
            <div class="form-group">
              <input 
                type="number" 
                v-model="newArtisan.experience"
                placeholder="Опыт (лет)"
                min="0"
                class="form-input"
              >
            </div>
            <div class="form-group">
              <select v-model="newArtisan.status" class="form-select">
                <option value="Младший мастер">Младший мастер</option>
                <option value="Мастер">Мастер</option>
                <option value="Ведущий мастер">Ведущий мастер</option>
                <option value="Старший мастер">Старший мастер</option>
              </select>
            </div>
            <div class="form-group">
              <button @click="addNewArtisan" class="form-add-btn">
                Добавить мастера
              </button>
            </div>
          </div>
        </div>
        
        <!-- Управление мастерами -->
        <div class="control-panel">
          <div class="bulk-actions">
            <button 
              @click="selectAllArtisans"
              class="select-all-btn"
            >
              {{ allArtisansSelected ? 'Отменить все' : 'Выбрать всех' }}
            </button>
            <button 
              @click="removeSelectedArtisans"
              :disabled="selectedArtisansCount === 0"
              class="bulk-remove-btn"
            >
              Удалить выбранных ({{ selectedArtisansCount }})
            </button>
            <button 
              @click="removeJuniorArtisans"
              class="conditional-remove-btn"
            >
              Удалить мастеров с опытом &lt; 10 лет
            </button>
          </div>
        </div>
        
        <!-- Таблица мастеров -->
        <div class="table-container">
          <table class="objects-table">
            <thead>
              <tr>
                <th width="50">
                  <input 
                    type="checkbox" 
                    :checked="allArtisansSelected"
                    @change="selectAllArtisans"
                  >
                </th>
                <th>Имя мастера</th>
                <th>Специализация</th>
                <th>Опыт (лет)</th>
                <th>Статус</th>
                <th>Ставка ($/час)</th>
                <th>Завершено заказов</th>
                <th width="100">Действия</th>
              </tr>
            </thead>
            <tbody>
              <tr 
                v-for="artisan in artisans" 
                :key="artisan.id"
                :class="{ 'junior': artisan.experience < 10 }"
              >
                <td>
                  <input 
                    type="checkbox" 
                    :checked="selectedArtisans.includes(artisan.id)"
                    @change="toggleArtisanSelection(artisan.id)"
                  >
                </td>
                <td>{{ artisan.name }}</td>
                <td>{{ artisan.specialty }}</td>
                <td>{{ artisan.experience }}</td>
                <td>
                  <span class="status-badge artisan-status">
                    {{ artisan.status }}
                  </span>
                </td>
                <td>${{ artisan.hourlyRate }}</td>
                <td>{{ artisan.completedOrders }}</td>
                <td>
                  <button 
                    @click="removeArtisan(artisan.id)"
                    class="table-remove-btn"
                    title="Удалить мастера"
                  >
                    Удалить
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        
        <div class="explanation">
          <h4>Как это работает:</h4>
          <p>Метод <code>removeArtisan(id)</code> использует <code>findIndex()</code> для поиска индекса, затем <code>splice()</code> для удаления.</p>
          <p>Синтаксис: <code>const index = this.artisans.findIndex(artisan => artisan.id === id)</code></p>
          <p>Затем: <code>this.artisans.splice(index, 1)</code></p>
        </div>
      </div>
      
      <!-- Задание 3: Таблица заказов -->
      <div class="objects-task">
        <h3>Задание 3: Управление текущими заказами</h3>
        
        <div class="task-description">
          <p>Таблица заказов с возможностью удаления отдельных заказов и массового удаления завершенных.</p>
        </div>
        
        <!-- Форма добавления заказа -->
        <div class="add-form">
          <h4>Добавить новый заказ</h4>
          <div class="form-grid">
            <div class="form-group">
              <input 
                type="text" 
                v-model="newOrder.clientName"
                placeholder="Имя клиента"
                class="form-input"
              >
            </div>
            <div class="form-group">
              <input 
                type="text" 
                v-model="newOrder.bagModel"
                placeholder="Модель сумки"
                class="form-input"
              >
            </div>
            <div class="form-group">
              <select v-model="newOrder.material" class="form-select">
                <option value="Кожа Togo">Кожа Togo</option>
                <option value="Кожа Clemence">Кожа Clemence</option>
                <option value="Кожа Epsom">Кожа Epsom</option>
                <option value="Экзотическая кожа">Экзотическая кожа</option>
              </select>
            </div>
            <div class="form-group">
              <select v-model="newOrder.status" class="form-select">
                <option value="В ожидании">В ожидании</option>
                <option value="Проектирование">Проектирование</option>
                <option value="В производстве">В производстве</option>
                <option value="Завершен">Завершен</option>
              </select>
            </div>
            <div class="form-group">
              <button @click="addNewOrder" class="form-add-btn">
                Добавить заказ
              </button>
            </div>
          </div>
        </div>
        
        <!-- Управление заказами -->
        <div class="control-panel">
          <div class="bulk-actions">
            <button 
              @click="removeCompletedOrders"
              class="conditional-remove-btn"
            >
              Удалить все завершенные заказы
            </button>
          </div>
        </div>
        
        <!-- Таблица заказов -->
        <div class="table-container">
          <table class="objects-table">
            <thead>
              <tr>
                <th width="50">
                  <input 
                    type="checkbox" 
                    :checked="selectedOrders.length === currentOrders.length && currentOrders.length > 0"
                    @change="selectedOrders.length === currentOrders.length ? selectedOrders = [] : selectedOrders = currentOrders.map(o => o.id)"
                  >
                </th>
                <th>ID заказа</th>
                <th>Клиент</th>
                <th>Модель сумки</th>
                <th>Материал</th>
                <th>Дата заказа</th>
                <th>Статус</th>
                <th>Дата завершения</th>
                <th>Цена, $</th>
                <th width="100">Действия</th>
              </tr>
            </thead>
            <tbody>
              <tr 
                v-for="order in currentOrders" 
                :key="order.id"
                :class="{
                  'completed': order.status === 'Завершен',
                  'in-progress': order.status === 'В производстве'
                }"
              >
                <td>
                  <input 
                    type="checkbox" 
                    :checked="selectedOrders.includes(order.id)"
                    @change="toggleOrderSelection(order.id)"
                  >
                </td>
                <td>#{{ order.id }}</td>
                <td>{{ order.clientName }}</td>
                <td>{{ order.bagModel }}</td>
                <td>{{ order.material }}</td>
                <td>{{ order.orderDate }}</td>
                <td>
                  <span class="status-badge" :class="order.status.toLowerCase().replace(' ', '-')">
                    {{ order.status }}
                  </span>
                </td>
                <td>{{ order.estimatedCompletion }}</td>
                <td>${{ order.price.toLocaleString() }}</td>
                <td>
                  <button 
                    @click="removeOrder(order.id)"
                    class="table-remove-btn"
                    title="Отменить заказ"
                  >
                    Отменить
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        
        <div class="explanation">
          <h4>Как это работает:</h4>
          <p>Метод <code>removeOrder(id)</code> использует цикл <code>for</code> для поиска и <code>splice()</code> для удаления.</p>
          <p>Это альтернативный подход к <code>findIndex() + splice()</code>.</p>
        </div>
      </div>
      
      <!-- Задание 4: Таблица бутиков -->
      <div class="objects-task">
        <h3>Задание 4: Управление бутиками Hermès</h3>
        
        <div class="task-description">
          <p>Таблица бутиков с возможностью удаления по одному.</p>
        </div>
        
        <!-- Форма добавления бутика -->
        <div class="add-form">
          <h4>Добавить новый бутик</h4>
          <div class="form-grid">
            <div class="form-group">
              <input 
                type="text" 
                v-model="newBoutique.city"
                placeholder="Город"
                class="form-input"
              >
            </div>
            <div class="form-group">
              <input 
                type="text" 
                v-model="newBoutique.address"
                placeholder="Адрес"
                class="form-input"
              >
            </div>
            <div class="form-group">
              <input 
                type="text" 
                v-model="newBoutique.manager"
                placeholder="Менеджер"
                class="form-input"
              >
            </div>
            <div class="form-group">
              <select v-model="newBoutique.size" class="form-select">
                <option value="Малый">Малый</option>
                <option value="Средний">Средний</option>
                <option value="Крупный">Крупный</option>
                <option value="Флагманский">Флагманский</option>
              </select>
            </div>
            <div class="form-group">
              <button @click="addNewBoutique" class="form-add-btn">
                Добавить бутик
              </button>
            </div>
          </div>
        </div>
        
        <!-- Таблица бутиков -->
        <div class="table-container">
          <table class="objects-table">
            <thead>
              <tr>
                <th width="50">
                  <input 
                    type="checkbox" 
                    :checked="selectedBoutiques.length === boutiques.length && boutiques.length > 0"
                    @change="selectedBoutiques.length === boutiques.length ? selectedBoutiques = [] : selectedBoutiques = boutiques.map(b => b.id)"
                  >
                </th>
                <th>Город</th>
                <th>Адрес</th>
                <th>Менеджер</th>
                <th>Год открытия</th>
                <th>Размер</th>
                <th>Месячный доход, $</th>
                <th width="100">Действия</th>
              </tr>
            </thead>
            <tbody>
              <tr 
                v-for="boutique in boutiques" 
                :key="boutique.id"
                :class="boutique.size.toLowerCase()"
              >
                <td>
                  <input 
                    type="checkbox" 
                    :checked="selectedBoutiques.includes(boutique.id)"
                    @change="toggleBoutiqueSelection(boutique.id)"
                  >
                </td>
                <td>{{ boutique.city }}</td>
                <td>{{ boutique.address }}</td>
                <td>{{ boutique.manager }}</td>
                <td>{{ boutique.openingYear }}</td>
                <td>
                  <span class="size-badge" :class="boutique.size.toLowerCase()">
                    {{ boutique.size }}
                  </span>
                </td>
                <td>${{ boutique.monthlyRevenue.toLocaleString() }}</td>
                <td>
                  <button 
                    @click="removeBoutique(boutique.id)"
                    class="table-remove-btn"
                    title="Закрыть бутик"
                  >
                    Закрыть
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        
        <div class="explanation">
          <h4>Как это работает:</h4>
          <p>Метод <code>removeBoutique(id)</code> использует <code>filter()</code> для удаления объекта по ID.</p>
          <p>Разные подходы к удалению демонстрируют гибкость работы с массивами объектов в Vue.</p>
        </div>
      </div>
      
      <!-- История удалений объектов -->
      <div class="objects-history">
        <h3>История удалений объектов</h3>
        <div class="history-controls">
          <button @click="restoreLastRemoval" class="restore-btn">
            Восстановить последнее удаление
          </button>
          <button @click="resetObjectData" class="reset-btn">
            Восстановить исходные данные
          </button>
        </div>
        
        <div v-if="objectRemovalHistory.length > 0" class="history-table">
          <table>
            <thead>
              <tr>
                <th>Время</th>
                <th>Тип объекта</th>
                <th>Название</th>
                <th>Способ удаления</th>
              </tr>
            </thead>
            <tbody>
              <tr 
                v-for="(record, index) in objectRemovalHistory" 
                :key="index"
                :class="record.method"
              >
                <td>{{ record.time }}</td>
                <td>
                  <span class="type-badge">{{ record.type }}</span>
                </td>
                <td>{{ record.name }}</td>
                <td>
                  <span class="method-badge" :class="record.method">
                    {{ 
                      record.method === 'single' ? 'Одиночное' :
                      record.method === 'bulk' ? 'Массовое' :
                      record.method === 'status' ? 'По статусу' :
                      record.method === 'experience' ? 'По опыту' :
                      record.method === 'completed' ? 'Завершенные' :
                      record.method
                    }}
                  </span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <div v-else class="empty-history">
          <p>История удалений объектов пуста</p>
        </div>
      </div>
      
      <!-- Сравнение методов удаления -->
      <div class="methods-comparison">
        <h3>Сравнение методов удаления объектов из массива</h3>
        <div class="comparison-grid">
          <div class="method-card">
            <h4>Метод filter()</h4>
            <p><strong>Синтаксис:</strong></p>
            <code>array = array.filter(item => item.id !== id)</code>
            <p><strong>Плюсы:</strong> Простой, иммутабельный, читаемый</p>
            <p><strong>Минусы:</strong> Создает новый массив</p>
          </div>
          
          <div class="method-card">
            <h4>Метод findIndex() + splice()</h4>
            <p><strong>Синтаксис:</strong></p>
            <code>const index = array.findIndex(item => item.id === id);<br>array.splice(index, 1)</code>
            <p><strong>Плюсы:</strong> Изменяет исходный массив, эффективно</p>
            <p><strong>Минусы:</strong> Двухэтапный процесс</p>
          </div>
          
          <div class="method-card">
            <h4>Цикл for + splice()</h4>
            <p><strong>Синтаксис:</strong></p>
            <code>for (let i = 0; i < array.length; i++) {<br>  if (array[i].id === id) {<br>    array.splice(i, 1);<br>    break;<br>  }<br>}</code>
            <p><strong>Плюсы:</strong> Полный контроль, можно прервать</p>
            <p><strong>Минусы:</strong> Более сложный код</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style>
/* Стили для новой секции удаления объектов */
.objects-removal-section {
  margin-top: 40px;
  padding: 25px;
  background-color: #fffefb;
  border-radius: 12px;
  border: 1px solid #e8d4b2;
  border-left: 4px solid #9c27b0;
}

.objects-removal-section h2 {
  color: #9c27b0;
}

.section-description {
  text-align: center;
  font-style: italic;
  color: #5d4037;
  margin-bottom: 30px;
  padding: 15px !important;
  background-color: #f3e5f5 !important;
  border-left: 4px solid #9c27b0 !important;
}

/* Статистика */
.objects-stats {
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
  transition: all 0.3s;
}

.stat-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
}

.stat-value {
  font-size: 28px;
  font-weight: bold;
  color: #9c27b0;
  margin-bottom: 10px;
}

.stat-label {
  font-size: 14px;
  color: #8b7355;
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* Задания с объектами */
.objects-task {
  margin: 40px 0;
  padding: 30px;
  background-color: #f9f7f3;
  border-radius: 10px;
  border-left: 4px solid #8b7355;
}

.objects-task h3 {
  color: #9c27b0;
  margin-top: 0;
  margin-bottom: 25px;
}

.task-description {
  margin-bottom: 25px;
  padding: 20px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
}

.task-description p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  color: #5d4037 !important;
}

/* Формы добавления */
.add-form {
  margin: 25px 0;
  padding: 25px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
}

.add-form h4 {
  margin-top: 0;
  margin-bottom: 20px;
  color: #8b7355;
}

.form-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 15px;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-input, .form-select {
  padding: 12px 15px;
  border: 2px solid #d4c5a8;
  border-radius: 6px;
  font-size: 14px;
  background-color: white;
  color: #5d4037;
}

.form-input:focus, .form-select:focus {
  outline: none;
  border-color: #9c27b0;
}

.form-add-btn {
  background-color: #9c27b0;
  color: white;
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 500;
  transition: all 0.3s;
  margin-top: 20px;
}

.form-add-btn:hover {
  background-color: #7b1fa2;
  transform: translateY(-2px);
}

/* Панель управления */
.control-panel {
  margin: 25px 0;
  padding: 25px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
}

.search-filter {
  display: flex;
  gap: 15px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.search-input {
  flex-grow: 1;
  padding: 12px 15px;
  border: 2px solid #d4c5a8;
  border-radius: 6px;
  min-width: 250px;
}

.filter-select {
  padding: 12px 15px;
  border: 2px solid #d4c5a8;
  border-radius: 6px;
  background-color: white;
  min-width: 180px;
}

.bulk-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
  align-items: center;
}

.select-all-btn, .bulk-remove-btn, .conditional-remove-btn {
  padding: 10px 20px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 500;
  transition: all 0.3s;
}

.select-all-btn {
  background-color: #2196f3;
  color: white;
}

.select-all-btn:hover {
  background-color: #0d8bf2;
}

.bulk-remove-btn {
  background-color: #f56c6c;
  color: white;
}

.bulk-remove-btn:hover:not(:disabled) {
  background-color: #f44336;
  transform: translateY(-2px);
}

.bulk-remove-btn:disabled {
  background-color: #ddd;
  cursor: not-allowed;
}

.conditional-remove-btn {
  background-color: #ff9800;
  color: white;
}

.conditional-remove-btn:hover {
  background-color: #f57c00;
  transform: translateY(-2px);
}

.status-removal {
  display: flex;
  gap: 10px;
  align-items: center;
  margin-left: auto;
}

.status-removal span {
  color: #5d4037;
  font-weight: 500;
}

.status-btn {
  padding: 6px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  font-weight: 500;
}

.status-btn.silver {
  background-color: #c0c0c0;
  color: white;
}

.status-btn.gold {
  background-color: #ffd700;
  color: #333;
}

.status-btn.platinum {
  background-color: #e5e4e2;
  color: #333;
}

.status-btn:hover {
  opacity: 0.9;
}

/* Таблицы */
.table-container {
  margin-top: 25px;
  overflow-x: auto;
  border: 1px solid #e8d4b2;
  border-radius: 8px;
  background-color: white;
}

.objects-table {
  width: 100%;
  border-collapse: collapse;
  min-width: 1000px;
}

.objects-table th {
  background-color: #f5f0e6;
  color: #5d4037;
  font-weight: 600;
  text-align: left;
  padding: 15px;
  border-bottom: 2px solid #e8d4b2;
}

.objects-table td {
  padding: 15px;
  border-bottom: 1px solid #f0f0f0;
  color: #5d4037;
}

.objects-table tbody tr:hover {
  background-color: #f9f9f9;
}

.objects-table tbody tr:last-child td {
  border-bottom: none;
}

/* Стили для строк таблицы */
.objects-table tbody tr.silver {
  background-color: #f8f9fa;
}

.objects-table tbody tr.gold {
  background-color: #fffaf0;
}

.objects-table tbody tr.platinum {
  background-color: #f0f8ff;
}

.objects-table tbody tr.junior {
  background-color: #fff3e0;
}

.objects-table tbody tr.completed {
  background-color: #f0f9eb;
}

.objects-table tbody tr.in-progress {
  background-color: #e3f2fd;
}

.objects-table tbody tr.малый {
  background-color: #f5f5f5;
}

.objects-table tbody tr.средний {
  background-color: #f0f9eb;
}

.objects-table tbody tr.крупный {
  background-color: #e3f2fd;
}

.objects-table tbody tr.флагманский {
  background-color: #fff3e0;
}

/* Бейджи статусов */
.status-badge {
  display: inline-block;
  padding: 4px 10px;
  border-radius: 20px;
  font-size: 12px;
  font-weight: 500;
}

.status-badge.silver {
  background-color: #c0c0c0;
  color: white;
}

.status-badge.gold {
  background-color: #ffd700;
  color: #333;
}

.status-badge.platinum {
  background-color: #e5e4e2;
  color: #333;
}

.status-badge.в-ожидании {
  background-color: #fff3cd;
  color: #856404;
}

.status-badge.проектирование {
  background-color: #cce5ff;
  color: #004085;
}

.status-badge.в-производстве {
  background-color: #d4edda;
  color: #155724;
}

.status-badge.завершен {
  background-color: #d1ecf1;
  color: #0c5460;
}

.status-badge.artisan-status {
  background-color: #d1c4e9;
  color: #4527a0;
}

.size-badge {
  display: inline-block;
  padding: 4px 10px;
  border-radius: 20px;
  font-size: 12px;
  font-weight: 500;
}

.size-badge.малый {
  background-color: #e0e0e0;
  color: #333;
}

.size-badge.средний {
  background-color: #81c784;
  color: white;
}

.size-badge.крупный {
  background-color: #64b5f6;
  color: white;
}

.size-badge.флагманский {
  background-color: #ffb74d;
  color: #333;
}

/* Кнопки в таблице */
.table-remove-btn {
  background-color: #f56c6c;
  color: white;
  padding: 6px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  font-weight: 500;
  transition: all 0.3s;
  width: 100%;
}

.table-remove-btn:hover {
  background-color: #f44336;
  transform: translateY(-2px);
}

/* Сортируемые заголовки */
.sortable {
  cursor: pointer;
  user-select: none;
}

.sortable:hover {
  background-color: #e8d4b2;
}

/* Пустая таблица */
.empty-table {
  padding: 40px;
  text-align: center;
  color: #999;
  font-style: italic;
}

/* История удалений объектов */
.objects-history {
  margin: 40px 0;
  padding: 30px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
}

.history-controls {
  display: flex;
  gap: 15px;
  margin-bottom: 20px;
}

.restore-btn, .reset-btn {
  padding: 10px 20px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 500;
}

.restore-btn {
  background-color: #4caf50;
  color: white;
}

.restore-btn:hover {
  background-color: #3d8b40;
}

.reset-btn {
  background-color: #ff5722;
  color: white;
}

.reset-btn:hover {
  background-color: #e64a19;
}

.history-table {
  overflow-x: auto;
  border: 1px solid #e8d4b2;
  border-radius: 6px;
}

.history-table table {
  width: 100%;
  border-collapse: collapse;
  min-width: 600px;
}

.history-table th {
  background-color: #f5f0e6;
  padding: 12px 15px;
  color: #5d4037;
  font-weight: 600;
  text-align: left;
}

.history-table td {
  padding: 12px 15px;
  border-bottom: 1px solid #f0f0f0;
}

.history-table tbody tr:hover {
  background-color: #f9f9f9;
}

.type-badge {
  display: inline-block;
  padding: 4px 10px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 500;
  background-color: #e3f2fd;
  color: #0d47a1;
}

.method-badge {
  display: inline-block;
  padding: 4px 10px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 500;
}

.method-badge.single {
  background-color: #fce4ec;
  color: #880e4f;
}

.method-badge.bulk {
  background-color: #fff3e0;
  color: #e65100;
}

.method-badge.status {
  background-color: #e8f5e9;
  color: #1b5e20;
}

.method-badge.experience {
  background-color: #e3f2fd;
  color: #0d47a1;
}

.method-badge.completed {
  background-color: #f3e5f5;
  color: #4a148c;
}

.empty-history {
  padding: 40px;
  text-align: center;
  border: 2px dashed #ddd;
  border-radius: 6px;
  color: #999;
  font-style: italic;
}

/* Сравнение методов */
.methods-comparison {
  margin-top: 40px;
}

.comparison-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.method-card {
  padding: 25px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #e8d4b2;
  border-top: 4px solid #9c27b0;
}

.method-card h4 {
  margin-top: 0;
  color: #9c27b0;
}

.method-card p {
  background-color: transparent !important;
  padding: 5px 0 !important;
  margin: 10px 0 !important;
  border: none !important;
  box-shadow: none !important;
  color: #5d4037 !important;
}

.method-card code {
  display: block;
  background-color: #f5f5f5;
  padding: 15px;
  border-radius: 6px;
  font-family: 'Courier New', monospace;
  color: #333;
  margin: 15px 0;
  font-size: 12px;
  line-height: 1.5;
  overflow-x: auto;
  border: 1px solid #e0e0e0;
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