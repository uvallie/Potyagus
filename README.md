<p align="center"><img src="promo/logo/lockup.png" alt="Потягусь" width="640"></p>

<p align="center">
  <a href="#goose-up-english">English</a> · <a href="#потягусь-українською">Українською</a> ·
  <a href="https://potyagus.alinauvarova.com/en">Website</a> ·
  <a href="https://github.com/uvallie/Potyagus/releases/latest">Download</a>
</p>

## Goose Up (English)

**A goose that locks your screen until you stretch.** Free for macOS and Windows.

Between breaks the goose lives in a corner of your desktop. After an hour at the screen, your
screen turns into a meadow with a cheeky goose standing in it, here to remind you about your
neck, back and legs. The timer only starts once you click “I'm up — let's go”, so you can't
just sit it out. Then 30–60 seconds of exercise, and the goose does it with you.

- **20 short exercises** for the neck, eyes, back, legs, shoulders and breathing.
- **Counts your hour at the screen**: the countdown starts when you unlock the screen, a 5+ minute break resets it.
- **Stays quiet** during calls (Zoom, Meet, Teams, Slack, FaceTime) and over full-screen games, movies and slides.
- **Desktop goose (Mac)**: wanders around between breaks, gets restless before one, can be dragged anywhere.
- **Focus mode (Mac)**: 25 or 50 minutes during which the goose closes the sites and hides the apps on your list.
- **Private**: no account, no analytics, no cloud. History and settings stay on your computer.
- **English on Mac** (follows the macOS language, or switch under “Мова / Language”). Windows is Ukrainian-only for now.

