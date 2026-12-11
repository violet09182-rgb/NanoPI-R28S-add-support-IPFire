# Аудит U-Boot RK3528 и оценка возможности backport на 2024.10 для NanoPi R28S в IPFire 2.x

**Дата:** 2026-12-10
**Ветка IPFire:** `bionic/nanopi-r28s` (база `01770bf`, HEAD `9735c93`)
**Исходники IPFire не изменялись на этом этапе.**
Все артефакты аудита: `I:\NanoPI\work\tools\uboot-audit\`, `I:\NanoPI\work\tools\uboot-v2024.10\` (depth-1 clone тега v2024.10), `I:\NanoPI\work\tools\uboot-2026.10-queue\u-boot-rockchip-WIP-20260709\` (архив пользователя), `I:\NanoPI\work\upstream-patches\openwrt-uboot\`.

Статусы выводов: `CONFIRMED` (проверено в исходниках/Git/командах), `SOURCE INFERRED` (вывод из исходников), `NOT VERIFIED` (недостаточно доказательств), `BLOCKED`, `HARDWARE NOT TESTED`.

---

## 1. Цель аудита

Установить:

1. Подтверждены ли шесть коммитов серии NanoPi R28S в официальном репозитории сопровождающего U-Boot Rockchip и в какой ветке.
2. Каково фактическое содержимое этих коммитов и их зависимости.
3. Насколько U-Boot 2024.10 (используется IPFire, `lfs/u-boot` VER=2024.10) далёк от поддержки RK3528.
4. Что требуется для загрузочной цепочки R28S (SPL/TPL/BL31, внешние бинарники, лицензия).
5. Сравнить три варианта интеграции в IPFire и дать рекомендацию.

## 2. Исследованные репозитории и версии

| Ресурс | Идентификация | Способ доступа |
|---|---|---|
| Официальный репозиторий сопровождающего | `git.u-boot-project.org/u-boot/custodians/u-boot-rockchip.git`, ветка `u-boot-rockchip-2027.04` | GitLab REST API (прямой `git clone` нестабилен на этой сети; API работает) |
| Основной U-Boot | GitHub-зеркало `github.com/u-boot/u-boot` (официальный main размещён на source.denx.de; проект `u-boot/u-boot` на git.u-boot-project.org отсутствует — проверено, `404 Project Not Found`) | raw/API |
| U-Boot v2024.10 | `work/tools/uboot-v2024.10`, depth-1 clone тега `v2024.10` (`f919c3a8 Prepare v2024.10`) | git clone |
| Архив пользователя | `u-boot-rockchip-WIP-20260709.zip`, snapshot `b5deaa71fbe5...` = HEAD очереди `u-boot-rockchip-2026.10-20260710` (VERSION 2026.07, июль 2026) | распакован ранее |
| OpenWrt | `openwrt/openwrt@0f69353f852b` (2026-12-07, "rockchip: add support for FriendlyARM NanoPi R28S") | GitHub API/raw |
| rkbin | `rockchip-linux/rkbin@74213af1e952...` (pin OpenWrt, 2025-06-13) | GitHub API/raw |
| ATF | `ARM-software/arm-trusted-firmware` теги `v2.12`, `v2.15.0` | GitHub API |

### 2.1. Расхождение с архивом пользователя (зафиксировано по правилу «противоречие — выясни причину»)

Пользователь предоставил архив `u-boot-rockchip-WIP-20260709.zip` как «исходники нужной версии». Фактически:

- Архив = snapshot коммита `b5deaa71fbe543d11644b6235d466b252587641f` (ZIP comment), это HEAD очереди `u-boot-rockchip-2026.10-20260710` (июль 2026), а не ветка `u-boot-rockchip-2027.04`.
- `commits.txt` содержит 7 коммитов этой июльской очереди (9Tripod X3568 v4, Jaguar NVMe PERSTN, clang fix rk3528.c, LinkEase EasePi R1 и др.). **Шести R28S-коммитов в архиве нет** — они применены 2026-11-10 в ветку `u-boot-rockchip-2027.04`, на 4 месяца позже.
- В архиве есть полноценная SoC-база RK3528 и плата NanoPi Zero2, но нет R28S (подтверждено повторной проверкой: `grep rk3528 drivers/mmc/rockchip_sdhci.c` → native match есть; `ls arch/arm/dts | grep nanopi` → только zero2; `board/friendlyelec/` отсутствует).
- Вывод: архив полезен как reference-снимок SoC-поддержки на июль 2026, но для R28S-серии требуется ветка `u-boot-rockchip-2027.04`, содержимое которой аудировано ниже через GitLab API.

Статус: `CONFIRMED`.

## 3. Подтверждение шести upstream-коммитов

Все шесть SHA подтверждены в официальном репозитории сопровождающего (`git.u-boot-project.org`, проект `u-boot/custodians/u-boot-rockchip`):

- `GET /api/v4/projects/u-boot%2Fcustodians%2Fu-boot-rockchip/repository/commits/<sha>` → **HTTP 200 для всех шести** (файлы `work/tools/uboot-audit/commit-<sha>.json`).
- Все шесть входят в историю ветки `u-boot-rockchip-2027.04` (позиции 46–51 от HEAD в `hist-1.json`).
- HEAD ветки: `40393084b930d7ed5dcecf7952cea06b9006df68` (2026-11-16, "clk: rockchip: rk3576: Use correct mask for UART1 parent clock").

Порядок в истории (снизу вверх, oldest→newest), единая последовательная серия от 2026-11-10T16:48:

| # | SHA (полный) | Заголовок | Parent |
|---|---|---|---|
| 1 | `5949dc67a319cf7330312cf8a494e474a841efc8` | dt-bindings: arm: rockchip: Add FriendlyElec NanoPi R28S | `8d17a5c5be93` |
| 2 | `e0eeca5960f0ecf9e056dd9a01f398d68a02d16e` | arm64: dts: rockchip: Split out the common NanoPi RK3528 parts | `5949dc67...` |
| 3 | `fa7e4782468fbfa95dee2b21abde5cd86810a927` | arm64: dts: rockchip: Add devicetree for the FriendlyElec NanoPi R28S | `e0eeca59...` |
| 4 | `fff001a5d389facb25e999ed683e8426d51e5f51` | rockchip: rk3528: Split out common NanoPi u-boot.dtsi | `fa7e4782...` |
| 5 | `3ad7bc377887f87ef917f4c9bd790d70d37f90c8` | board: rockchip: Add common NanoPi RK3528 board target | `fff001a5...` |
| 6 | `28d923fc96438291c20658cde27452ceea124870` | board: rockchip: Add FriendlyElec NanoPi R28S | `3ad7bc37...` |

База серии: `8d17a5c5be93` ("rockchip: doc: add notes section", 2026-11-10). Автор всех шести: 安容 <HystericalDragons@proton.me>; maintainer платы — Jonas Karlman.

Три SHA из OpenWrt-заголовков (`15dedffc7456...`, `e11b3c092128...`, `adf01f2d2ddc...`) — это более ранняя версия той же серии (от 2026-11-03), не совпадающая с применёнными SHA. Это разные ревизии патчей, а не противоречие (см. раздел 11).

Статус: `CONFIRMED`.

## 4. Ветка сопровождающего vs master vs релизы

Проверки GitHub-зеркала `u-boot/u-boot` и GitLab API:

| Проверка | Результат | Статус |
|---|---|---|
| `rk3528-nanopi-r28s.dts` в master зеркала | 404 | CONFIRMED (отсутствует) |
| `rk3528-nanopi.dtsi` в master/v2026.07/v2026.10 | 404 | CONFIRMED |
| `configs/nanopi-r28s-rk3528_defconfig` в master | 404 | CONFIRMED |
| `board/friendlyelec/nanopi-rk3528/nanopi-rk3528.c` в master | 404 | CONFIRMED |
| Коммиты `fa7e4782...`/`28d923fc...` в основном репозитории | 404 через GitLab API основного репо (проект не найден); в GitHub-зеркале файлы серии отсутствуют | CONFIRMED (в mainline нет) |
| `nanopi-zero2-rk3528_defconfig` | впервые в v2026.07; есть в v2026.10/master (проверено ранее) | CONFIRMED |
| `generic-rk3528_defconfig` | впервые в v2025.07 (проверено ранее); initial RK3528 SoC support — коммит `5ad65cae8658` (2025-04-23, "arch: arm: rockchip: Add initial support for RK3528"), проверено через GitHub API (`commits?path=arch/arm/mach-rockchip/rk3528/clk_rk3528.c`, единственный коммит создания файла) | CONFIRMED |

Разграничение:

- **Очередь сопровождающего** (`u-boot-rockchip-2027.04`): шесть R28S-коммитов применены 2026-11-16 (по сообщению Quentin Schulz; фактическое присутствие в истории ветки подтверждено).
- **Mainline/master**: R28S-коммитов нет. Называть серию «mainline» нельзя.
- **Релизы**: последний релиз v2026.10 (2026-10) не может содержать коммиты от 2026-11-10. R28S не входит ни в один выпущенный релиз U-Boot. Минимальная версия с SoC-базой RK3528 — v2025.07; с платой NanoPi Zero2 — v2026.07.

Статус: `CONFIRMED` (отсутствие в master/релизах); дата «применения» 2026-11-16 — из сообщения сопровождающего, косвенно согласуется с датами коммитов.

## 5. Разбор шести коммитов

Полные диффы: `work/tools/uboot-audit/series-diffs.txt` (26 759 байт, сгенерирован из GitLab API `commits/<sha>/diff`).

### 5.1. `5949dc67` — dt-bindings

Файл: `dts/upstream/Bindings/arm/rockchip.yaml` (+7/−5). Объединяет `friendlyarm,nanopi-r28s` и `friendlyarm,nanopi-zero2` в единую группу «NanoPi RK3528 series» с `rockchip,rk3528`. Переносит существующую запись Zero2.
Зависимости: наличие в bindings уже записи `friendlyarm,nanopi-zero2`/`rockchip,rk3528` (появилась вместе с платой Zero2, ≤ v2026.07).
Самостоятельный перенос: да, но бессмысленен без DTS платы.

### 5.2. `e0eeca59` — split общего Linux DTS

Создаёт `dts/upstream/src/arm64/rockchip/rk3528-nanopi.dtsi` (291 строка): aliases, chosen, adc-keys (MASK), leds (led-0 heartbeat + `led1`-заготовка), все fixed/pwm/gpio-регуляторы (vdd_arm/vdd_logic через PWM-регуляторы!), gmac1 `rgmii-id` + PHY reset GPIO, hym8563 RTC, sdhci (eMMC 8-bit HS200) и sdmmc (microSD 4-bit SDR104) с supplies, saradc, uart0, pinctrl. `rk3528-nanopi-zero2.dts` сокращается до части, отличной от общего.
Зависимости: существующий `rk3528-nanopi-zero2.dts` (≤ v2026.07) и `rk3528.dtsi` с узлами gmac1/sdhci/sdmmc/saradc/pwm1/pwm2/i2c1/mdio1.

### 5.3. `fa7e4782` — Linux DTS NanoPi R28S

Новый `rk3528-nanopi-r28s.dts` (160 строк), include `rk3528-nanopi.dtsi`:

- `compatible = "friendlyarm,nanopi-r28s", "rockchip,rk3528"`;
- gpio-keys USER (gpio4 PB2), led-2 LAN (gpio4 PB3), led1 → WAN;
- `&pcie` (PERSTN gpio4 PC0, vpcie3v3) — PCIe LAN RTL8111H;
- `&sdio0` + `mmc-pwrseq-simple` (reset gpio1 PC2) — WiFi AIC8800D80;
- `&uart2` (аппаратный debug UART, m1, RTS/CTS);
- **`&usb_host0_xhci`, `&usb2phy`, `&usb2phy_otg`** — USB 2.0 OTG Type-C;
- `&combphy`.

**Критическая зависимость:** узлы `usb2phy`/`usb2phy_otg`/`usb_host0_xhci` отсутствуют и в `rk3528.dtsi` Linux 6.18.67 (`work/tools/k618-full/.../rk3528.dtsi` — grep: только `qos_usb2host`/`qos_usb3otg`), и в rk3528.dtsi архива июля 2026. Это подтверждено и сообщением OpenWrt: «v6.18 lacks the USB nodes upstream has» — узлы появились в dts/upstream из более нового ядра (в OpenWrt backport из «v7.4»; для U-Boot 2026.10 их отдельно добавляет патч `001-02-v2027.01-...Add-USB-nodes-for-RK3528.patch`). Значит серия `fa7e4782` опирается на более свежую синхронизацию dts/upstream, чем 6.18/июль-2026.
Перенос на базу без USB-узлов потребует либо доработки DTS (убрать USB-секции), либо применения аналога 001-02.

### 5.4. `fff001a5` — split общего U-Boot DTSI

Создаёт `arch/arm/dts/rk3528-nanopi-u-boot.dtsi` (include `rk3528-u-boot.dtsi` + `regulator-init-microvolt` для vdd_arm/vdd_logic); `rk3528-nanopi-zero2-u-boot.dtsi` становится обёрткой. Обновляет `arch/arm/mach-rockchip/rk3528/MAINTAINERS`.
Зависимости: `rk3528-nanopi-zero2-u-boot.dtsi` и `rk3528-u-boot.dtsi` (≤ v2026.07).

### 5.5. `3ad7bc37` — общий board target NanoPi RK3528

Новый `board/friendlyelec/nanopi-rk3528/` (Kconfig/Makefile/MAINTAINERS + `nanopi-rk3528.c`, 59 строк):

- `TARGET_NANOPI_RK3528`; `select ADC`, `select SPL_ADC` (SPL_ADC: `drivers/adc/Kconfig:15`, depends on SPL_DM);
- определение модели платы: `adc_channel_single_shot("adc@ffae0000", 2, &val)` — SARADC channel 2 (HW_ID-делитель), узел `saradc: adc@ffae0000` есть в rk3528.dtsi (строка 986 архива);
- драйвер `rockchip-saradc.c` имеет `rk3528_saradc_data` и compatible `rockchip,rk3528-saradc` (строки 342/365 архива) и поддержку `vdd_microvolts` pdata (строки 262–281) — используется свойством `vdd-microvolts = <1800000>`, добавленным в этот же коммит в `rk3528-nanopi-u-boot.dtsi`;
- `rk_board_late_init()` выставляет `fdtfile`; `board_fit_config_name_match()` фильтрует FIT-конфигурации;
- в `rk3528-nanopi-u-boot.dtsi` добавлено `&saradc { bootph-pre-ram; vdd-microvolts = <1800000>; }` — ADC доступен в SPL до DRAM;
- перенесён блок NANOPI-ZERO2-RK3528 из SoC-MAINTAINERS в board-MAINTAINERS;
- в `nanopi-zero2-rk3528_defconfig` добавлен `CONFIG_TARGET_NANOPI_RK3528=y`.

Обработка ошибок ADC: `get_board_model()` возвращает `NULL` при ошибке чтения или непопадании в диапазон → `fdtfile` не выставляется, а `board_fit_config_name_match()` возвращает `-EINVAL` для всех имён → **выбор FIT-конфигурации в SPL провалится, fallback-DTB не предусмотрен**. Плата не загрузится «вслепую»; при ошибке определения модели требуется ручной env.
Таблица HW_ID на этом шаге: только Zero2 `{82, 150}`.
Зависимости: `fff001a5` (правит созданный им dtsi), SARADC rk3528 в драйвере и dtsi.

### 5.6. `28d923fc` — R28S в общем target

- В таблицу HW_ID добавлен диапазон `{212, 274} → "rockchip/rk3528-nanopi-r28s.dtb"` (источник: vendor U-Boot hwrev.c FriendlyElec, по comment в коде);
- `CONFIG_OF_LIST="rockchip/rk3528-nanopi-zero2 rockchip/rk3528-nanopi-r28s"` — один образ с двумя DTB;
- `CONFIG_BUTTON_GPIO=y`;
- новый `rk3528-nanopi-r28s-u-boot.dtsi` (обёртка над общим);
- MAINTAINERS/Kconfig/doc обновлены.
Зависимости: `3ad7bc37` (board-код), `fa7e4782` (DTB в OF_LIST).

### 5.7. Итог по серии

Шесть коммитов — чисто board/DTS-слой. **Сами по себе они не несут SoC-поддержки RK3528.** Они полностью самодостаточны только на базе, где уже есть: RK3528 SoC (mach/clk/pinctrl/reset/sdram), dwcmshc rk3528_data, gmac rk3528 ops, saradc rk3528, плата NanoPi Zero2 (DTS + u-boot.dtsi + defconfig), и (для `fa7e4782`) USB-узлы rk3528 в dts/upstream.

## 6. Граф зависимостей

```
[SoC-база RK3528]  5ad65cae8658 (2025-04-23, первый релиз v2025.07)
   ├─ arch/arm/mach-rockchip/rk3528/ (cru/clk/syscon/boot_mode)
   ├─ drivers/clk/rockchip/clk_rk3528.c
   ├─ drivers/pinctrl/rockchip/pinctrl-rk3528.c
   ├─ drivers/reset/rst-rk3528.c
   ├─ drivers/ram/rockchip/sdram_rk3528.c  (только size info; DDR init = внешний TPL)
   ├─ drivers/mmc/rockchip_sdhci.c: rk3528_data, match "rockchip,rk3528-dwcmshc"
   ├─ drivers/net/dwc_eth_qos_rockchip.c: rk3528 ops, match "rockchip,rk3528-gmac"
   ├─ drivers/phy/rockchip/: inno-usb2, naneng-combphy (rk3528 config)
   ├─ drivers/usb/dwc3/dwc3-generic.c: match "rockchip,rk3528-dwc3"
   └─ drivers/adc/rockchip-saradc.c: rk3528_saradc_data + vdd_microvolts pdata
              │
