# R36S Boot Brightness

[Open the app](https://trubacevvladislav-boop.github.io/r36s-brightness/) · [Download the offline HTML](https://github.com/trubacevvladislav-boop/r36s-brightness/raw/refs/heads/main/index.html)

Adjust the initial PWM backlight level of a matching ArkOS4Clone DTB. Russian and English. No installation, external scripts or DTB uploads. The setting is fixed and does not track later menu changes.

## Before using

Back up the active .dtb from the root of BOOT to a computer. Check its filename in boot.ini. Select your backup, choose 1–100% (below 10% the screen may be hard to see), download to a separate directory and replace only the matching file on BOOT. Eject safely before testing. If the screen goes dark, power off and restore your backup using the computer.

## Scope

The allowlist covers 186 profiles from ArkOS4Clone 20261126. Only the four-byte /backlight/default-brightness-level property is masked for SHA-256 matching. The slider maps PWM percentages to the nearest entry in brightness-levels. Output is parsed again before download. The stock button restores the level in the matching release.

Cold boot verified on one R36S-V20 (2025-05-18, batch 2551), Clone Type 1 Panel 1 non-AMP, 5.10.252, 77/255. File tests do not guarantee display behavior on other hardware. A profile change or firmware update can reset this setting.

## Русский

[Открыть страницу](https://trubacevvladislav-boop.github.io/r36s-brightness/). Выберите RU, если интерфейс открылся на английском. Обязательно сохраните оригинал на компьютере. При проблемах верните его на BOOT с заменой. Утилита не меняет карту сама.

SHA-256 (index.html) 
`fc4d6f2c5e940a5dda4cd09ae8f11ee2d48d5d6e548eb1300517dbfa529335fc`