**Download:** [Mac (DMG)](https://github.com/uvallie/Potyagus/releases/latest) ·
[Windows (EXE)](https://github.com/uvallie/Potyagus/releases/latest) ·
more on the [website](https://potyagus.alinauvarova.com/en).

The open-source edition is frozen at 0.7.1 (MIT, see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md));
newer signed builds are published in [Releases](https://github.com/uvallie/Potyagus/releases/latest).

If the goose helps you, you can buy him a coffee:

[![Support the goose on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/alinarunsagents)

## Потягусь (українською)


> **Відкрита версія заморожена на 0.7.1.** Код у цьому репозиторії більше не оновлюється.
> Нові версії Потягуся, підписані для macOS і Windows, виходять закритими, а готові файли
> й далі публікуються тут, у [Releases](https://github.com/uvallie/Potyagus/releases/latest).
> Код 0.7.1 лишається під ліцензією MIT (див. [LICENSE](LICENSE) і [NOTICE.md](NOTICE.md)).

Підтримати гуся: [![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/alinarunsagents)

Щогодини екран заливає лужок, і на ньому стоїть **Потягусь** — нахабний гусь, приходить нагадати про шию, спину й ноги. Дедлайни почекають пів хвилини. 
Він не просто стоїть поруч, він робить її разом з тобою.

Таймер запускається лише після кліку, тому тихенько пересидіти розминку за ноутбуком не вийде.

Потягусь живе в меню-барі macOS, знає 20 вправ і веде просту статистику: скільки разів ти розімʼялась сьогодні, серію активних днів і найчастішу вправу.

<p align="center"><img src="promo/screens/active.png" alt="Потягусь показує вправу «Дотягнись до стелі»" width="900"></p>

## Як це працює

Щогодини Потягусь:

1. перевіряє, чи ти не на дзвінку і чи екран не заблокований;
2. зʼявляється поверх усіх вікон на кожному моніторі;
3. чекає, поки ти натиснеш «Встаю - поїхали»;
4. запускає відлік 3-2-1 і показує вправу;
5. записує результат у локальну історію.

Якщо момент зовсім невдалий, нагадування можна відкласти на 5 хвилин або натиснути
«Не турбувати» просто на екрані тренування — на 30 хвилин, годину, дві чи до кінця дня.
Після паузи звичайний розклад повертається сам.

Якісь вправи не підходять? У меню-барі є «Каталог вправ»: біля кожної стоїть галочка — зніми її, і гусь цю вправу більше не пропонуватиме.

Під час дзвінків Потягусь мовчить. Він перевіряє стан мікрофона й аудіовиходу, не записує звук і не просить доступу до мікрофона чи екрана. Коли дзвінок закінчиться, гусь спробує повернутися.

**Мультимонітор:** повний інтерфейс відкривається на *кожному* екрані, тож він ніколи не
опиняється не на тому моніторі. Звук лунає лише там, де зараз курсор. Натиснути «Готово»
можна на будь-якому екрані — закриються всі, а в історію запишеться один раз.

## Встановити на Mac

### Просто: DMG

Скачай **[Potyagus-0.7.1.dmg](https://github.com/uvallie/Potyagus/releases/latest)**, перетягни
`Potyagus.app` у «Програми» і відкрий. Застосунок підписаний Apple Developer ID і нотаризований,
тож відкривається звичайним подвійним кліком. Далі він сам:

- оселяється в меню-барі (іконка гуся) і ставить себе на автозапуск при вході;
- приходить **щогодини о :05** (о :00 зазвичай стартують дзвінки, а до :05 мікрофон уже зайнятий і перевірка дзвінка це бачить; хвилина міняється в `config.json` → `minute`);
- у меню: скільки разів розім'явся сьогодні, «Потягнутись зараз», пауза на 30 хв / 1 год /
  2 год / до кінця дня, каталог вправ, частота (30 / 60 / 90 хв), звук (гучно / середньо /
  тихо / вимкнено), «Приховати іконку», «Вийти» і «Вимкнути автозапуск».

Іконку можна прибрати з меню-бара — нагадування працюватимуть далі. Щоб повернути її,
відкрий Potyagus із «Програм» ще раз.

Жодних системних дозволів не просить: ні мікрофона, ні запису екрана — детекція дзвінків
читає лише стан аудіопристроїв.

### З кастомізацією: з коду

Якщо хочеться своїх вправ, реплік, годин чи іншого гуся — збирай з репозиторію, і все
налаштовується через JSON (див. [Налаштування](#налаштування) і [Вправи](#вправи)).
Потрібен macOS 13+ і Swift з Xcode Command Line Tools (`xcode-select --install`):

```bash
git clone https://github.com/uvallie/Potyagus.git ~/Documents/Code/Potyagus
cd ~/Documents/Code/Potyagus
./bin/potyagus install
```

Одна команда збирає `Potyagus.app` і запускає той самий агент у меню-барі.
Після правок у `data/exercises.json` чи `web/overlay.html` — `./bin/potyagus install` ще раз.
Свій DMG — `./build-dmg.sh`. Прибрати повністю — `./bin/potyagus uninstall`.

Перевірити просто зараз:

```bash
./bin/potyagus now
```

## Встановити на Windows

Скачай **Potyagus-…-Setup.exe** з [Releases](https://github.com/uvallie/Potyagus/releases/latest) і запусти.
Права адміністратора не потрібні: Потягусь ставиться у твій профіль, оселяється в треї біля годинника
і (якщо не зняти галочку) запускається при вході в Windows. Прибрати: «Параметри» → «Програми» → «Потягусь» → «Видалити».

Інсталятор не підписаний сертифікатом, тому Windows двічі перепитає:

1. **Браузер** (Edge чи Chrome) може написати, що файл «зазвичай не завантажують». Відкрий меню
   завантаження (`…`) → «Зберегти» → «Усе одно зберегти».
2. **SmartScreen** при запуску покаже синє вікно «Windows захистила ваш ПК». Натисни
   «Докладніше» → «Усе одно запустити». Видавцем буде «Невідомий видавець», це нормально.

Це попередження про те, що в файлу ще немає репутації, а не про вірус. Детальніше про збірку
й підпис: [installer/windows](installer/windows/README.md).

## Команди

| Команда | Що робить |
|---|---|
| `potyagus install` | зібрати + поставити на автозапуск (агент у меню-барі) |
| `potyagus now` | викликати Потягуся негайно |
| `potyagus check` | чи вийшов би зараз — не чіпаючи екран |
| `potyagus devices` | стан мікрофона й динаміків (діагностика дзвінків) |
| `potyagus pause 90` | пауза на 90 хвилин |
| `potyagus resume` | зняти паузу |
| `potyagus status` | статус агента + статистика |
| `potyagus stats` | скільки разів розім'явся, серія днів, улюблена вправа |
| `potyagus stop` / `start` | вимкнути / увімкнути агента |
| `potyagus config` | відкрити налаштування |
| `potyagus build` | перезібрати після правок |
| `potyagus uninstall` | прибрати з автозапуску |

## Налаштування

`~/Library/Application Support/Potyagus/config.json`

```json
{
  "startHour": 9,
  "endHour": 21,
  "minute": 5,
  "intervalMinutes": 60,
  "volume": 100,
  "showMenuBarIcon": true,
  "weekdaysOnly": false,
  "goal": 8,
  "blockApps": ["us.zoom.xos", "com.microsoft.teams2", "com.apple.FaceTime"]
}
```

- **startHour / endHour** — вікно, коли Потягусь має право турбувати.
- **intervalMinutes** — як часто приходити: 30, 60 чи 90 хвилин (відлік від півночі зі зсувом на `minute`:
  30 → о :05 і :35). Пауза й робочі години діють так само.
- **volume** — гучність гуся й сигналів, 0–100. `0` — без звуку, нагадування лишається. Системну гучність не чіпає.
- **showMenuBarIcon** — `false` ховає іконку з меню-бара.
- **disabledExercises** — id вправ, з яких знято галочку в каталозі, напр. `["jacks", "squat"]`.
- **weekdaysOnly** — `true`, щоб на вихідних мовчав.
- **goal** — скільки розминок на день вважається нормою (крапки внизу екрана).
- **blockApps** — bundle ID застосунків, під час яких він не вискакує.
  Дізнатись ID активного вікна: `osascript -e 'id of app (path to frontmost application as text)'`
- **skipDuringCalls** — не турбувати під час дзвінка.
- **requireOutputForCall** — вимагати, щоб і динаміки були активні (див. нижче).
- **confirmCallSeconds** — через скільки секунд перепитати, перш ніж повірити, що це дзвінок.
- **callRetryMinutes / callRetryWindowMinutes** — як часто перевіряти знову і скільки максимум чекати.

Потягусь також сам мовчить, якщо екран заблоковано або стоїть пауза.

## Дзвінки

Zoom, Google Meet, Teams, Slack huddle, FaceTime — усі вони тримають мікрофон,
тож саме мікрофон і є сигналом. Це працює й для Meet, який живе у вкладці браузера
і власного bundle ID не має, тож блоклистом його не спіймати.

**Голосовий набір не рахується за дзвінок.** Диктування теж тримає мікрофон, тому
самого мікрофона мало. Розрізнення таке: на дзвінку ти ще й *слухаєш*, тобто
активний і вхід, і вихід; під час диктування працює лише мікрофон. Додатково
програма перепитує через 8 секунд — диктування короткочасне, дзвінок ні.

Побачити, що воно бачить:

```bash
./bin/potyagus devices
```

Дзвінок не з'їдає годину: поки він іде, Потягусь перевіряє кожні 5 хвилин
(до 45 хвилин) і виходить одразу, як ти звільнишся.

Якщо колись не спіймає дзвінок — постав `"requireOutputForCall": false`.
Тоді будь-який зайнятий мікрофон вважатиметься дзвінком, включно з диктуванням.

## Що він пропонує робити

У наборі 20 коротких вправ для того, що найбільше страждає від довгого сидіння:

- шия й голова;
- очі;
- спина й груди;
- ноги й кровообіг;
- плечі й дихання.

Вправи обираються випадково. Одна й та сама не повторюється, доки не пройдуть щонайменше чотири інші.
Непотрібні вимикаються галочками в «Каталозі вправ» у меню-барі.

## Дані й приватність

Потягусь працює локально. Налаштування та історія зберігаються в:

```
~/Library/Application Support/Potyagus/
```

Застосунок не записує мікрофон, екран або дзвінки. Для визначення дзвінка він читає тільки системний стан аудіопристроїв.

## Для тих, хто хоче залізти під капот

Основна логіка застосунку живе у `src/main.swift`, інтерфейс - у `web/overlay.html`, вправи й репліки - у `data/exercises.json`.

Деталі архітектури, анімацій і відеопайплайну описані в `HANDOVER.md` та `v2/README.md`.

## Ліцензія

Код (Swift, HTML/CSS/JS, Python, скрипти) відкритий під ліцензією [MIT](LICENSE): його можна використовувати, змінювати й поширювати.

Персонаж Потягусь / Goose Up (ім'я, вигляд, голос), малюнки гуся, ілюстрації, логотипи, іконки, анімації, відео, звуки й промоматеріали (зокрема `art/`, `promo/`, `v2/`, `web/clips/`, `web/sfx/`) — © 2026 Аліна Уварова, усі права захищено. Ліцензія MIT на них не поширюється (див. [NOTICE.md](NOTICE.md)).
