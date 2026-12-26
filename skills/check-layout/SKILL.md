---
name: check-layout
description: Проверяет вёрстку фронтенд-страниц Web Clock на десктопном и мобильном viewport через Playwright MCP. Используй после любых изменений в HTML/CSS/JS фронтенда, а также по запросам вроде "проверь вёрстку", "посмотри как выглядит на телефоне", "check layout", "verify mobile view". Аргумент — URL конкретной страницы; если пусто — проверяются все страницы приложения.
argument-hint: "[URL страницы]"
---

# Проверка вёрстки (desktop + mobile)

Проверяет, что после изменений в фронтенде страницы корректно отображаются на десктопе и мобайле, используя инструменты Playwright MCP (`mcp__playwright__*`).

## Аргумент

`$ARGUMENTS`

- **Задан URL** (например `http://localhost:8000/` или `http://localhost:8000/index.html`) — проверяется только эта страница.
- **Пустой** — проверяются все страницы приложения.

## Шаг 1. Определить список страниц

Если URL передан — использовать его как есть.

Если аргумент пустой — собрать все HTML-страницы проекта:

```bash
find . -name "*.html" -not -path "./node_modules/*" -not -path "./.git/*"
```

Пути преобразовать в URL относительно корня сервера (`index.html` → `/`, остальные — `/<путь>`). Если сервер ещё не запущен, предупредить пользователя и предложить запустить `python3 -m http.server 8000` (см. CLAUDE.md, раздел «Running the Project»); не запускать фоновый сервер без необходимости.

## Шаг 2. Подключить инструменты Playwright MCP

Перед использованием загрузить схемы нужных инструментов через `ToolSearch`:

```
select:mcp__playwright__browser_navigate,mcp__playwright__browser_resize,mcp__playwright__browser_take_screenshot,mcp__playwright__browser_snapshot,mcp__playwright__browser_evaluate,mcp__playwright__browser_console_messages,mcp__playwright__browser_close
```

Если Playwright MCP недоступен (инструменты не найдены) — сообщить пользователю, что MCP-сервер `playwright` из `.mcp.json` не подключён, и остановиться.

## Шаг 3. Проверка каждого viewport

Для каждой страницы проверить два режима:

| Режим   | Размер окна |
| ------- | ----------- |
| Desktop | 1440 × 900  |
| Mobile  | 375 × 667   |

Для каждого режима выполнить по порядку:

1. `browser_resize` — установить размер окна.
2. `browser_navigate` — открыть URL страницы (повторный `navigate` нужен, чтобы страница отрендерилась с новым viewport; при переходе на другую страницу — обязательно).
3. `browser_wait_for` (или небольшая пауза) — дождаться загрузки Tailwind CDN и обновления часов (минимум 1–2 секунды).
4. `browser_take_screenshot` — снять скриншот, сохранить с осмысленным именем, например `layout-<page>-desktop.png` / `layout-<page>-mobile.png`.
5. `browser_evaluate` — проверить горизонтальный overflow:

   ```js
   ({
   	scrollWidth: document.documentElement.scrollWidth,
   	clientWidth: document.documentElement.clientWidth,
   	overflow: document.documentElement.scrollWidth > document.documentElement.clientWidth,
   });
   ```

6. `browser_evaluate` — убедиться, что ключевые элементы (`#clock`, `#date`, `#year`) видимы, не обрезаны и находятся в пределах viewport:

   ```js
   ["clock", "date", "year"].map((id) => {
   	const el = document.getElementById(id);
   	if (!el) return { id, exists: false };
   	const r = el.getBoundingClientRect();
   	return {
   		id,
   		exists: true,
   		visible: r.width > 0 && r.height > 0,
   		inViewport: r.left >= 0 && r.right <= window.innerWidth && r.top >= 0 && r.bottom <= window.innerHeight,
   		rect: { x: r.x, y: r.y, w: r.width, h: r.height },
   	};
   });
   ```

7. `browser_console_messages` — проверить отсутствие ошибок в консоли (кроме безобидных предупреждений CDN Tailwind).

## Шаг 4. Визуальная проверка скриншотов

Открыть каждый скриншот через `Read` и оценить глазами:

- Контент отцентрирован и не прилипает к краям.
- Текст читаем и не переносится некрасиво на 375px.
- Часы не смещаются при смене секунд (моноширинный шрифт).
- Нет обрезанных элементов и лишней горизонтальной прокрутки.
- Дата и год не наезжают на часы.

## Шаг 5. Отчёт

Вернуть пользователю краткий отчёт на русском:

- Какие страницы и viewport проверены.
- Для каждой пары страница × viewport: статус ✅/❌, найденные проблемы, путь к скриншоту.
- Если проблем нет — явно сказать об этом.

## Важно

- Не исправлять найденные проблемы без запроса — сначала отчёт. Если пользователь попросит исправить — внести правки и повторить проверку.
- После проверки закрыть браузер (`browser_close`), если он больше не нужен.
- Скриншоты складывать в корень проекта или временную папку и не коммитить их (убедиться, что они не попадают в git).
