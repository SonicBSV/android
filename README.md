# SonicBSV Android manifest — LineageOS 20

Этот репозиторий содержит основной `repo`-манифест и локальные дополнения для сборки LineageOS 20 (Android 13) на устройствах:

- ASUS Zenfone Max Pro M1 — `X00TD` (SDM660);
- ASUS Zenfone Max Pro M2 — `X01BD` (SDM660);
- Xiaomi Redmi 4 Prime — `markw` (MSM8953).

В `default.xml` сохранены базовые проекты Android/LineageOS. Из синхронизации по умолчанию исключены некоторые проекты Google/Pixel и эмуляторов, не требуемые целевыми устройствами. Не удаляйте базовые системные проекты для дальнейшего сокращения синхронизации: это может нарушить сборку.

## Инициализация исходников

```sh
repo init -u https://github.com/SonicBSV/android.git -b arena/dc195a9b-android --git-lfs
```

## Подключение манифеста устройства

После `repo init` скопируйте общий манифест дополнений и файл нужного устройства в `.repo/local_manifests/`:

```sh
mkdir -p .repo/local_manifests
cp .repo/manifests/snippets/lineage.xml .repo/local_manifests/lineage.xml

# Для ASUS X00TD или X01BD:
cp .repo/manifests/snippets/asus.xml .repo/local_manifests/asus.xml

# Для Xiaomi Redmi 4 Prime (markw) вместо asus.xml:
# cp .repo/manifests/snippets/markw.xml .repo/local_manifests/markw.xml

repo sync -c --no-tags
```

В `snippets/lineage.xml` оставлены общие дополнения для целевых Qualcomm-платформ и kernel build tools; ссылки на CAF-проекты других SoC удалены. Используйте **либо** `asus.xml`, **либо** `markw.xml`, если собираете только одно устройство. Для обоих семейств можно подключить оба файла.

## Сборка

```sh
source build/envsetup.sh

# Выберите один lunch target:
lunch lineage_X00TD-userdebug
# lunch lineage_X01BD-userdebug
# lunch lineage_markw-userdebug

mka bacon
```

## Примечания по ревизиям

- Для X00TD/X01BD используется SonicBSV fork `system/sepolicy` на ветке `13.0`, содержащий изменения для этих устройств.
- QCOM display commonsys-intf в `snippets/lineage.xml` берётся из SonicBSV fork на ветке `lineage-20.0`.
- В форке ядра markw нет отдельной ветки `lineage-20.0`; в `snippets/markw.xml` используется существующая ветка `master` ядра 4.9, как в ранней версии манифеста. Совместимость этого ядра с текущими деревьями нужно подтвердить фактической сборкой.

Дополнительные инструкции по локальным манифестам находятся в [`snippets/README.md`](snippets/README.md).
