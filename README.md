![VentureLab banner](./venturelab-banner.png)

# VentureLab

**Your business. Your decisions. Your profit.**

Business and economy expansion mod for GTA VI, formerly known as Leonida Business Empire / WashLab.

[English](#english) · [Русский](#русский) · [Releases / Релизы](https://github.com/Kuronamiqp/VentureLab/releases) · [Issues / Ошибки](https://github.com/Kuronamiqp/VentureLab/issues)

**💬 [Join the official VentureLab Discord / Наш официальный Discord](https://discord.gg/T8VmaFeTEM)**

> **Latest public build / Последняя публичная сборка:** [WashLab v0.5.5 Pre-alpha](https://github.com/Kuronamiqp/VentureLab/releases/tag/v0.5.5-prealpha)
> 
> **VentureLab v1.0** — in development / в разработке.

## English

VentureLab expands business ownership and management in Leonida. Our first business is **WashLab**, a car wash. Other industries are planned for future updates.

### Available in the public pre-alpha

- Car wash ownership, employee hiring and customer orders.
- Adjustable prices, wages and order intervals.
- Background income, payroll, cash withdrawals, daily sales and tips.
- English and Russian interfaces.
- Experimental customer vehicles.

### Roadmap

| Stage | Status |
| --- | --- |
| WashLab upgrades, loyalty programs and branches | In development |
| Gas stations, repair shops, coffee shops and retail | Planned |
| Dynamic pricing, reputation, marketing and employee progression | Planned |
| Real estate, logistics and centralized management | Long-term plans |

Plans may change as development continues.

### Installation (first-time setup)

**Requirements:** Windows x64, offline single-player, a compatible game build (v1.0.2.1 for v0.5.5) and [ViceHook](https://github.com/0x000NULL/vicehook).

1. Close the game.
2. If ViceHook is not installed, download a compatible Windows x64 version from its [official releases](https://github.com/0x000NULL/vicehook/releases) and follow the [official installation guide](https://projects.ethanaldrich.net/gta6-modding/install-vicehook.txt.html).
3. Download the VentureLab/WashLab `.asi` file from **Assets** in the [latest available release](https://github.com/Kuronamiqp/VentureLab/releases).
4. Place the `.asi` file in the game's `mods` folder next to `ViceHook.dll`.
5. Launch the game and open the mod menu (F1 in v0.5.5).

### Updating an existing installation

1. Close the game and back up your game saves and mod progress files (including `WashLab.state` and `WashLab.state.cash` if present).
2. Download the new release and read its release notes for version-specific requirements.
3. Remove or move out only the previous VentureLab/WashLab/LeonidaBusiness `.asi` file. Keep ViceHook, other mods and progress files.
4. Copy the new `.asi` into `mods` and launch the game. Do not keep multiple versions of the plugin installed.

### Getting started & controls (v0.5.5)

- **F1** — mod menu; **F1 → L** — switch language.
- **Page Down** — distance to the car wash (−596, 1886, 3).
- On foot, press **E** at the cabinet to the right of the entrance to purchase the wash, then **E** at the left terminal to hire an employee. Both actions are free in this pre-alpha.
- **Page Up** — start orders near the wash; **End** — pause. Resume with **F1** and restart orders.
- **G** — wash your own car near the attendant between orders.
- **F1 → Right** — finance settings. To collect cash, open F1 near the till and press **J** twice within five seconds.

For details and changes in newer versions, see the [release notes](https://github.com/Kuronamiqp/VentureLab/releases).

### Known issues & testing

Start in No cars mode in v0.5.5. A crash was reported in v0.5.0 with customer vehicles enabled, and its cause remains unconfirmed. Eight automated test suites passed for v0.5.5, but in-game verification was pending at publication.

## Русский

VentureLab расширяет возможности ведения бизнеса и управления предприятиями в Леониде. Наш первый бизнес — **WashLab**, автомойка. Остальные направления планируется добавить в будущих обновлениях.

### Доступно в публичной пре-альфе

- Покупка автомойки, найм сотрудников и обслуживание клиентов.
- Настройка цен, зарплат и интервалов между заказами.
- Пассивный заработок, выплата зарплат, вывод средств, статистика выручки и чаевых.
- Русский и английский языки интерфейса.
- Экспериментальный режим с машинами клиентов.

### Планы развития

| Этап | Статус |
| --- | --- |
| Улучшения WashLab, программы лояльности и филиалы | В разработке |
| Заправки, автосервисы, кофейни и магазины | Запланировано |
| Динамические цены, репутация, маркетинг и развитие сотрудников | Запланировано |
| Недвижимость, логистика и единое управление бизнесами | Долгосрочные планы |

Планы могут меняться в ходе разработки.

### Установка с нуля

**Требования:** Windows x64, одиночный режим без онлайна, совместимая версия игры (v1.0.2.1 для v0.5.5) и [ViceHook](https://github.com/0x000NULL/vicehook).

1. Закройте игру.
2. Если ViceHook ещё не установлен, скачайте совместимую версию для Windows x64 из его [официальных релизов](https://github.com/0x000NULL/vicehook/releases) и установите по [официальной инструкции](https://projects.ethanaldrich.net/gta6-modding/install-vicehook.txt.html).
3. Скачайте файл `.asi` VentureLab/WashLab из раздела **Assets** в нашем [последнем доступном релизе](https://github.com/Kuronamiqp/VentureLab/releases).
4. Поместите файл `.asi` в папку `mods` игры рядом с `ViceHook.dll`.
5. Запустите игру и откройте меню мода (клавиша F1 в v0.5.5).

### Обновление установленного мода

1. Закройте игру и создайте резервные копии сохранений игры и файлов прогресса мода (включая `WashLab.state` и `WashLab.state.cash`, если они есть).
2. Скачайте новую версию и ознакомьтесь с примечаниями к релизу.
3. Уберите из папки только старый файл `.asi` VentureLab/WashLab/LeonidaBusiness. Не удаляйте ViceHook, другие моды и файлы прогресса.
4. Поместите новый `.asi` в папку `mods` и запустите игру. Не оставляйте несколько версий плагина одновременно.

### Первые шаги и управление (v0.5.5)

- **F1** — меню мода; **F1 → L** — смена языка.
- **Page Down** — расстояние до автомойки (−596, 1886, 3).
- Пешком нажмите **E** у шкафа справа от ворот для покупки мойки, затем **E** у терминала слева для найма сотрудника. В этой пре-альфе оба действия бесплатны.
- **Page Up** — запуск заказов у мойки; **End** — пауза. Возобновите работу через **F1** и снова включите заказы.
- **G** — мойка собственного автомобиля рядом с мойщиком между заказами.
- **F1 → вправо** — настройки финансов. Для вывода средств подойдите к кассе, откройте F1 и дважды нажмите **J** в течение пяти секунд.

Подробности и изменения в новых версиях смотрите в [описаниях релизов](https://github.com/Kuronamiqp/VentureLab/releases).

### Известные проблемы и тестирование

В v0.5.5 начните с режима «Без машин». В v0.5.0 наблюдался вылет с включёнными машинами клиентов. Причина пока не подтверждена. В v0.5.5 пройдены восемь наборов автоматических тестов, но на момент публикации проверка в игре ещё предстояла.

## Testing environment / Тестовая конфигурация

Earlier builds / Предыдущие сборки:

| Component / Компонент | Configuration / Конфигурация |
| --- | --- |
| CPU | AMD Ryzen 7 5800X3D |
| GPU | Radeon RX 9060 XT 16 GB |
| RAM | 32 GB DDR4 |
| Motherboard | ASRock B550M Pro4 |
| Resolution | 1920 × 1080 |
| Platform | Vodka-RDNA (AMD) |
| Mod loader | ViceHook |
| Game build | 1.0.2.1 |

Stability may vary. / Стабильность на других конфигурациях может отличаться.

Report bugs in [Issues](https://github.com/Kuronamiqp/VentureLab/issues) with your mod version, PC specs, mode and steps to reproduce. / Указывайте версию мода, характеристики ПК, режим и шаги для воспроизведения ошибки.

## Sources & credits / Исходники и благодарности

The named pre-alpha ZIP in Assets contains the plugin, sources, licenses and SHA256SUMS. GitHub's automatic source archives do not include the plugin. / Архив пре-альфы в Assets содержит плагин, исходники, лицензии и контрольные суммы. Автоматические архивы GitHub не содержат плагин.

Build with `source/build.bat` in a Visual Studio x64 developer prompt. Run `bash source/test.sh` with Python 3 and C++17.

- Author / Автор: [Kuronamiqp](https://github.com/Kuronamiqp) · Discord: `kuronamiqp`
- [ViceHook SDK](https://github.com/0x000NULL/vicehook): Ethan Aldrich.
- Native identifiers and signatures / Идентификаторы и сигнатуры: ViceHook adaptation of [GTA VI NativeDB](https://github.com/modpapi/scripthook-vi) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- Thanks to Leonida Voices and Kerosene.

Unofficial project, unaffiliated with Rockstar Games or Take-Two. / Неофициальный проект, не связан с Rockstar Games или Take-Two.
