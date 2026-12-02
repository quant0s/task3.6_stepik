# task3.6_stepik

Задание из модуля 3.6 курса на Stepik по автотестам на Python и Selenium.

Суть простая: запускаем браузер с нужным языком интерфейса через параметр `--language` и проверяем, что на странице товара есть кнопка добавления в корзину.

## Что внутри

- `conftest.py` — фикстура `browser`, которая берёт параметр `--language` (по умолчанию `en`) и передаёт его в настройки Chrome
- `test_items.py` — тест `test_guest_should_see_add_to_basket_button`: открывает страницу книги и проверяет, что кнопка корзины отображается (внутри оставлен `time.sleep(30)` по условию задания, чтобы при проверке было видно текст кнопки на выбранном языке)
- `requirements.txt` — список зависимостей (`selenium`, `pytest`)

## Как запустить

Нужен Python 3 и установленный Google Chrome.

1. Склонировать репозиторий и перейти в папку:
   ```bash
   git clone https://github.com/quant0s/task3.6_stepik.git
   cd task3.6_stepik
   ```

2. Создать виртуальное окружение и поставить пакеты:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Запустить тест с нужным языком, например:
   ```bash
   pytest --language=es test_items.py
   ```
   Можно указать другой язык (`fr`, `ru`, `en` и т.д.) или просто написать `pytest` — тогда откроется английская версия по умолчанию.