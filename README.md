# SonicBSV Android manifest — LineageOS 20

Этот репозиторий содержит основной `repo`-манифест и локальные дополнения для сборки LineageOS 20 (Android 13) на устройствах:

- ASUS Zenfone Max Pro M1 — `X00TD` (SDM660);
- ASUS Zenfone Max Pro M2 — `X01BD` (SDM660);
- Xiaomi Redmi 4 Prime — `markw` (MSM8953).

В `default.xml` сохранены базовые проекты Android/LineageOS. Из синхронизации по умолчанию исключены некоторые проекты Google/Pixel и эмуляторов, не требуемые целевыми устройствами. `device/generic/vulkan-cereal`, `device/google/cuttlefish`, `device/generic/goldfish` и `device/generic/goldfish-opengl` оставлены в синхронизации как выявленная цепочка Soong-зависимостей: `external/crosvm` и `packages/modules/Virtualization` ссылаются на их модули и namespace (`libgfxstream_backend`, `libcdisk_spec`, `libcuttlefish_fs`, `libcuttlefish_utils`, `libimage_aggregator`, `device/generic/goldfish`, `device/generic/goldfish-opengl`) даже при сборке неэмуляторных устройств. Не исключайте базовые системные проекты без проверки их build-time зависимостей.

## Синхронизация исходников

```sh
repo init -u https://github.com/SonicBSV/android.git -b arena/dc195a9b-android --git-lfs
repo sync -c --no-tags
```

`default.xml` автоматически включает `snippets/lineage.xml`, `snippets/asus.xml` и `snippets/markw.xml`. Не копируйте эти файлы в `.repo/local_manifests/`: это создаст дубли проектов и ошибку `duplicate path`. Если они уже были скопированы, сначала переместите локальные копии в резервную папку вне `.repo/local_manifests/`, затем повторите sync.

В `snippets/lineage.xml` оставлены общие дополнения для целевых Qualcomm-платформ и kernel build tools; ссылки на CAF-проекты других SoC удалены. В манифест включены оба целевых семейства ASUS и markw.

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
