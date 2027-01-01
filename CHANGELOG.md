# История версий

## 0.0.9.60 · [Текущая сборка](README.md)

Все 16 моделей оружия и совместимые с ними модификации открыты с первого запуска. Покупки и повышение звания не требуются. В захвате и сетевой игре у каждой стороны свой набор оружия. В свободном режиме доступен весь каталог.

# Предыдущие сборки

## 0.0.9.59

[Windows x64](https://raw.githubusercontent.com/PinCerf/Frontline_pub/abe7fed9d9477d08aca2ce6b2bfe733a6759a5bf/Frontline-1944-Rust-Windows-x64.zip) · [Mac Apple Silicon](https://raw.githubusercontent.com/PinCerf/Frontline_pub/abe7fed9d9477d08aca2ce6b2bfe733a6759a5bf/Frontline-1944-Rust-Mac-Apple-Silicon.zip)

Единственная активная карта — «Депо». В сетевом режиме сглажено движение ГАЗ-67 и камеры от первого и третьего лица. Оптимизированы проверки столкновений с далёкими препятствиями.

## 0.0.9.58

[Windows x64](https://raw.githubusercontent.com/PinCerf/Frontline_pub/3d47c5a7eefa27784baa8ff9acfb9f10ce1ab157/Frontline-1944-Rust-Windows-x64.zip) · [Mac Apple Silicon](https://raw.githubusercontent.com/PinCerf/Frontline_pub/3d47c5a7eefa27784baa8ff9acfb9f10ce1ab157/Frontline-1944-Rust-Mac-Apple-Silicon.zip)

- Германия обозначена синим, СССР — красным. Цвета точек захвата, тактической карты и команд в интерфейсе совпадают.

## 0.0.9.57

[Windows x64](https://raw.githubusercontent.com/PinCerf/Frontline_pub/e0f7ebc918ea800512047c964db925464202aec2/Frontline-1944-Rust-Windows-x64.zip) · [Mac Apple Silicon](https://raw.githubusercontent.com/PinCerf/Frontline_pub/e0f7ebc918ea800512047c964db925464202aec2/Frontline-1944-Rust-Mac-Apple-Silicon.zip)

- Лечение и расход аптечки происходят только после завершения двухсекундной анимации.
- Повторные нажатия во время лечения игнорируются. При смене оружия лечение отменяется без расхода аптечки.

## 0.0.9.56

[Windows x64](https://raw.githubusercontent.com/PinCerf/Frontline_pub/63ff9e5a48c96f2b0dc0df55d6b9c6ad71b262c0/Frontline-1944-Rust-Windows-x64.zip) · [Mac Apple Silicon](https://raw.githubusercontent.com/PinCerf/Frontline_pub/63ff9e5a48c96f2b0dc0df55d6b9c6ad71b262c0/Frontline-1944-Rust-Mac-Apple-Silicon.zip)

- У каждой базы на всех четырёх картах появился ГАЗ-67. Каждые 30 секунд пустая машина возвращается на базу. Занятая остаётся на месте. Для сетевой игры с машинами требуется обновлённый сервер.
- Из промежуточной версии 0.0.9.55 вошли обмен оружия по E, начисление XP и кредитов после матча, линейная чувствительность мыши и отключаемое ускорение.

## 0.0.9.54

[Windows x64](https://raw.githubusercontent.com/PinCerf/Frontline_pub/2e2ec02e5cb11fa8c88bc5f4232ac2283372349b/Frontline-1944-Rust-Windows-x64.zip) · [Mac Apple Silicon](https://raw.githubusercontent.com/PinCerf/Frontline_pub/2e2ec02e5cb11fa8c88bc5f4232ac2283372349b/Frontline-1944-Rust-Mac-Apple-Silicon.zip)

- Фоновый запуск без окна подтверждения, автоматический выход после закрытия вкладок.
- Пинг в правом нижнем углу сетевого матча.

## 0.0.9.53 · Первая публичная тестовая сборка

[Windows x64](https://raw.githubusercontent.com/PinCerf/Frontline_pub/3559daeea97426cfe90a6dd1d96a82e4f9c02562/Frontline-1944-Rust-Windows-x64.zip) · [Mac Apple Silicon](https://raw.githubusercontent.com/PinCerf/Frontline_pub/3559daeea97426cfe90a6dd1d96a82e4f9c02562/Frontline-1944-Rust-Mac-Apple-Silicon.zip)

- Автономный загрузчик на Rust для Windows x64 и macOS Apple Silicon.
- 183 файла клиента встроены в приложение.
- Сетевой режим 10 на 10 с заменой ботов игроками.
- Карты Депо, Аэродром, Лес и Полигон.
