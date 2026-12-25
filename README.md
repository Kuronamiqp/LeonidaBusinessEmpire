# VentureLab

**Your business. Your decisions. Your profit.**

Business and economy expansion mod for GTA VI, formerly known as Leonida Business Empire / WashLab.

[English](#english) · [Русский](#русский) · [Releases / Релизы](https://github.com/Kuronamiqp/LeonidaBusinessEmpire/releases) · [Issues / Ошибки](https://github.com/Kuronamiqp/LeonidaBusinessEmpire/issues)

**💬 [Join the official VentureLab Discord / Наш официальный Discord](https://discord.gg/T8VmaFeTEM)**

> **Latest public build / Последняя публичная сборка:** [WashLab v0.5.5 Pre-alpha](https://github.com/Kuronamiqp/LeonidaBusinessEmpire/releases/tag/v0.5.5-prealpha)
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

### Installation — v0.5.5 pre-alpha

Requirements: Windows x64, single player, game build 1.0.2.1 and ViceHook.

1. Close the game and back up your game save, `WashLab.state` and `WashLab.state.cash`.
2. Download `WashLab-v0.5.5.asi` from the [release assets](https://github.com/Kuronamiqp/LeonidaBusinessEmpire/releases/tag/v0.5.5-prealpha).
3. Remove older WashLab or LeonidaBusiness ASI files and put only the new ASI in `mods` beside `ViceHook.dll`. Preserve the state files.
4. Launch the game and press **F1** for the menu. **F1 → L** switches language. **Page Down** shows the distance to the wash (−596, 1886, 3).
5. On foot, press **E** at the cabinet to the right of the entrance to buy the wash, then **E** at the left terminal to hire. Both actions are free in this pre-alpha.
6. Press **Page Up** near the wash to start orders. **End** pauses the mod. Resume with **F1** and restart orders. **G** washes your own car near the attendant between orders.

**Controls:** F1 → Right opens finance settings. Press J twice within five seconds near the till with F1 open to collect cash. See the [v0.5.5 release notes](https://github.com/Kuronamiqp/LeonidaBusinessEmpire/releases/tag/v0.5.5-prealpha) for further details.

**Testing:** start in No cars mode. A crash was reported in v0.5.0 with customer vehicles enabled, and its cause remains unconfirmed. Eight automated test suites passed for v0.5.5, but in-game verification was pending at publication.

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

### Установка — v0.5.5 Pre-alpha

Требования: Windows x64, одиночная игра версии 1.0.2.1 и ViceHook.

1. Закройте игру и создайте резервные копии сохранения, `WashLab.state` и `WashLab.state.cash`.
2. Скачайте `WashLab-v0.5.5.asi` из раздела [Assets релиза](https://github.com/Kuronamiqp/LeonidaBusinessEmpire/releases/tag/v0.5.5-prealpha).
3. Уберите старые ASI WashLab и LeonidaBusiness. Поместите только новый ASI в папку `mods` рядом с `ViceHook.dll`. Сохраните файлы прогресса.
4. Запустите игру и откройте меню через **F1**. **F1 → L** переключает язык. **Page Down** показывает расстояние до мойки (−596, 1886, 3).
5. Пешком нажмите **E** у шкафа справа от ворот для покупки и **E** у терминала слева для найма. В этой пре-альфе оба действия бесплатны.
6. Нажмите **Page Up** у мойки для запуска заказов. **End** ставит мод на паузу. Возобновите работу через **F1** и снова включите заказы. **G** моет вашу машину рядом с мойщиком между заказами.

**Управление:** F1 → вправо открывает настройки финансов. Для вывода средств подойдите к кассе, откройте F1 и дважды нажмите J в течение пяти секунд. Подробнее в [релизе v0.5.5](https://github.com/Kuronamiqp/LeonidaBusinessEmpire/releases/tag/v0.5.5-prealpha).

**Тестирование:** начните с режима «Без машин». В v0.5.0 наблюдался вылет с включёнными машинами клиентов. Причина пока не подтверждена. В v0.5.5 пройдены восемь наборов автоматических тестов, но на момент публикации проверка в игре ещё предстояла.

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

Report bugs in [Issues](https://github.com/Kuronamiqp/LeonidaBusinessEmpire/issues) with your mod version, PC specs, mode and steps to reproduce. / Указывайте версию мода, характеристики ПК, режим и шаги для воспроизведения ошибки.

## Sources & credits / Исходники и благодарности

The named pre-alpha ZIP in Assets contains the plugin, sources, licenses and SHA256SUMS. GitHub's automatic source archives do not include the plugin. / Архив пре-альфы в Assets содержит плагин, исходники, лицензии и контрольные суммы. Автоматические архивы GitHub не содержат плагин.

Build with `source/build.bat` in a Visual Studio x64 developer prompt. Run `bash source/test.sh` with Python 3 and C++17.

- Author / Автор: [Kuronamiqp](https://github.com/Kuronamiqp) · Discord: `kuronamiqp`
- ViceHook SDK: Ethan Aldrich.
- Native identifiers and signatures / Идентификаторы и сигнатуры: ViceHook adaptation of [GTA VI NativeDB](https://github.com/modpapi/scripthook-vi) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- Thanks to Leonida Voices and Kerosene.

Unofficial project, unaffiliated with Rockstar Games or Take-Two. / Неофициальный проект, не связан с Rockstar Games или Take-Two.
