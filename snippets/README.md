# Локальные манифесты устройств (LineageOS 20)

Манифесты содержат общие LineageOS/QCOM-зависимости и device/vendor/kernel-репозитории целевых устройств:

- `lineage.xml` — очищенный набор дополнений LineageOS/QCOM для MSM8953 и SDM660;
- `asus.xml` — ASUS X00TD и X01BD, общая платформа SDM660;
- `markw.xml` — Xiaomi Redmi 4 Prime (markw).

Скопируйте нужные файлы в `.repo/local_manifests/` в дереве исходников (каталог создайте, если его нет):

```sh
mkdir -p .repo/local_manifests
cp /путь/к/manifest/snippets/lineage.xml .repo/local_manifests/lineage.xml
cp /путь/к/manifest/snippets/asus.xml .repo/local_manifests/asus.xml  # если собираете X00TD/X01BD
cp /путь/к/manifest/snippets/markw.xml .repo/local_manifests/markw.xml  # если собираете markw
repo sync -c --no-tags
```

`lineage.xml` нужен как общий манифест дополнений; добавляйте также манифест целевого устройства. В `default.xml` базовые проекты Android/LineageOS сохранены: удаление их ради сокращения синхронизации может сломать сборку. Из синхронизации по умолчанию исключены отдельные конфигурации эмуляторов, Google/Pixel и Android TV, не нужные этим Qualcomm-устройствам. При необходимости вернуть их можно удалить `notdefault` из соответствующих строк `default.xml`.

Очистка `lineage.xml` следует целевому набору MSM8953/SDM660 из истории SonicBSV: удалены ссылки на несовместимые SoC и неиспользуемые ATV/car/Pixel-манифесты, оставлены общие дополнения и добавлен `external/dwarves` для inline kernel build. Проект `system/sepolicy` в `default.xml` направлен на SonicBSV fork `13.0`, содержащий изменения для X00TD/X01BD; QCOM display commonsys-intf в `lineage.xml` также использует SonicBSV fork `lineage-20.0`.

Ревизии ASUS device/vendor/kernel и Xiaomi device/vendor сверены с ветками `lineage-20.0`. Для markw отдельной ветки ядра `lineage-20.0` нет; указан `master` ядра 4.9, как в ранней версии исходного манифеста. Совместимость ядра нужно подтвердить фактической сборкой.