[NanoPi Zero2]  (первый релиз v2026.07)
   ├─ configs/nanopi-zero2-rk3528_defconfig
   ├─ dts/upstream/.../rk3528-nanopi-zero2.dts
   └─ arch/arm/dts/rk3528-nanopi-zero2-u-boot.dtsi
              │
[dts/upstream sync с USB-узлами rk3528]  (после Linux 6.18; в OpenWrt для базы 2026.10 — патч 001-02)
              │
   5949dc67 (bindings)
        └──► e0eeca59 (split Linux DTS)
                  └──► fa7e4782 (R28S DTS) ──uses──► USB-узлы из sync
   fff001a5 (split u-boot.dtsi; зависит от zero2-u-boot.dtsi)
        └──► 3ad7bc37 (общий board target; зависит от fff001a5 + SARADC rk3528 + SPL_ADC)
                  └──► 28d923fc (R28S board; зависит от 3ad7bc37 + DTB из fa7e4782)
```

Вертикальная цепочка обязательна: 1→2→3 и 4→5→6; между ветвями DTS и board-слоя жёсткого порядка нет, но 6 требует и 3, и 5.

## 7. Сравнение U-Boot 2024.10 / 2026.07 / 2026.10 / Rockchip 2027.04

Все строки таблицы проверены командами (см. раздел 16):

| Компонент | 2024.10 | 2026.07 (архив) | 2026.10 (релиз/очередь) | Rockchip 2027.04 (queue) | Backport required для R28S |
|---|---|---|---|---|---|
| RK3528 SoC (mach-rockchip/rk3528) | **НЕТ** (каталог отсутствует) | ЕСТЬ | ЕСТЬ | ЕСТЬ | Да, целиком (с 5ad65cae8658, 2025-04) |
| Clock/reset (clk_rk3528, rst-rk3528, cru_rk3528.h) | НЕТ (grep rk3528 в drivers: 0 файлов) | ЕСТЬ | ЕСТЬ | ЕСТЬ | Да |
| Pin control (pinctrl-rk3528.c) | НЕТ | ЕСТЬ (273 строки) | ЕСТЬ | ЕСТЬ | Да |
| SDRAM info (sdram_rk3528.c) | НЕТ | ЕСТЬ (только size; DDR — внешний TPL) | ЕСТЬ | ЕСТЬ | Да |
| SARADC (rk3528_saradc_data, vdd-microvolts) | НЕТ (только rk3588-saradc, `rockchip-saradc.c:354`) | ЕСТЬ | ЕСТЬ | ЕСТЬ | Да (нужен board detection) |
| MMC (rk3528_data в rockchip_sdhci.c) | НЕТ (только rk3568/rk3588, `rockchip_sdhci.c:674,678`) | ЕСТЬ (native match `rockchip,rk3528-dwcmshc`) | ЕСТЬ | ЕСТЬ | Да |
| GMAC (dwc_eth_qos_rockchip.c rk3528 ops) | НЕТ (файл есть, rk3528 ops нет) | ЕСТЬ (`rk3528-gmac` match, RGMII ops) | ЕСТЬ | ЕСТЬ | Да |
| USB PHY/DWC3 (rk3528 matches) | НЕТ | ЕСТЬ (drivers) | ЕСТЬ | ЕСТЬ | Да |
| USB-узлы в rk3528.dtsi | НЕТ | **НЕТ** (только QoS) | нет (добавляются патчем 001-02 OpenWrt) | ЕСТЬ (sync) | Да — через 001-02 или sync |
| SPL/TPL инфраструктура (binman rockchip, ROCKCHIP_EXTERNAL_TPL) | ЧАСТИЧНО (rockchip_tpl.py есть; rk3528 path нет) | ЕСТЬ | ЕСТЬ | ЕСТЬ | Да, в составе SoC-базы |
| generic-rk3528_defconfig | НЕТ | ЕСТЬ (с v2025.07) | ЕСТЬ | ЕСТЬ | — |
| NanoPi Zero2 (defconfig+DTS+u-boot.dtsi) | НЕТ | ЕСТЬ (впервые v2026.07) | ЕСТЬ | ЕСТЬ | Да |
| board/friendlyelec/nanopi-rk3528 (общий target) | НЕТ | НЕТ | НЕТ | **ЕСТЬ** (`3ad7bc37`) | Да (патч 002-05) |
| NanoPi R28S (DTS/defconfig-изменения/board) | НЕТ | НЕТ | НЕТ | **ЕСТЬ** (`fa7e4782`, `28d923fc`) | Да (патчи 002-01…002-06) |
| EFI loader / BOOTAA64.EFI fallback | ЕСТЬ (общая инфраструктура) | ЕСТЬ | ЕСТЬ | ЕСТЬ | Нет (совместимо с IPFire-разметкой; см. отчёт по архиву, раздел 11) |

Доказательная база по 2024.10 (`work/tools/uboot-v2024.10`, commit `f919c3a8`):

- `arch/arm/mach-rockchip/` — нет каталога `rk3528/` (ls: px30, rk3036…rk3568, rk3588, rv1108, rv1126);
- `configs/` — ни одного `*rk3528*` defconfig;
- `dts/upstream/src/arm64/rockchip/` — нет `rk3528*.dts*` (есть rk3566/rk3568/rk3588);
- `grep -l rk3528 drivers/clk/rockchip drivers/pinctrl/rockchip drivers/reset drivers/mmc drivers/net drivers/ram/rockchip` → 0 совпадений;
- `drivers/adc/rockchip-saradc.c` — только rk3588-saradc;
- `drivers/mmc/rockchip_sdhci.c:674-678` — только rk3568/rk3588 dwcmshc.

Вывод: **в U-Boot 2024.10 нет ни одного компонента RK3528**. Backport «шести коммитов» на 2024.10 невозможен — сначала требуется перенос ~1.5 лет upstream-разработки SoC-поддержки (апрель 2025 → июль 2026+).

## 8. Недостающие компоненты RK3528 в U-Boot 2024.10

Полный минимальный набор (по составу архива, раздел 3.1 отчёта по архиву):

1. `arch/arm/mach-rockchip/rk3528/` (rk3528.c, clk_rk3528.c, syscon_rk3528.c, Kconfig, Makefile) + `arch/arm/include/asm/arch-rockchip/cru_rk3528.h`, `arch-rk3528/boot0.h`, `gpio.h`;
2. `drivers/clk/rockchip/clk_rk3528.c` (~1755 строк);
3. `drivers/pinctrl/rockchip/pinctrl-rk3528.c`;
4. `drivers/reset/rst-rk3528.c`;
5. `drivers/ram/rockchip/sdram_rk3528.c`;
6. rk3528-ветки в: `rockchip_sdhci.c`, `dwc_eth_qos_rockchip.c`, `phy-rockchip-inno-usb2.c`, `phy-rockchip-naneng-combphy.c`, `dwc3-generic.c`, `rockchip-saradc.c`, GRF/syscon;
7. `rk3528.dtsi`, `rk3528-pinctrl.dtsi`, `rk3528-u-boot.dtsi` (+ USB-узлы);
8. Kconfig `ROCKCHIP_RK3528` с полным SPL-набором;
9. плата Zero2 + board target + R28S (шесть коммитов серии).

Это не «минимальный набор файлов», а перенос подсистемы. Оценка объёма по архиву: >2500 строк новых C-кода SoC-слоя плюс DTS/bindings, плюс неизбежные конфликты API 2024.10↔2026.x в общих драйверах (clk, pinctrl, reset, mmc uclass, eqos).

## 9. Анализ SPL/TPL, BL31 и rkbin

1. **DDR init (TPL):** `sdram_rk3528.c` только читает размер уже инициализированной памяти (`PMUGRF OS_REG18` + `rockchip_sdram_size()`); DDR training выполняет внешний Rockchip-бинарник, передаваемый через `ROCKCHIP_TPL` и упаковываемый binman в `idbloader.img` (`tools/binman/etype/rockchip_tpl.py` — есть уже в 2024.10).
2. **BL31:** для RK3528 нет в ATF: проверено `plat/rockchip` в `ARM-software/arm-trusted-firmware@v2.12` (px30, rk3288, rk3328, rk3368, rk3399, rk3568, rk3576, rk3588 — **rk3528 отсутствует**) и в `v2.15.0` (аналогично). Значит ATF 2.12 IPFire для R28S непригоден; BL31 обязан берётся как бинарник rkbin (`rk35/rk3528_bl31_v1.20.elf`), как делает OpenWrt.
3. **Формат образа:** `u-boot-rockchip.bin` = simple-bin: `idbloader.img` (TPL+DDR init) по смещению 32 KiB на SD + `u-boot.itb` (FIT: U-Boot proper + DTB + BL31). Документация (`doc/board/rockchip/rockchip.rst`): `BL31=../rkbin/bin/rk35/rk3528_bl31_v1.18.elf`, `ROCKCHIP_TPL=../rkbin/bin/rk35/rk3528_ddr_1056MHz_v1.10.bin`, `make generic-rk3528_defconfig`, запись `dd ... seek=64` (=32 KiB).
4. **Версии бинарников:** документация U-Boot (июль 2026) ссылается на v1.18/v1.10; OpenWrt использует **v1.20/v1.11** из rkbin@`74213af1e952` (существование файлов подтверждено: `rk3528_bl31_v1.20.elf` 205040 bytes, `rk3528_ddr_1056MHz_v1.11.bin` 60904 bytes). Более новые версии — предпочтительнее (OpenWrt проверил R28S на них, см. Tested-by в 0f69353f852b).
5. **Смещение IPFire:** `lfs/flash-images:298` — `dd if=/usr/share/u-boot/nanopi_r2s/u-boot-rockchip.bin of=$(IMG) bs=1K seek=32` = 32 KiB — **совпадает** с rockchip-документацией (seek=64×512). (Комментарий в рецепте «into image 8KB» — устаревший; фактический код — 32 KiB.) Ограничение по размеру: 16 MiB − 32 KiB = **16 744 448 байт** до первого раздела. Фактический размер `u-boot-rockchip.bin` для R28S будет измерен при сборке; для RK3568/RK3328-плат типично ~1–2 МБ, что укладывается, но это проверяется только после сборки.
6. **Board detection в SPL:** SARADC читается через `SPL_ADC` (driver model в SPL) с `bootph-pre-ram` на узле — источник доказан в диффах `3ad7bc37`/`28d923fc`. Ошибка чтения → FIT-выбор падает без fallback (см. 5.5).

Статус: `CONFIRMED` по факту отсутствия rk3528 в ATF и по формату образа; `HARDWARE NOT TESTED` по всей цепочке.

## 10. Лицензионные и воспроизводимые аспекты внешних бинарных файлов

- Лицензия rkbin (`rockchip-linux/rkbin`, LICENSE, проверен полностью, 1359 байт): проприетарная, но **явно разрешает** «to use, copy, distribute the Software» и модификацию/дистрибуцию исходников; запрещает reverse engineering бинарников и снятие copyright-notice. Это не open-source лицензия (нет GPL-совместимости).
- Фактически бинарники rkbin уже распространяются третьими сторонами (OpenWrt-пакет `rkbin` с PKG_LICENSE_FILES:=LICENSE; U-Boot-документация инструктирует их скачать). Тем не менее для IPFire это юридический вопрос, выходящий за рамки технического аудита: лицензия rkbin не является свободной по смыслу DFS; нужно решение мейнтейнеров IPFire о допустимости включения проприетарного бинарника в распространяемый образ.
- Прецедент в IPFire уже есть: `lfs/u-boot` скачивает `arm-trusted-firmware-2.12-rk3399-binary.tar.xz` (проприетарный бинарный архив ATF для rk3399, `lfs/u-boot:44-52`) — т.е. практика включения вендорских бинарников в IPFire существует.
- Воспроизводимость: rkbin pin OpenWrt `74213af1e952c4683d2e35952507133b61394862` + `PKG_MIRROR_HASH:=4b801b13...` — фиксация commit+hash достаточна для воспроизводимой сборки. Конкретные файлы и размеры зафиксированы в разделе 9.4.

Статус: `CONFIRMED` (текст лицензии); вопрос допустимости для IPFire — `NOT VERIFIED` (требует решения мейнтейнеров).

## 11. Анализ OpenWrt-интеграции

Коммит `openwrt/openwrt@0f69353f852b` (2026-12-07, PR #25667), файлы скачаны в `work/upstream-patches/openwrt-uboot/`:

1. **База U-Boot:** `PKG_VERSION:=2026.10` (`Makefile.uboot-rockchip`). R28S-поддержка добавлена backport-патчами:
   - `001-01/02/03` — из очереди v2027.01: watchdog-узел RK3528, **USB-узлы RK3528** (подтверждение зависимости из 5.3), USB 2.0 порты NanoPi Zero2;
   - `002-01…002-06` — шесть R28S-коммитов из очереди v2027.04.
2. **Сверка патчей с принятыми upstream-коммитами** (построчное сравнение диффов, скрипт в разделе 16): `002-05` ↔ `3ad7bc37` — идентичны; `002-03` ↔ `fa7e4782` и `002-06` ↔ `28d923fc` — идентичны по содержимому файлов, отличаются только строки changelog в commit message (открытые 12/10 строк — спецификация платы в описании). SHA в заголовках OpenWrt (`15dedffc...` и др.) — ранняя ревизия серии (2026-11-03), не совпадающая с применёнными (2026-11-10). Адаптаций под OpenWrt в самих патчах U-Boot нет.
3. **Отсутствие R28S-defconfig:** используется `nanopi-zero2-rk3528` — один образ с двумя DTB, выбор через HW_ID на SARADC ch2 (`CONFIG_OF_LIST`). В Makefile: `U-Boot/nanopi-zero2-rk3528` → `NAME:=NanoPi R28S/Zero2`, `BUILD_DEVICES:=friendlyarm_nanopi-r28s`.
4. **BL31/TPL:** `ATF:=rk3528_bl31_v1.20.elf`, `TPL:=rk3528_ddr_1056MHz_v1.11.bin`, `DEPENDS:=+trusted-firmware-a-rk3528`; пакет `package/boot/rkbin` (Makefile скачан) тянет `rockchip-linux/rkbin@74213af1` и ставит `rk35/rk3528_bl31_v1.20.elf` + `rk35/rk3528_ddr_1056MHz_v1.11.bin`. Это ответ на вопрос «откуда OpenWrt берёт бинарники» — из rkbin, не из ATF-исходников (в ATF-пакете OpenWrt rk3528 нет — проверено).
5. **Kernel-сторона:** 078-1/078-2 (split + R28S DTS, backport из «v7.4»), 144 (LED aliases), 148 (reset button), адаптация «v6.18 lacks USB nodes» — совпадает с нашим kernel-патчем 073-1 (USB nodes).
6. **Проверено на железе** (сообщение коммита): «Tested: Ethernet (WAN/LAN), LEDs, reset button, microSD boot, sysupgrade» + два Tested-by. Это внешнее доказательство работоспособности связки DTS+U-Boot+rkbin-blobs на реальной R28S, но **не** доказательство для IPFire-сборки.

Вывод: OpenWrt — готовый проверенный референс интеграции; для IPFire его схема «2026.10 + 001-xx + 002-xx + rkbin blobs» переносима почти напрямую в варианте «обновление/отдельный target».

## 12. Сравнение трёх вариантов интеграции

| Критерий | A: Backport на 2024.10 | B: Обновление U-Boot | C: Отдельный target R28S |
|---|---|---|---|
| Объём изменений | Перенос всей SoC-поддержки RK3528 (раздел 8): >2500 строк C + DTS + API-конфликты в clk/pinctrl/reset/mmc/eqos между 2024.10 и 2026.x | Переход 2024.10 → ≥2026.07 (SoC+Zero2) + 6+3 патча (или ожидание релиза 2027.04) | Новый U-Boot (2026.10 + патчи, как OpenWrt) только для R28S; 2024.10 остаётся для R2S/R2C/R4S/rpi/orangepi |
| Зависимости | Все подсистемы из раздела 7 | Те же, но уже готовые; риск регрессии distro_bootcmd/EFI для всех ARM-плат IPFire | Минимальные: новая версия изолирована отдельным блоком в `lfs/u-boot` |
| Риск для R2S/R2C/R4S | Высокий: правка общих драйверов 2024.10 затрагивает rk3328/rk3399 | **Высокий/средний:** мажорный апгрейд 2024.10→2026.x меняет bootflow всех ARM-плат; требует повторной проверки всех образов | **Нулевой:** существующие цели не трогаются |
| Сложность сопровождения | Худший: собственный патч-сет на 2-летнюю старую базу | Средняя: один апстрим-версионный рецепт | Средняя: два рецепта U-Boot в одном lfs-файле, но каждый простой |
| Внешние бинарные файлы | rkbin v1.20/v1.11 (всё равно нужны) | Те же | Те же |
| Возможность тестирования без платы | Ограничена сборкой | Ограничена сборкой + регресс-сборкой всех ARM-плат | Ограничена сборкой; регресс старых плат исключён конструктивно |
| Основные риски | Неразрешимые API-конфликты; объём фактически равен port SoC | Скрытые регрессии distro_bootcmd на поддерживаемых платах | Дублирование версии U-Boot; eventual convergence к B |

**Техническое обоснование рекомендации:**

- Вариант A отклоняется: в 2024.10 нет ни одного файла RK3528 (раздел 7), backport = портирование года разработок с конфликтами API; это противоречит принципу минимальных изменений и upstream-совместимости.
- Вариант B — стратегически правильный в перспективе (единая версия), но на текущем этапе затрагивает все ARM-платформы IPFire без возможности аппаратной проверки (плат для регрессии тоже нет) — высокий неконтролируемый риск.
- **Рекомендуется гибрид C→B:** отдельный блок сборки R28S в существующем `lfs/u-boot` на базе U-Boot 2026.10 + патчи (аналогично OpenWrt 001-xx/002-xx, содержимое которых сверено с принятыми upstream-коммитами), с установкой артефакта в `/usr/share/u-boot/nanopi_r28s/u-boot-rockchip.bin` и расширением `lfs/flash-images` выбором загрузчика по целевой плате. После появления релиза U-Boot ≥2027.04 (или решения мейнтейнеров IPFire) — слияние в общий апгрейд (B).

Это рекомендация по результатам аудита; решение о реализации — за пользователем/мейнтейнерами.

## 13. Влияние на существующие ARM-платформы IPFire

Текущие ARM-платформы (`lfs/u-boot`): rpi3/rpi4 (bbb), orangepi_zero_plus/orangepi_pc2 (sun50i_a64), nanopi_r2s/r2c/r4s, orangepi_r1_plus_lts (rk3328/rk3399). Все собираются из одного исходного дерева 2024.10 с ATF 2.12.

- Вариант C не изменяет ни один из существующих `make ..._config`-блоков и не меняет общий `VER`; новые патчи (001/002) применяются только в изолированной копии дерева для R28S-сборки → нулевое влияние на R2S/R2C/R4S.
- Вариант B потребовал бы повторной проверки: `distro_bootcmd` (IPFire патчит `CONFIG_BOOTCOMMAND` и `CONFIG_DISTRO_DEFAULTS` для каждой платы — `lfs/u-boot:158-161`), изменений EFI loader, binman, rockchip image layout между 2024.10 и 2026.x. Проверить без железа нельзя → риск не закрывается программно.

## 14. Требования к `lfs/u-boot` и `lfs/flash-images`

Для варианта C (предпочтительный):

1. `lfs/u-boot`:
   - новый объект `DL_FILE` для U-Boot 2026.10 (+ BLAKE2-хэш по образцу существующих);
   - получение rkbin (pin-коммит + hash, как OpenWrt) для `rk3528_bl31_v1.20.elf` и `rk3528_ddr_1056MHz_v1.11.bin`;
   - отдельный build-блок: распаковка второго дерева (или `O=`-сборка), применение 001-01/02/03 + 002-01…002-06 (или их upstream-эквивалентов из ветки 2027.04 после релиза), `make nanopi-zero2-rk3528_defconfig` + IPFire-правки по образцу R2S (IDENT_STRING, BOOTCOMMAND/distro defaults — требуется сверка со Standard Boot/EFI-механизмом 2026.x), `make BL31=... ROCKCHIP_TPL=...` → `u-boot-rockchip.bin`;
   - установка в `/usr/share/u-boot/nanopi_r28s/u-boot-rockchip.bin` (по образцу `nanopi_r2s`, строки 155–164).
2. `lfs/flash-images`:
   - сейчас жёстко: `dd if=/usr/share/u-boot/nanopi_r2s/u-boot-rockchip.bin ... bs=1K seek=32` (строка 298, только для `BUILD_ARCH=aarch64`);
   - требуется выбор загрузчика по целевой плате (существующий механизм `BUILD_PLATFORM`/плат-переменных в IPFire — проверить на этапе реализации); смещение 32 KiB сохраняется (совпадает с BootROM/документацией);
   - после сборки проверить размер `u-boot-rockchip.bin` ≤ 16 744 448 байт.
3. `S_OFFSET`/разметка разделов не меняются (оснований нет; смещение уже совпадает).

Не реализовано на этом этапе — по ограничению задачи (запрет изменения `lfs/*`).

## 15. Нерешённые вопросы

1. **Юридический:** допустимость распространения проприетарных rkbin-бинарников в составе образов IPFire (лицензия разрешает distribution, но не является свободной) — решение мейнтейнеров. Прецедент rk3399-binary-тарбалла есть.
2. **BOOTCOMMAND для 2026.x:** как именно IPFire должен configuring bootflow R28S (distro_bootcmd vs Standard Boot/EFI через `BOOTAA64.EFI`) — требует анализа Kconfig 2026.10 и, желательно, проверки на плате.
3. **Размер итогового `u-boot-rockchip.bin`** — измерить после первой сборки.
4. **HW_ID-диапазоны R28S `{212,274}`** — источник vendor hwrev.c; на реальной плате не проверялись (`HARDWARE NOT TESTED`).
5. **R28S GMAC phy-mode/задержки** для U-Boot: общий dtsi задаёт `rgmii-id` для gmac1 — совпадает с OpenWrt-конфигурацией WAN RTL8211F; для IPFire-ядра это уже решено в kernel-DTS (наш R28S DTS). Аппаратно не проверено.
6. **Момент слияния серии в mainline U-Boot** и выход релиза 2027.04 — на момент аудита (2026-12-10) в master отсутствует.
7. **dtbs_check/bindings-валидация** новых DTS — не выполнялась (вне рамок U-Boot-аудита).

## 16. Команды и фактические результаты проверок

Все команды выполнены 2026-12-10; артефакты в `work/tools/uboot-audit/`:

| # | Команда/действие | Результат |
|---|---|---|
| 1 | `curl .../projects/u-boot%2Fcustodians%2Fu-boot-rockchip/repository/commits/<sha>` × 6 | HTTP 200 × 6 (`commit-<sha>.json`) |
| 2 | `curl .../repository/branches/u-boot-rockchip-2027.04` | HEAD `40393084b930`, 2026-11-16 |
| 3 | `curl .../repository/commits?ref_name=u-boot-rockchip-2027.04&per_page=100` | все 6 SHA на стр. 1, позиции 46–51 (`hist-1.json`) |
| 4 | `curl .../repository/commits/<sha>/diff` × 6 → `series-diffs.txt` | 26 759 байт, разобраны полностью |
| 5 | Проверка R28S-файлов в GitHub-зеркале master/v2026.07/v2026.10 | 404 (нет в mainline/релизах); проект `u-boot/u-boot` на git.u-boot-project.org — `404 Project Not Found` |
| 6 | `git clone --depth 1 --branch v2024.10 https://github.com/u-boot/u-boot.git` | `f919c3a8`; VERSION=2024 PATCHLEVEL=10 |
| 7 | `ls arch/arm/mach-rockchip/`, `ls configs/*rk3528*`, `grep -l rk3528 drivers/...` в 2024.10 | RK3528 полностью отсутствует |
| 8 | `grep rk3528` в архиве: `rockchip_sdhci.c`, `dwc_eth_qos_rockchip.c`, `rockchip-saradc.c`, `dwc3-generic.c`, `rk3528.dtsi`, `rk3528-pinctrl.dtsi`, Kconfig, defconfig | SoC-поддержка есть; USB-узлов в dtsi нет; `board/friendlyelec` нет; SARADC `adc@ffae0000` + `vdd-microvolts` есть |
| 9 | Проверка Linux 6.18.67 `rk3528.dtsi` на USB-узлы | Только QoS-узлы; `usb2phy`/`usb_host0_xhci` отсутствуют (подтверждает зависимость `fa7e4782`) |
| 10 | ATF `plat/rockchip` @ `v2.12` и `v2.15.0` | rk3528 отсутствует в обоих |
| 11 | rkbin: LICENSE + `bin/rk35` @ `74213af1` | лицензия Rockchip (distribution разрешён); `rk3528_bl31_v1.20.elf` (205040 B), `rk3528_ddr_1056MHz_v1.11.bin` (60904 B) присутствуют |
| 12 | OpenWrt `0f69353f852b`: commit message + файлы; скачаны 001-01/02/03, 002-01/02/04, `Makefile.uboot-rockchip`, `rkbin-Makefile`, `atf-rockchip-Makefile(-master)` | состав и содержание подтверждены; R28S tested-by в сообщении |
| 13 | Построчное сравнение 002-03/05/06 с диффами `fa7e4782`/`3ad7bc37`/`28d923fc` | содержимое идентично; отличия только в changelog commit message |
| 14 | `5ad65cae8658` (GitHub API, path=clk_rk3528.c) | initial RK3528 support, 2025-04-23 |
| 15 | Чтение `lfs/u-boot`, `lfs/flash-images` IPFire | VER=2024.10 (стр. 27), ATF_VER=2.12 (стр. 38), nanopi_r2s-блок (стр. 155–165), `dd bs=1K seek=32` (стр. 298), rk3399-binary-прецедент (стр. 44–52) |

Не выполнялось (в рамках ограничения этапа): сборка U-Boot/DTB (в рабочей среде нет bison/flex для полного Kconfig-цикла — зафиксировано ранее и в отчёте по архиву), запуск на плате, `dtbs_check`.

## 17. Заключение и рекомендуемый следующий этап

**Ответы на вопросы ТЗ:**

1. *Можно ли использовать U-Boot 2024.10 для R28S с разумным объёмом backport?* — **Нет.** В 2024.10 отсутствует вся подсистема RK3528 (разделы 7–8); backport эквивалентен портированию SoC-поддержки за 1.5 года разработки.
2. *Какие изменения RK3528 обязательны?* — Полный SoC-набор из раздела 8 (mach/clk/pinctrl/reset/sdram + rk3528-ветки в mmc/eqos/phy/dwc3/saradc + DTS) — в любой базе старше v2025.07.
3. *Какие из шести R28S-коммитов зависят от более ранних изменений?* — Все шесть зависят от SoC-базы и платы Zero2 (≤v2026.07); `fa7e4782` дополнительно зависит от USB-узлов rk3528 в dts/upstream (нет в 6.18 и в снимке июля 2026 — нужен аналог OpenWrt 001-02); внутри серии цепочки 1→2→3 и 4→5→6 (раздел 6).
4. *Какая версия U-Boot минимальная разумная база?* — **2026.07** (SoC + Zero2 в релизе) либо 2026.10 + патчи 001-xx/002-xx (проверенная OpenWrt-конфигурация); после релиза 2027.04 — чистая 2027.04.
5. *Можно ли интегрировать R28S без изменения существующих targets R2S/R2C/R4S?* — **Да**, в варианте C: изолированный блок сборки 2026.10-базы в `lfs/u-boot`, артефакт `/usr/share/u-boot/nanopi_r28s/u-boot-rockchip.bin`, выбор загрузчика в `lfs/flash-images` по целевой плате; смещение 32 KiB сохраняется.
6. *Какие бинарные компоненты требуются и условия использования?* — `rk3528_bl31_v1.20.elf` + `rk3528_ddr_1056MHz_v1.11.bin` из rkbin (pin `74213af1`); лицензия rkbin явно разрешает use/copy/distribute, запрещая reverse engineering; не является свободной лицензией — требуется решение мейнтейнеров IPFire (прецедент rk3399-binary в `lfs/u-boot` существует).
7. *Что сделать до первой сборки загрузчика?* — (а) решение по лицензированию rkbin-бинарников; (б) решение по варианту интеграции (рекомендуется C); (в) скачать U-Boot 2026.10 + rkbin с фиксацией хэшей; (г) подготовить патч-набор (001-xx/002-xx из OpenWrt, содержимое сверено с принятыми upstream-коммитами); (д) спроектировать выбор загрузчика в `lfs/flash-images`.

**Статус этапа:** аудит завершён. Изменений в IPFire/U-Boot не внесено. Все выводы — `CONFIRMED`/`SOURCE INFERRED` с указанием источников; загрузочная цепочка и вся периферия — `HARDWARE NOT TESTED`.

**Рекомендуемый следующий этап** (требует отдельного решения пользователя): реализация варианта C — рецепт сборки U-Boot 2026.10+патчи для R28S в `lfs/u-boot`, расширение `lfs/flash-images`, сборка и проверка размера/состава `u-boot-rockchip.bin` без записи на носители.