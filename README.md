# Leonida Business Empire · WashLab

**0.5.5 Pre-alpha** · [Kuronamiqp](https://github.com/Kuronamiqp) · Discord `kuronamiqp`

[English](#english) · [Русский](#русский) · [Downloads / Скачать](https://github.com/Kuronamiqp/LeonidaBusinessEmpire/releases) · [Issues / Вопросы](https://github.com/Kuronamiqp/LeonidaBusinessEmpire/issues)

## English

Run a car wash in Leonida. Set prices, hire an attendant, help at the till or let the team work while you explore.

**Press F1, then L** to switch between English and Russian, even before buying the wash. Russian is the default. WashLab saves the choice in `WashLab.ini` beside the plugin. Menus, prompts, notifications and diagnostics switch together.

### Installation

1. Use Windows x64, single player, build 1.0.2.1 and ViceHook. Close the game. Back up your game save, `WashLab.state` and `WashLab.state.cash` for rollback.
2. Remove older WashLab and LeonidaBusiness ASIs. Copy only `WashLab-v0.5.5.asi` into `mods` beside `ViceHook.dll`. Keep both state files.
3. Once you control your character, press **F1**, then **L**. Press **Page Down** to check the distance to the wash at **−596, 1886, 3**.
4. On foot, press **E** at the cabinet right of the entrance to buy the wash, then **E** at the left terminal to hire. Both are free during testing.
5. Press **Page Up** near the wash to start orders. **End** pauses the mod. Resume with **F1** and restart orders. Stop by the attendant between orders and press **G** to wash your own car.

### Running the business

- **F1** shows the till, staff, queue and daily totals. Each wash has a 15% chance of a $5–30 tip. Daily totals reset at midnight.
- On foot, open **F1 → Right**. Use Up/Down to select a field. Drag, type or use Left/Right. Delete restores defaults. Enter saves and returns. F1 saves and closes.
- A wash costs $50 by default. The team earns $150 at midnight even on quiet days. Future sales cover unpaid wages first. Orders continue while you travel, every 20–70 seconds by default. Both limits accept 15–120 seconds. Set equal limits for a fixed interval.
- Walk to the till, open **F1** and press **J twice within five seconds**. Check the amount before confirming. The wallet holds $20,000. Excess stays in the till.

### Experimental cars

Start in **No cars** mode. A crash occurred in 0.5.0 with cars enabled. Its cause is unknown. To try customer cars, press Up in F1 before starting orders, then Page Up nearby. If prompted, stop a sedan 9–18 m from the gate facing the entrance and press K. Move the car away and stand clear on foot. Press E at the till within the first eight seconds of washing for a $10 bonus. Animations and reversing can be uneven.

### Testing and support

Eight automated suites passed for 0.5.5. In-game verification is pending. Earlier builds were tested on Vodka-RDNA (AMD), ViceHook, game 1.0.2.1, Ryzen 7 5800X3D (8 cores, 16 threads), Radeon RX 9060 XT 16 GB, 32 GB DDR4, ASRock B550M Pro4 at 1920 × 1080. Stability may vary. Report your specs, version, mode and last action in Issues.

The named pre-alpha ZIP includes sources, licenses and SHA256SUMS. Use `source/build.bat` in a Visual Studio x64 developer prompt or run `bash source/test.sh` with Python 3 and C++17. GitHub's automatic archives for the release tag omit the plugin.

By Kuronamiqp. ViceHook SDK by Ethan Aldrich. Native identifiers and signatures from the ViceHook adaptation of [GTA VI NativeDB](https://github.com/modpapi/scripthook-vi) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Thanks to Leonida Voices and Kerosene. Unofficial project, unaffiliated with Rockstar Games or Take-Two.

## Русский

Управляйте автомойкой в Леониде. Наймите мойщика, установите цену и помогайте на кассе или оставьте сотрудников работать, пока ездите по городу.


**F1 → L** переключает русский и английский в меню, финансах, подсказках, уведомлениях и диагностике. Язык сохраняется в `WashLab.ini` рядом с плагином. Переключение доступно до покупки.

## Что нового после 0.4.1

- **Чаевые.** У каждого выполненного заказа есть шанс 15% принести дополнительно $5–30.
- **Сводка за игровые сутки.** В меню F1 видны число моек, выручка и включённые в неё чаевые. В полночь сбрасываются только дневные показатели.
- **Вывод наличных.** Подойдите пешком к кассе, откройте F1 и дважды нажмите J в течение 5 секунд. Проверьте сумму перед подтверждением. В кошельке помещается до $20 000, остаток остаётся в кассе.
- **Финансы.** Пешком откройте F1 и нажмите →. Измените цену мойки и оклад всей команды ползунками или цифрами. Enter сохраняет настройки. По умолчанию мойка стоит $50, зарплата составляет $150 за игровые сутки.
- **Зарплата в 00:00.** Оклад списывается из кассы даже без заказов. Если денег мало, долг погасится из следующей выручки.
- **Фоновые заказы.** Можно уехать от мойки и следить за кассой через F1. Интервал по умолчанию — 20–70 секунд. Задайте одинаковые границы для постоянного интервала.

## Установка и запуск

Нужны Windows x64, одиночная игра версии 1.0.2.1 и установленный ViceHook. 

1. Закройте игру. Сохраните резервные копии игрового сохранения, `WashLab.state` и `WashLab.state.cash`. При откате понадобятся старые копии.
2. Уберите старые ASI WashLab и LeonidaBusiness из папки `mods`. Скопируйте туда только `WashLab-v0.5.5.asi` рядом с ViceHook.dll. Оставьте оба файла прогресса на месте.
3. После загрузки мира нажмите **F1**. Координаты мойки **−596, 1886, 3**. Нажмите **Page Down** для диагностики и расстояния до мойки.
4. При первом запуске нажмите **E** пешком у шкафа справа от ворот для покупки, затем **E** у терминала слева для найма. Пока оба действия бесплатны.
5. Нажмите **Page Up** у мойки для запуска заказов. **End** ставит мод на паузу. После возобновления через F1 снова включите заказы. **G** моет вашу машину рядом с мойщиком между заказами.

## Известные ограничения

Начните с режима **«Без машин»**. В 0.5.0 при обслуживании клиентского автомобиля наблюдался вылет. Причина пока не подтверждена. В 0.5.5 пройдены восемь автоматических тестовых наборов. Проверка этой версии в игре ещё предстоит.

[Вопросы и ошибки оставляйте в Issues](https://github.com/Kuronamiqp/LeonidaBusinessEmpire/issues). Укажите версию, режим и последнее действие перед ошибкой.

### Экспериментальный режим с машинами

До запуска заказов нажмите ↑ на главном экране F1. Выберите «С машинами» и нажмите Page Up у мойки. Если нет маршрута, остановите седан в 9–18 м перед воротами носом к въезду и нажмите K. Уберите машину, выйдите и освободите проезд. В первые 8 секунд мойки нажмите E у кассы для бонуса $10. Анимации и выезд задним ходом могут быть неточными.

### Сборка и благодарности

Исходники, инструкции по сборке и лицензии находятся в приложенном архиве LeonidaBusinessEmpire-v0.5.5-prealpha.zip. Автоматические архивы GitHub Source code не содержат плагин.

Проект Kuronamiqp при участии Меня и моего свободного времени :DD. ViceHook SDK — Ethan Aldrich. Идентификаторы и сигнатуры функций взяты из адаптации [GTA VI NativeDB](https://github.com/modpapi/scripthook-vi) для ViceHook ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Благодарности Leonida Voices и Kerosene. Неофициальный проект, не связан с Rockstar Games или Take-Two.


## 🖥️ Тестовая конфигурация / Testing Environment

Игровые тесты предыдущих версий WashLab проводились на **Vodka-RDNA (AMD)** со следующей конфигурацией.

| Компонент | Характеристики |
| --- | --- |
| Процессор | AMD Ryzen 7 5800X3D · 8 ядер, 16 потоков |
| Видеокарта | AMD Radeon RX 9060 XT 16 ГБ |
| Оперативная память | 32 ГБ DDR4 |
| Материнская плата | ASRock B550M Pro4 |
| Разрешение | 1920 × 1080 |
| Платформа | Vodka-RDNA (AMD) |
| Загрузчик модов | ViceHook |
| Версия игры | 1.0.2.1 |

> Мод находится на стадии пре-альфы. Стабильность на других конфигурациях не гарантируется. Если заметите ошибку, укажите характеристики ПК в [Issues](https://github.com/Kuronamiqp/LeonidaBusinessEmpire/issues).

Для сборки запустите `source/build.bat` из командной строки разработчика Visual Studio x64. Для тестов выполните `bash source/test.sh` с Python 3 и компилятором C++17. Контрольная сумма плагина находится в `SHA256SUMS`.

