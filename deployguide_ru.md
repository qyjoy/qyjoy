<!-- Переключатель языка -->
<p align="center">
  <a href="deployguide.md"><strong>English</strong></a> |
  <a href="deployguide_zh.md"><strong>简体中文</strong></a> |
  <a href="deployguide_ru.md"><strong>Русский</strong></a>
</p>

---

# Руководство по развертыванию GitHub Профиля

Этот репозиторий (`qyjoy/qyjoy`) — это **репозиторий профиля GitHub** — специальный репозиторий, чей `README.md` автоматически отображается на странице вашего профиля GitHub. Он использует **GitHub Actions** для автоматической генерации и обновления динамических визуализаций (статистики, 3D-графиков вкладов, анимаций «змейки») по расписанию.

> **Благодарность**: Этот репозиторий основан на шаблоне профиля GitHub от [BEPb](https://github.com/BEPb/BEPb) ([github.com/BEPb/BEPb](https://github.com/BEPb/BEPb)).

## 📋 Обзор

| Рабочий процесс | Назначение | Расписание | Результат |
|----------------|------------|------------|-----------|
| **Metrics** | Генерация полной статистики GitHub в SVG | Ежедневно (00:00 UTC) | `github-metrics.svg` |
| **3D Contrib** | Генерация 3D-тепловой карты вкладов в SVG | Ежедневно (18:00 UTC) | `profile-3d-contrib/*.svg` |
| **Grid Snake** | Генерация анимации «змейка, едящая вклады» | Каждые 12 часов | SVG в ветке `output` |

---

## 🚀 Быстрый старт (Разверните свой профиль)

### 1. Создайте репозиторий

Создайте новый **публичный** репозиторий с названием, **в точности совпадающим** с вашим именем пользователя GitHub (например, `yourusername/yourusername`).

> ⚠️ **Важно**: Название репозитория **должно совпадать** с вашим именем пользователя GitHub, чтобы README профиля отображался на странице профиля.

### 2. Скопируйте файлы рабочих процессов

Скопируйте директорию `.github/workflows/` из этого репозитория в ваш новый репозиторий:

```
your-repo/
├── .github/
│   └── workflows/
│       ├── Metrics.yml
│       ├── profile-3d.yml
│       └── grid-snake.yml
├── README.md
└── (другие ресурсы)
```

### 3. Настройте обязательные Secrets

Перейдите в **Settings → Secrets and variables → Actions → New repository secret** и добавьте:

| Имя Secret | Обязателен | Описание |
|------------|------------|----------|
| `METRICS_TOKEN` | ✅ Да | **Personal Access Token (classic)** с областью `public_repo`. Используется `lowlighter/metrics` для получения ваших данных GitHub. Создайте на [github.com/settings/tokens](https://github.com/settings/tokens). |
| `GITHUB_TOKEN` | ❌ Нет | **Автоматически предоставляется** GitHub Actions. Настройка вручную не требуется. |

> 💡 **Совет**: Если вы хотите отслеживать приватные репозитории в метриках, добавьте область `repo` к вашему `METRICS_TOKEN`.

### 4. Настройте рабочие процессы (по желанию)

Отредактируйте файлы рабочих процессов под свои предпочтения:

#### Metrics.yml
```yaml
# Основные настраиваемые параметры:
user: yourusername                    # Ваше имя пользователя GitHub
config_timezone: Europe/Moscow        # Ваш часовой пояс
template: classic                     # или "compact", "minimal"
base: header, activity, community, repositories, metadata
plugin_languages: yes                 # Показать статистику языков
plugin_isocalendar: yes               # Показать календарь вкладов
plugin_habits: yes                    # Показать привычки кодирования
```

#### profile-3d.yml
```yaml
env:
  USERNAME: ${{ github.repository_owner }}  # Автоматически определяет ваше имя пользователя
```

#### grid-snake.yml
```yaml
with:
  github_user_name: ${{ github.repository_owner }}
  target_branch: output                   # Ветка для отправки SVG змейки
```

### 5. Создайте свой README.md

Создайте `README.md` в корне репозитория. Он будет отображаться на вашем профиле. Пример структуры:

```markdown
# Hi, I'm Your Name 👋

![Your Banner](./banner.png)

## About Me
- 🔭 I'm working on...
- 🌱 I'm learning...
- 💬 Ask me about...

## GitHub Stats
![Metrics](./github-metrics.svg)

## 3D График вкладов
![3D Contrib](./profile-3d-contrib/profile-night-rainbow.svg)

## Анимация змейки
![Snake](https://raw.githubusercontent.com/yourusername/yourusername/output/github-contribution-grid-snake.svg)
```

### 6. Включите GitHub Pages (для анимации змейки)

Рабочий процесс змейки отправляет SVG в ветку `output`. Для просмотра по прямой ссылке:

1. Перейдите в **Settings → Pages**
2. Source: **Deploy from a branch**
3. Branch: **output** / **/ (root)**
4. Сохраните

Теперь ваша анимация змейки доступна по адресу:
```
https://raw.githubusercontent.com/yourusername/yourusername/output/github-contribution-grid-snake.svg
```

### 7. Запустите первый раз

Перейдите во вкладку **Actions** → выберите каждый рабочий процесс → **Run workflow** → кнопка **Run workflow**.

Или сделайте пуш коммита для срабатывания события `push`.

---

## 🔧 Подробная конфигурация

### Metrics Action (`lowlighter/metrics`)

Полная документация: [github.com/lowlighter/metrics](https://github.com/lowlighter/metrics)

Основные плагины, используемые в этом репозитории:
- `plugin_introduction` — Автогенерация био из профиля
- `plugin_isocalendar` — Годовой календарь вкладов
- `plugin_languages` — Статистика языков (байты/процент)
- `plugin_habits` — Привычки кодирования (время, день, язык)
- `plugin_stargazers` — Графики звезд
- `plugin_topics` — Темы репозиториев как иконки
- `plugin_licenses` — Определение лицензий

### 3D График вкладов (`github-profile-3d-contrib`)

Генерирует множество вариантов SVG в `profile-3d-contrib/`:
- `profile-night-rainbow.svg` — Тёмная тема с радужными цветами
- `profile-green.svg` / `profile-green-animate.svg` — Классическая зелёная
- `profile-season.svg` / `profile-season-animate.svg` — Сезонные темы
- И другие...

Ссылка в README:
```markdown
![3D Contrib](./profile-3d-contrib/profile-night-rainbow.svg)
```

### Анимация змейки (`Platane/snk`)

Генерирует два варианта:
- `github-contribution-grid-snake.svg` — Светлая тема
- `github-contribution-grid-snake-dark.svg` — Тёмная тема

Автоматически отправляется в ветку `output`.

---

## 🛠 Устранение неполадок

| Проблема | Решение |
|----------|---------|
| Метрики не обновляются | Проверьте, что у `METRICS_TOKEN` есть область `public_repo`; проверьте логи запуска во вкладке Actions |
| 3D графики не генерируются | Убедитесь, что у рабочего процесса есть разрешение `contents: write` (автоматически даётся `GITHUB_TOKEN`) |
| Анимация змейки не видна | Включите GitHub Pages для ветки `output`; проверьте правильность прямой ссылки |
| Ошибка прав при пуше | Добавьте `permissions: contents: write` в job рабочего процесса при необходимости |
| SVG не отображается в README | Используйте прямые ссылки GitHub или относительные пути; убедитесь, что файлы есть в репозитории |

---

## 📁 Структура репозитория

```
qyjoy/
├── .github/
│   └── workflows/
│       ├── Metrics.yml           # Ежедневная генерация метрик
│       ├── profile-3d.yml        # 3D графики вкладов
│       └── grid-snake.yml        # Анимация змейки
├── profile-3d-contrib/           # Сгенерированные 3D SVG (коммитится рабочим процессом)
├── src/
│   └── header_.png               # Баннер профиля
├── assets/                       # Статические ресурсы (бейджи, иконки)
├── github-metrics.svg            # Сгенерированный SVG метрик (коммитится рабочим процессом)
├── README.md                     # README вашего профиля (отображается на GitHub профиле)
├── deployguide.md                # Этот файл (English)
├── deployguide_zh.md             # Китайская версия
├── deployguide_ru.md             # Русская версия
└── LICENSE                       # MIT License
```

---

## 🔐 Примечания по безопасности

- **Никогда не коммитьте токены** в репозиторий
- Используйте **GitHub Secrets** для всех чувствительных значений
- `METRICS_TOKEN` должен быть **fine-grained PAT** или **классическим PAT** с минимальными областями
- Рабочие процессы используют синтаксис `${{ secrets.SECRET_NAME }}` — секреты никогда не попадают в логи

---

## 📚 Ссылки

- [Руководство по GitHub Profile README](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/managing-your-profile-readme)
- [lowlighter/metrics](https://github.com/lowlighter/metrics) — Генератор метрик
- [yoshi389111/github-profile-3d-contrib](https://github.com/yoshi389111/github-profile-3d-contrib) — 3D график вкладов
- [Platane/snk](https://github.com/Platane/snk) — Анимация змейки
- [crazy-max/ghaction-github-pages](https://github.com/crazy-max/ghaction-github-pages) — Деплой на GitHub Pages

---

## 📄 Лицензия

Это руководство по развертыванию является частью репозитория qyjoy/qyjoy под **лицензией MIT**.

---

*Создано для qyjoy/qyjoy — Разверните свой стильный GitHub профиль! 🚀*