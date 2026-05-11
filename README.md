# 🏋️ SportTime — сайт фитнес-клуба с блогом

Адаптивный лендинг спортзала, созданный для демонстрации навыков вёрстки и работы с API.  
Включает форму записи, карточки абонементов, интерактивную карту и динамический блог, подтягивающий данные с бэкенда.

### 🔗 Живое демо


---

## 🧠 Основной функционал

- **Адаптивная семантическая вёрстка** (HTML5, CSS3, Flexbox/Grid, медиазапросы)
- **Одностраничная навигация** с плавным скроллом к секциям
- **Карточки абонементов:** 3 тарифа с описанием, ценами и бонусами
- **Форма записи** с выбором занятия и абонемента, валидацией полей
- **Блог на реальных данных** — через API подгружаются заметки из PostgreSQL
- **Интеграция с FastAPI** — асинхронный бэкенд на Python
- **Интерактивная карта** (Яндекс.Карты iframe)
- **Кроссбраузерная поддержка** и резиновый дизайн

---

## 🛠️ Стек технологий

### Фронтенд
![Vue.js](https://img.shields.io/badge/Vue.js-3.0-%234FC08D?style=flat&logo=vue.js)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Axios](https://img.shields.io/badge/Axios-5522fa?style=flat)

### Бэкенд
![FastAPI](https://img.shields.io/badge/FastAPI-0.95+-009688?style=flat&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-A8B400?style=flat&logo=sqlalchemy&logoColor=white)

### Инструменты
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-Build%20tool-646CFF?style=flat&logo=vite)

---


> **Примечание:** в текущей версии весь фронтенд собран в одном компоненте `SportTime.vue`.  
> В планах — разбиение на дочерние компоненты и добавление Vue Router.

---

## 🚀 Запуск проекта локально

### 1. Бэкенд (FastAPI + PostgreSQL)

**Требования:** Python 3.10+, PostgreSQL (локальный или удалённый), pip.

```bash
# клонируем репозиторий
git clone https://github.com/lamborg482/SportTime.git
cd SportTime/backend

# создаём виртуальное окружение и активируем
python -m venv venv
source venv/bin/activate  # для Windows: venv\Scripts\activate

# устанавливаем зависимости
pip install -r requirements.txt
```

Скриншоты

Главный экран с мотивирующей цитатой
<img width="1440" height="900" alt="Снимок экрана 2026-05-11 в 11 00 58 PM" src="https://github.com/user-attachments/assets/5983e874-fa66-4a48-a7b7-6ae7bd273618" />

Карточки абонементов
<img width="1440" height="900" alt="Снимок экрана 2026-05-11 в 11 00 52 PM" src="https://github.com/user-attachments/assets/383d7d11-c111-4c69-af2f-9a8d5da163a5" />

Форма записи на тренировку
<img width="1440" height="900" alt="Снимок экрана 2026-05-11 в 11 00 43 PM" src="https://github.com/user-attachments/assets/00d873e9-6f01-4f39-b4be-2ac8f884d0c5" />



Особенности реализации
Асинхронный бэкенд: FastAPI + asyncpg + SQLAlchemy async — быстрая обработка запросов.

Валидация данных: Pydantic схемы для API и клиентская валидация в форме.

Мгновенная индикация загрузки: при монтировании компонента блог автоматически запрашивает данные.

Чистая архитектура: разделение на backend/frontend, использование отдельных CSS-файлов для секций.

Готовность к деплою: проект легко разворачивается на Vercel (фронт) и Render/Railway (бэкенд).

Автор
Тимур Морозов
📧 timurmorozov5@gmail.com
📞 +7 (949) 482-33-13
💬 Telegram: @Timur_Morozov_1
🐙 GitHub: lamborg482
