# Дополнения манифеста LineageOS 20

`default.xml` подключает эти XML через `<include>`; копировать их в `.repo/local_manifests/` не нужно.

- `lineage.xml` — общие дополнения LineageOS/QCOM для платформ MSM8953 и SDM660, включая kernel build tools;
- `asus.xml` — device/vendor/kernel-репозитории ASUS X00TD и X01BD;
- `markw.xml` — device/vendor/kernel-репозитории Xiaomi Redmi 4 Prime (markw).

В манифесте включены оба семейства устройств. Выберите нужный lunch target при сборке: `lineage_X00TD-userdebug`, `lineage_X01BD-userdebug` или `lineage_markw-userdebug`.

## Важные ревизии

- Для X00TD/X01BD используется SonicBSV fork `system/sepolicy` на ветке `13.0`, содержащий изменения для этих устройств.
- QCOM display commonsys-intf использует SonicBSV fork на ветке `lineage-20.0`.
- В форке ядра markw нет отдельной ветки `lineage-20.0`; в `markw.xml` используется существующая ветка `master` ядра 4.9, как в ранней версии манифеста. Совместимость ядра нужно подтвердить фактической сборкой.

Если вы обновляете существующий checkout и ранее вручную копировали эти XML в `.repo/local_manifests/`, удалите или переместите локальные копии после сохранения нужных настроек: иначе проекты будут объявлены дважды.
