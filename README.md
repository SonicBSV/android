# SonicBSV Android manifest — LineageOS 20

Этот репозиторий содержит основной `repo`-манифест и локальные дополнения для сборки LineageOS 20 (Android 13) на устройствах:

- ASUS Zenfone Max Pro M1 — `X00TD` (SDM660);
- ASUS Zenfone Max Pro M2 — `X01BD` (SDM660);
- Xiaomi Redmi 4 Prime — `markw` (MSM8953).

`default.xml` восстановлен к исходному манифесту LineageOS 20. Целевые отличия: общая LineageOS policy, деревья ASUS/Redmi, SonicBSV fork `system/sepolicy` для X00TD/X01BD и SonicBSV fork `vendor/qcom/opensource/commonsys-intf/display`. `device/lineage/sepolicy` включён как зависимость QCOM policy: он содержит декларации SELinux-свойств, используемых деревьями MSM8953/SDM660. Отдельные CAF-проекты `audio`, `display` и `media` для MSM8953/SDM660 не добавляются: для целевых деревьев они не нужны.

## Синхронизация исходников

```sh
repo init -u https://github.com/SonicBSV/android.git -b arena/dc195a9b-android --git-lfs
repo sync -c --no-tags
```

`default.xml` автоматически включает `snippets/lineage.xml`, `snippets/asus.xml` и `snippets/markw.xml`. Не копируйте эти файлы в `.repo/local_manifests/`: это создаст дубли проектов и ошибку `duplicate path`. Если они уже были скопированы, сначала переместите локальные копии в резервную папку вне `.repo/local_manifests/`, затем повторите sync.

В `snippets/lineage.xml` оставлены общие дополнения для целевых Qualcomm-платформ и kernel build tools; ссылки на CAF-проекты других SoC удалены. В манифест включены оба целевых семейства ASUS и markw.

## Подпись сборки своими ключами (LineageOS 20)

Для этой сборки храни ключи в локальном `vendor/lineage-priv/keys`. В используемом `vendor/lineage/config/common.mk` есть `-include vendor/lineage-priv/keys/keys.mk`, поэтому отдельный hook в `vendor/extra` не нужен. Поскольку include необязательный, отсутствие `keys.mk` не останавливает сборку и оставляет сертификат по умолчанию (`testkey`).

Если ключи ещё не созданы, генерируй их прямо в приватном каталоге. Подставь свои данные в `subject`; не задавай пароль ключам.

```sh
cd ~/LOS20 || exit
subject='/C=US/ST=State/L=City/O=Organization/OU=Android/CN=Android/emailAddress=you@example.com'
keys_dir=vendor/lineage-priv/keys
mkdir -m 700 -p "$keys_dir"

for key in releasekey platform shared media networkstack testkey bluetooth sdk_sandbox verifiedboot; do
  test ! -e "$keys_dir/$key.pk8" && test ! -e "$keys_dir/$key.x509.pem" || {
    echo "$keys_dir/$key already exists; stopping to avoid overwriting keys"; exit 1;
  }
done
for key in releasekey platform shared media networkstack testkey bluetooth sdk_sandbox verifiedboot; do
  ./development/tools/make_key "$keys_dir/$key" "$subject" || exit 1
done
```

Добавь настройку в подключаемый `keys.mk`, если файла ещё нет:

```sh
if [ ! -e "$keys_dir/keys.mk" ]; then
  printf '%s\n' 'PRODUCT_DEFAULT_DEV_CERTIFICATE := vendor/lineage-priv/keys/releasekey' > "$keys_dir/keys.mk"
else
  grep -n 'PRODUCT_DEFAULT_DEV_CERTIFICATE' "$keys_dir/keys.mk"
fi
```

Не публикуй `vendor/lineage-priv/keys`; храни отдельную резервную копию — эти ключи нужны для совместимых обновлений. После lunch проверь выбранный сертификат командой `get_build_var PRODUCT_DEFAULT_DEV_CERTIFICATE`: ожидается `vendor/lineage-priv/keys/releasekey`. Если команда ничего не выводит, проверь, что `keys.mk` действительно существует, содержит эту переменную и подключается используемым `common.mk`.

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
