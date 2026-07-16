# sprint_5_3
# Автотесты для сервиса Stellar Burgers

## Описание проекта
Проект содержит автоматизированные тесты для веб-приложения Stellar Burgers - космического фастфуда.
Тесты написаны с использованием Selenium WebDriver.

## Структура проекта
- `tests/` - директория со всеми тестами
- `conftest.py` - фикстуры для тестов
- `helpers.py` - вспомогательные функции (генерация данных)
- `locators.py` - локаторы элементов
- `urls.py` - URL-адреса страниц
- `data/test_data.py` - тестовые данные

## Технологии
- Python 3.9+
- Selenium WebDriver
- PyTest
- Google Chrome (основной браузер)
- Mozilla Firefox (дополнительный браузер)

## Установка и запуск

### 1. Установка зависимостей
```bash
pip install -r requirements.txt
