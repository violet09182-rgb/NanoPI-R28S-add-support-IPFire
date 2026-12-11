# Отчёт 05 — Device Tree, Kconfig и регрессионные проверки (NanoPi R28S / RK3528A)

Дата: 2026-12-09
Ветка IPFire: `bionic/nanopi-r28s` (от `master@01770bf` «kernel: update to 6.18.67»)
Целевое ядро: Linux 6.18.67

## 1. Цель

Верификация backport-изменений Device Tree для FriendlyElec NanoPi R28S на Linux 6.18.67,
проверка отсутствующих регрессий в соседних DTS RK3528, завершение штатной Kconfig-процедуры
IPFire и обоснованное включение драйвера eMMC (DWCMSHC) в ARM64-конфигурацию.

## 2. Использованные источники и фиксированные версии

| Объект | Значение |
|---|---|
| IPFire clone | `work/ipfire-2.x`, master@`01770bf`, ветка `bionic/nanopi-r28s` |
| Kernel tarball | `https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.18.67.tar.xz` |
| SHA256 tarball | `5101aecb9198c8153f6915b5f5186333b8e5f01b7f19ae465f39c14dc3a0a54c` (размер 155533868 байт, совпадает с Content-Length) |
| dtc | 1.7.2, собран из `dtc-v1.7.2` (git.kernel.org snapshot) MSYS2 gcc 15.3.0 |
| dracut | 113, `https://source.ipfire.org/source-2.x/dracut-113.tar.gz`, BLAKE2B сверен с `lfs/dracut` (совпал) |
| kmod | 33 (github kmod-project/kmod v33) — для анализа генерации/матчинга alias |
| OpenWrt reference | commit `0f69353f852b16ffce978778ecb3368a221ddbbe` (PR #25667) |

Деревья:
- `work/tools/k618-pristine` — неизменённое частичное дерево 6.18.67 (контроль);
- `work/tools/k618-work` — частичное дерево с применёнными патчами;
- `work/tools/k618-full` — полное дерево (для Kconfig-процедур).

## 3. Изменения Device Tree (применены ранее, перепроверены по маркерам)

Порядок применения и результат (полный лог: `reports/apply-log.txt`, dry-run: `reports/dryrun-results.txt`):

| # | Патч | Upstream commit | Файлы | Результат |
|---|---|---|---|---|
| 1 | OpenWrt 039-1 | `be29cd958f53` (phy: inno-usb2: simplify usbgrf) | `drivers/phy/rockchip/phy-rockchip-inno-usb2.c` | OK |
| 2 | OpenWrt 039-2 | `2775541de058` (phy: inno-usb2: clkout_ctl_phy) | тот же | OK (применён только после 039-1) |
| 3 | OpenWrt 039-3 | `864b3617df82` (phy: inno-usb2: RK3528) | тот же + bindings | OK |
| 4 | upstream | `263fac6b09b4` (dts: PCIe Gen2x1 controller for RK3528) | `rk3528.dtsi` | OK, чисто |
| 5 | OpenWrt 073-1 | `5f3ae9b12a6c` (dts: USB nodes for RK3528) | `rk3528.dtsi` | OK |
| 6 | OpenWrt 078-1 | `fdb087806e80` (split out common NanoPi RK3528 parts) | `rk3528-nanopi.dtsi` (новый), `rk3528-nanopi-zero2.dts` | OK |
| 7 | OpenWrt 078-2 | `c1e23f3425c4` (dts: NanoPi R28S) | `rk3528-nanopi-r28s.dts` (новый), Makefile | OK |
| 8 | upstream | `bdcf29a379af` (dt-bindings: arm: NanoPi R28S) | `rockchip.yaml` | OK с fuzz 2 / offset (см. п. 3.1) |

Reject/orig файлы отсутствуют (`find ... -name '*.rej' -o -name '*.orig'` — пусто).
Повторное применение не выполнялось; наличие подтверждено grep-маркерами
(`rockchip,rk3528-pcie`, `rk3528-usb2phy`, `rk3528-usb2phy` в phy-драйвере, `rk3528-nanopi-r28s.dtb` в Makefile, `nanopi-r28s` в rockchip.yaml).

### 3.1 Отклонения от «чистого» upstream-применения

- `bdcf29a379af` (bindings): hunk #2 применён с fuzz 2 и offset −63, т.к. в 6.18.67
  `rockchip.yaml` не содержит позднейших записей (напр. `friendlyarm,nanopi-r76s`).
  Результат проверен визуально: запись NanoPi RK3528 series (`friendlyarm,nanopi-r28s`,
  `friendlyarm,nanopi-zero2` + `rockchip,rk3528`) размещена корректно между
  существующими секциями (строки 297–302 итогового файла).
- 078-1 (split): последний hunk в upstream-версии ожидает в `rk3528-nanopi-zero2.dts`
  узлы `&usb_host0_ehci`/`&usb_host0_ohci`, отсутствующие в 6.18.67 (USB-узлы SoC
  добавлены позже). Использован адаптированный вариант OpenWrt, который удаляет
  перенесённые в `rk3528-nanopi.dtsi` блоки (pwm1/pwm2/saradc/sdhci/sdmmc/uart0)
  и завершается после `&uart0`. Содержимое `rk3528-nanopi.dtsi` идентично upstream.
- 039-2 (`2775541de058`): прямое применение к pristine-дереву конфликтует —
  контекст патча ожидает результата предшественника `be29cd958f53` (упрощение
  обработки `rockchip,usbgrf`; в struct-документации 6.18.67 присутствует строка
  `@usbgrf`, отсутствующая в ожидаемом контексте v7.2). Устранено штатно:
  последовательное применение 039-1 → 039-2 → 039-3 (варианты OpenWrt для 6.18).

## 4. Компиляция DTS (DT COMPILED)

Компиляция: `gcc -E -nostdinc -I include -I arch/arm64/boot/dts -I arch/arm64/boot/dts/rockchip -undef -D__DTS__ -x assembler-with-cpp` → `dtc -I dts -O dtb`.
Артефакты: `work/compile-test/*.dtb`, лог: `work/compile-test/compile-log.txt`.

| DTS | Результат | Размер DTB |
|---|---|---|
| `rk3528-nanopi-r28s.dts` (новая плата) | OK, 0 ошибок | 34627 байт |
| `rk3528-nanopi-zero2.dts` (регрессия после split) | OK, 0 ошибок | 33503 байт |
| `rk3528-armsom-sige1.dts` (регрессия) | OK, 0 ошибок | 36031 байт |
| `rk3528-radxa-e20c.dts` (регрессия) | OK, 0 ошибок | 32890 байт |
| `rk3528-rock-2a.dts` (регрессия) | OK, 0 ошибок | 33848 байт |
| `rk3528-rock-2f.dts` (регрессия) | OK, 0 ошибок | 32378 байт |

Единственное предупреждение: `unit_address_vs_reg` для узла `/soc` в `rk3528.dtsi`.
**Предсуществующее**: контрольная компиляция `rk3528-armsom-sige1` на неизменённом
дереве (`work/compile-test/ctrl-sige1.dtb`) даёт то же предупреждение
(строка 279 до патчей против 280 после — сдвиг из-за добавленного PCIe-узла).
Не является регрессией внесённых изменений.

Ограничение: использован dtc 1.7.2 (новый, чем в `scripts/dtc` ядра 6.18);
`dtbs_check` (проверка YAML-bindings) не выполнялся — требуется полный build-окружение ядра.
Статус: **DT COMPILED**, dtbs_check — **NOT DONE**.

## 5. Kconfig: штатная процедура IPFire (CONFIG VERIFIED)

### 5.1 Механизм (по фактическим исходникам текущего клона)

`lfs/linux` (строки 173–183):
1. `src/kernel/configure --kernel-dir=... merge "$(BUILD_ARCH)" "generic" "$(DIR_APP)/.config"`;
2. `make listnewconfig` — сборка падает, если есть новые символы;
3. `make oldconfig`;
4. сборка ядра и модулей, `modules_install`, копия `.config` в `/boot/config-$(KVER)`.

`src/kernel/configure::merge_config` + `configs()`: для aarch64/generic порядок
фрагментов `[config-generic, config-aarch64-generic]`; цикл передаёт накопленный
результат первым аргументом `merge.pl` (override), текущий фрагмент — вторым (base).
Следствие: при конфликте одного и того же символа в обоих фрагментах приоритет имеет
**config-generic**. Проверяемый символ `MMC_SDHCI_OF_DWCMSHC` присутствует только в
`config-aarch64-generic`, конфликта нет.

### 5.2 Первая проверка (до изменения DWCMSHC)

- Merge эмулирован штатным `merge.pl` → `work/compile-test/merged-aarch64.config` (8910 строк).
- `make ARCH=arm64 listnewconfig` → **0 новых символов**, rc=0 (`reports/listnewconfig-output.txt`).
- `make ARCH=arm64 oldconfig` (неинтерактивно) → rc=0 (`reports/oldconfig-output.txt`).
- `diff oldconfig vs olddefconfig` → пусто; MD5 обеих конфигураций
  `8f56ca592eb114c0a119dbec0ee7a453` (`work/compile-test/final-oldconfig.config`,
  `final-olddefconfig.config`).
- Состояние: `# CONFIG_MMC_SDHCI_OF_DWCMSHC is not set`.

### 5.3 Изменение конфигурации

Файл: `config/kernel/config-aarch64-generic` (ветка `bionic/nanopi-r28s`,
коммит `9735c93`):

```diff
-# CONFIG_MMC_SDHCI_OF_DWCMSHC is not set
+CONFIG_MMC_SDHCI_OF_DWCMSHC=m
```

### 5.4 Повторная проверка (после изменения)

Полное дерево: `work/tools/k618-full/linux-6.18.67`.

1. Merge штатным `merge.pl` → `work/merge2/merged-new.config` (8910 строк,
   строка 2412: `CONFIG_MMC_SDHCI_OF_DWCMSHC=m`).
2. `make ARCH=arm64 listnewconfig` → **0 новых символов**, rc=0
   (`reports/listnewconfig-after-dwcmsch.txt`).
3. `make ARCH=arm64 oldconfig` (неинтерактивно) → rc=0, «configuration written to
   .config» (`reports/oldconfig-after-dwcmsch.txt`).
4. Итоговый `.config` сохранён: `work/compile-test/final-after-dwcmsch.config`.
5. Diff с предыдущим финалом (`work/compile-test/dwcmsch-change.diff`):

```diff
-# CONFIG_MMC_SDHCI_OF_DWCMSHC is not set
+CONFIG_MMC_SDHCI_OF_DWCMSHC=m
```

**Единственное отличие — 1 строка.** Посторонних изменений нет.

### 5.5 Контроль обязательных символов (итоговый .config)

```text
CONFIG_OF=y
CONFIG_MMC=y
CONFIG_MMC_SDHCI=y
CONFIG_MMC_SDHCI_PLTFM=y
CONFIG_MMC_SDHCI_OF_DWCMSHC=m   <- новое
CONFIG_MMC_DW=y
CONFIG_MMC_DW_PLTFM=y
CONFIG_MMC_DW_ROCKCHIP=y
CONFIG_MMC_CQHCI=m              <- без изменений (уже =m в config-generic)
CONFIG_COMMON_CLK=y
```

Полное сравнение всех строк, содержащих `MMC`, со старым конфигом: единственное
отличие — строка DWCMSHC. `CONFIG_MMC_CQHCI` не изменился: драйвер `select MMC_CQHCI`,
но символ уже был включён (`CONFIG_MMC_CQHCI=m` в `config-generic`, строка 5665),
поэтому side-effect через `select` отсутствует. `MMC_DW`/`MMC_DW_ROCKCHIP` (путь
microSD) не затронуты.

### 5.6 Зависимости MMC_SDHCI_OF_DWCMSHC (drivers/mmc/host/Kconfig, 6.18.67)

```text
config MMC_SDHCI_OF_DWCMSHC
    tristate
    depends on MMC_SDHCI_PLTFM   (=y в конфиге — выполнено)
    depends on OF                (=y — выполнено)
    depends on COMMON_CLK        (=y — выполнено)
    select MMC_CQHCI             (=m — уже включён)
```

Все зависимости satisfied; неразрешённых зависимостей нет.

## 6. Обоснование выбора `=m` для DWCMSHC

### 6.1 Совместимость RK3528 ↔ RK3588 (SOURCE VERIFIED)

DTS (`rk3528.dtsi`, узел `sdhci: mmc@ffbf0000`):
```dts
compatible = "rockchip,rk3528-dwcmshc", "rockchip,rk3588-dwcmshc";
```

- Таблица `sdhci_dwcmshc_dt_ids[]` в 6.18.67 содержит `rockchip,rk3588-dwcmshc`
  с `sdhci_dwcmshc_rk35xx_pdata` (общая с rk3568); отдельной записи
  `rk3528-dwcmshc` нет — **ни в 6.18.67, ни в текущем upstream master**
  (проверено по raw master, дата проверки 2026-12-09).
- Привязка драйвера: `platform_match()` → `of_driver_match_device()` перебирает
  compatible узла по порядку; вторая строка (`rk3588-dwcmshc`) сопоставляется с
  таблицей драйвера. Механизм подтверждён по `drivers/base/platform.c`.
- `dwcmshc_rk35xx_init()` выполняет runtime-проверку
  `of_device_is_compatible(dev->of_node, "rockchip,rk3588-dwcmshc")` → для R28S
  истина (строка присутствует в списке compatible) → `priv->devtype = DWCMSHC_RK3588`.
- Различия devtype в драйвере: ветка `DWCMSHC_RK3568` (DLL_RXCLK_NO_INVERTER) и
  ветка `DWCMSHC_RK3588 && MMC_TIMING_MMC_HS400` (90° tap). DTS R28S объявляет
  `mmc-hs200-1_8v` (HS200), поэтому HS400-ветка не применяется; используется
  стандартная DLL-настройка с `txclk_tapnum` (DT-свойство
  `rockchip,txclk-tapnum` или `DLL_TXCLK_TAPNUM_DEFAULT`).
- Вывод: fallback на rk3588-platform data технически обоснован для HS200-режима;
  аппаратная идентичность RK3528/RK3588 контроллеров **не доказана** —
  корректность DLL-настроек на реальном железе: **HARDWARE NOT TESTED**.
- Отдельный rk3528 match entry не добавлялся (нет подтверждённой технической
  необходимости; upstream-консенсус — использовать fallback).

### 6.2 Автозагрузка через OF alias (SOURCE VERIFIED)

- Модalias устройства (`drivers/of/module.c::of_modalias`):
  `of:N<node-name>T<device-type>C<compatible1>C<compatible2>...`
  Для R28S eMMC: `of:Nmmc@ffbf0000T…Crockchip,rk3528-dwcmshcCrockchip,rk3588-dwcmshc`.
- Генерация alias (`scripts/mod/file2alias.c`, строки 363–376) для записи таблицы
  с `.compatible = "rockchip,rk3588-dwcmshc"` создаёт два шаблона:
  `of:N*T*Crockchip,rk3588-dwcmshc` и `of:N*T*Crockchip,rk3588-dwcmshcC*`.
- Матчинг в kmod 33: `fnmatch(aliasname, name, 0)` (`libkmod/libkmod.c:689`,
  `libkmod-index.c`). Шаблон `of:N*T*Crockchip,rk3588-dwcmshc` сопоставляется с
  modalias R28S: первый `*` поглощает `mmc@ffbf0000T<type>`, второй `*` поглощает
  `Crockchip,rk3528-dwcmshc`, литерал `Crockchip,rk3588-dwcmshc` совпадает с
  хвостом строки. **Отсутствие отдельного rk3528-alias не препятствует автозагрузке.**

### 6.3 Доступность модуля до монтирования rootfs (SOURCE VERIFIED)

- IPFire использует внешний initramfs: `lfs/linux-initrd` выполняет
  `depmod -a $(KVER)`, затем `dracut --force --verbose --strip /boot/initramfs-$(KVER).img $(KVER)`,
  для aarch64 — `mkimage -A arm64 -T ramdisk -C lzma -d initramfs-...img uInit-...`.
  `CONFIG_INITRAMFS_SOURCE=""` — initramfs не встраивается в ядро, загружается
  бутлоадером (`config/flash-images/grub.cfg`: `initrd /initramfs-@KERNEL_RELEASE@.img`;
  `config/u-boot/boot.cmd`: `fatload ... uInit-${KVER}`).
- Конфигурация dracut (`config/dracut/ipfire.conf`, единственный
  `dracut.conf.d` после установки в `lfs/dracut`): `hostonly="no"` — generic-образ.
- В dracut 113 модуль `70kernel-modules/module-setup.sh` при `hostonly=no`
  принудительно устанавливает `=drivers/mmc/host`, `=drivers/mmc/core`,
  для aarch64 также `=drivers/phy`, `=drivers/i2c/busses`, `=drivers/clk`,
  `=drivers/regulator`, `=drivers/reset` и blk-функции
  (`mmc_add_host|sdhci_add_host|...`) — `sdhci-of-dwcmshc.ko` попадает в initramfs.
- `80base/init.sh` (initramfs `/init`): `udevadm trigger --type=subsystems/devices
  --action=add` выполняется **до** initqueue и монтирования root → udev/kmod
  загружает модуль контроллера eMMC до поиска root.
- Вывод: `=m` достаточен и для eMMC как дополнительного накопителя, и (по цепочке
  исходников) для eMMC как rootfs. Фактическая загрузка с eMMC: **HARDWARE NOT TESTED**.

### 6.4 Соответствие конвенции IPFire

Все прочие варианты `MMC_SDHCI_OF_*` в IPFire собраны как модули
(`ARASAN=m`, `ESDHC=m`, `ESDHC_IMX=m`, `PXAV3=m`). Путь microSD не затронут:
`MMC_DW=y`, `MMC_DW_PLTFM=y`, `MMC_DW_ROCKCHIP=y` — built-in.

## 7. Сводная таблица статусов

| Компонент | Статус |
|---|---|
| DTS R28S + зависимости (PCIe, USB-узлы, split, bindings) | DT COMPILED (0 ошибок) |
| Регрессия соседних DTS RK3528 (5 плат) | DT COMPILED (0 ошибок) |
| `unit_address_vs_reg` /soc | предсуществующее (контроль на pristine) |
| dtbs_check (YAML bindings) | NOT DONE |
| Kconfig merge/listnewconfig/oldconfig (до и после DWCMSHC) | CONFIG VERIFIED |
| DWCMSHC зависимости Kconfig | CONFIG VERIFIED (all satisfied) |
| OF alias fallback rk3528→rk3588 | SOURCE VERIFIED |
| devtype DWCMSHC_RK3588 для HS200 | SOURCE VERIFIED |
| Модуль в initramfs до mount root | SOURCE VERIFIED |
| Загрузка с microSD/eMMC на плате | HARDWARE NOT TESTED |
| Ethernet (GMAC/RTL8211F, PCIe/RTL8111H), USB, RTC | HARDWARE NOT TESTED |

## 8. Внесённые изменения

| Файл | Изменение | Причина |
|---|---|---|
| `config/kernel/config-aarch64-generic` | `# CONFIG_MMC_SDHCI_OF_DWCMSHC is not set` → `CONFIG_MMC_SDHCI_OF_DWCMSHC=m` | поддержка eMMC (опциональный сокет R28S) через fallback rk3588-dwcmshc |

Коммит: `9735c93` на `bionic/nanopi-r28s`. Рабочее дерево чистое.
Изменений в производственной ветке `master` нет.

## 9. Нерешённые вопросы

1. `dtbs_check` не выполнялся (нет полного build-окружения с yaml-валидацией) — отложить до сборочной проверки.
2. Фактическая работа eMMC (DLL-настройки, HS200 tuning на физическом RK3528) — только аппаратно.
3. Реальная загрузка rootfs с eMMC через initramfs — только аппаратно (цепочка исходников корректна).
4. Отчёты 01–04 (общий аудит, OpenWrt-reference, backport-зависимости, USB/PCIe/PHY) — к созданию; материалы собраны в `work/upstream-patches/`, `reports/apply-log.txt`, `reports/dryrun-results.txt`.

## 10. Следующий шаг

Создание отчётов 01–04 на собранных материалах, затем аудит оставшихся драйверов
RK3528 (PCIe deferred probe, USB, AIC8800D80) и U-Boot-интеграция — согласно плану проекта.