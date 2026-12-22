# Никита Романов — AI Automation Engineer
 
## 👋 О себе
 
С октября 2025 года работаю AI Automation Specialist / Technical Assistant: AI-агенты на ChatGPT с MCP, сценарии Zapier/n8n и интеграции с CRM и рабочими сервисами. Ранее разрабатывал чат-ботов (проектно, 2025) и фронтенд на Vue.js в (2023–2024).
 
## 🛠 Навыки и инструменты
 
| Направление | Инструменты |
|---|---|
| Автоматизация | Zapier/n8n, AI-агенты, MCP, вебхуки, REST API |
| Сервисы | Bitrix24/AmoCRM, Telegram, Slack, Coda, GHL, Calendly, SendPulse и др. |
| Разработка | JavaScript, Vue, Git; Python и SQL |
| Английский | B1 |
 
---
 
## 📥 Кейс 1. Приём лидов в Bitrix24 с проверкой данных
 
`n8n` `Webhook` `Bitrix24` `Telegram`
 
**Задача:** принимать данные лидов по POST-запросу и не пропускать в CRM неполные заявки.
 
```text
POST-запрос → Проверка поля
                ├─ есть → лид в Bitrix24 → ответ об успехе
                └─ нет  → сообщение в Telegram
```
 
**Результат:** полные заявки попадают в CRM без ручного ввода, а о неполных сразу становится известно.
 
▶️ [Скринкаст](https://drive.google.com/file/d/1hmTrKWxuga-9OeYe_ZLH0Aeme9LWfiYm/view?usp=sharing) · 📦 [Исходники](https://drive.google.com/file/d/1T4hNIItsSolQJXtD-UoBuqjQgGS_U5hX/view?usp=sharing)
 
---
 
## 🤖 Кейс 2. Telegram-бот для сбора и учёта лидов
 
`Тестовое задание` `n8n` `Telegram Bot API`
 
**Задача:** собирать заявки по трём проектам в Telegram, исключать дубли и показывать статистику.
 
```text
/lead → имя, телефон, e-mail, проект → Был лид за 24 часа?
                                          ├─ да  → сообщение о дубле
                                          └─ нет → фиксация в CRM или через вебхук
```
 
**Команды бота**
 
| Команда | Что делает |
|---|---|
| `/start` | Коротко объясняет возможности |
| `/lead` | Собирает данные и фиксирует лида |
| `/stats` | Показывает лиды за 24 часа по проектам и общий итог |
| `/help` | Выводит список команд |
| `/ping` | Отвечает «OK», показывает версию и время запуска |
 
⏰ Ежедневно в 09:30 бот отправляет в админ-чат сводку, если за последние 24 часа был хотя бы один лид.
 
**Результат:** реализованы все пункты задания.
 
▶️ [Скринкаст](https://drive.google.com/file/d/1NNzDBxAL7woDrWcWv26aDr1mCrzKlCh0/view?usp=sharing)

---
## 📅 Кейс 3. Автоматическое обновление расписания вебинаров
 
`Коммерческий проект` `Google Apps Script` `Google Sheets` `Google Calendar`
 
**Задача:** автоматически обновлять таблицу с расписанием предстоящих вебинаров для подтягивания в AI-бота SendPulse и корректного информирования пользователей.
 
```text
Google Calendar → получение событий на 30 дней
                → очистка HTML из описаний
                → обновление Google Sheets
```
 
**Результат:** актуальное расписание вебинаров в Google Sheets без ручного переноса данных.
 
<details>
<summary>💻 Код скрипта <code>updateWebinarSchedule()</code></summary>
 
```javascript
function updateWebinarSchedule() {
  const calendarId = 'YOUR_CALENDAR_ID@group.calendar.google.com';
  const sheetName = 'Страница мероприятий';
 
  const now = new Date();
  const future = new Date(now.getTime() + (30 * 24 * 60 * 60 * 1000));
 
  try {
    const ss = SpreadsheetApp.getActiveSpreadsheet();
    const sheet = ss.getSheetByName(sheetName) || ss.getSheets()[0];
 
    sheet.getRange("A:C").clearContent();
 
    sheet.getRange(1, 1, 1, 3)
         .setValues([["Дата и время", "ID Вебинара", "Ссылка на вебинар"]])
         .setFontWeight("bold");
 
    const cal = CalendarApp.getCalendarById(calendarId);
    if (!cal) return;
 
    const events = cal.getEvents(now, future);
    if (events.length === 0) return;
 
    const dataToSheet = events.map(event => {
      let rawDescription = event.getDescription() || "";
 
      // ОЧИСТКА: Удаляем все HTML-теги (<a>, </a>, <br> и т.д.)
      let cleanDescription = rawDescription.replace(/<[^>]*>?/gm, '').trim();
 
      return [
        event.getStartTime(),
        event.getTitle(),
        cleanDescription
      ];
    });
 
    const range = sheet.getRange(2, 1, dataToSheet.length, 3);
    range.setValues(dataToSheet);
 
    sheet.getRange(2, 1, dataToSheet.length, 1).setNumberFormat("dd.MM.yyyy HH:mm");
 
  } catch (e) {
    Logger.log("Error: " + e.toString());
  }
}
```
 
</details>
 
---

## 🚀 Мой опыт сейчас
 
Кейсы 1 и 2 сделаны до первого трудоустройства, кейс 3 — после, более коммерческий. Сейчас мой опыт заметно шире и охватывает больше инструментов:
 
- **AI и автоматизация:** AI-агенты на ChatGPT, MCP-интеграции, n8n, Zapier, LLM в сценариях лидогенерации
- **Интеграции:** REST API, вебхуки, CRM-системы
- **Сервисы:** Slack, Coda, GHL, Calendly, SendPulse
- **Чат-боты:** платформа Савви с подключением CRM
- **Разработка:** JavaScript, Vue.js, HTML5, CSS3, Sass, Git/GitHub, Webpack; Python и Node.js на базовом уровне
- **Данные:** SQL и Excel на базовом уровне, работа с дашбордами и аналитикой
- **Другое:** системное администрирование, технический и продуктовый ресерч, инструкции и документация, Figma
