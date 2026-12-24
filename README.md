# Leonida Business Empire · WashLab

**0.4.1 pre-alpha** · [Kuronamiqp](https://github.com/Kuronamiqp) · Windows x64 · Single-player · Russian interface

Run one outdoor car wash. Hire a washer, watch customers arrive, or take payment yourself for a larger share. A $50 job leaves $35 in the till after wages, or $45 if you work the register. **The till is local to the mod. It cannot transfer money to your game account.** Purchase and hiring are free during testing.

[Download / Скачать ZIP](https://github.com/Kuronamiqp/LeonidaBusinessEmpire/releases/tag/v0.4.1-prealpha) · [Questions and bugs / Вопросы и ошибки](https://github.com/Kuronamiqp/LeonidaBusinessEmpire/issues)

### First visit

1. Back up your save. This build targets game 1.0.2.1 (timestamp 1794606036) with ViceHook installed. The game and loader are separate.
2. Close the game. Copy only `mods/WashLab-v0.4.1.asi` into the mods folder beside ViceHook.dll. Move older WashLab copies and LeonidaBusiness.asi out of mods. Keep WashLab.state and WashLab.state.cash when updating from 0.3.3 or 0.4.0.
3. Wait until you can control your character, then press **F9** to start WashLab. Find the car wash near **X −596, Y 1886, Z 3**. Press **F8** to see distance. On foot, press **E** by the cabinet on the right of the entrance, then **E** at the terminal on the left.
4. Press **F7** near the wash after hiring to enable customers each session and after resuming. If a start is already saved, skip setup. Otherwise stop a sedan facing the entrance 9–18 m away. Press **K** once to save the customer start. Park off to the side, get out and stand clear of the lane. Customers stop outdoors and reverse out.
5. Press **E** at the register during the first eight seconds of washing for the shift bonus. Use **G** while stopped at the washer for your own car between clients. **F9** pauses the mod and cancels an active visit.

### Установка и первый запуск

Сделайте копию сохранения и закройте игру. Нужны Windows x64, сборка 1.0.2.1 и установленный ViceHook. В папку mods рядом с ViceHook.dll скопируйте только WashLab-v0.4.1.asi. Уберите из неё другие версии WashLab и LeonidaBusiness.asi. При обновлении с 0.3.3 или 0.4.0 сохраните WashLab.state и WashLab.state.cash.

- Дождитесь, пока сможете управлять персонажем, и нажмите **F9** для запуска. Координаты мойки **−596, 1886, 3**. Нажмите **F8**, чтобы увидеть расстояние. Пешком подойдите к шкафу справа от ворот и нажмите **E**. У терминала слева нажмите **E** для найма. Покупка и найм пока бесплатны.
- После найма нажмите **F7** у мойки для запуска клиентов. Повторяйте после каждого запуска и выхода из паузы. Только после F7 доступна запись старта. Остановите седан в 9–18 м напротив въезда и нажмите **K**. Если старт уже сохранён, повторять не нужно. Уберите авто в сторону, выйдите и освободите проезд.
- Клиенты моются на улице и уезжают задним ходом. Из $50 в кассе остаётся $35. Нажмите **E** у кассы в первые 8 секунд мойки, чтобы получить $45. Вывод на игровой счёт пока недоступен.
- **G** моет вашу машину между заказами. **F9** ставит мод на паузу и прерывает текущий заказ.

### Test status and feedback

Manual startup, staff, customer arrival, the washing animation and till persistence after restart were observed in one in-game test. Version 0.4.0 crashed during world loading. Manual activation is a workaround and the cause remains unconfirmed. Animation alignment can be off, reversing may drift, and models may repeat. The queue counter includes waiting orders, with one active car at a time.

Questions or bugs? Comment on a matching GitHub Issue or open a new one. Вопросы и ошибки оставляйте в комментариях к Issues. Include the version, what happened and a short clip if possible. Remove personal data from logs.

### Build and credits

Run source/build.bat in an x64 Visual Studio developer prompt. The output is source/WashLab.asi. For offline logic checks run source/test.sh with Bash, Python 3 and a C++17 compiler.

Project by Kuronamiqp with ChatGPT assistance. ViceHook SDK by Ethan Aldrich. Native identifiers and signatures selected from ViceHook's adaptation of [GTA VI NativeDB](https://github.com/modpapi/scripthook-vi) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). See the licenses/ directory inside the release archive for attribution including Leonida Voices and Kerosene. Unofficial project, unaffiliated with Rockstar Games or Take-Two.
