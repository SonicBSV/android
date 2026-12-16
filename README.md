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

Создавай ключи сразу в `vendor/lineage-priv/keys`, не перемещай их через временный каталог. Скрипт ниже генерирует недостающие пары из набора, используемого в примере crDroid для стандартных ключей Android; существующие полные пары оставляет нетронутыми, а при частично существующей паре останавливается, чтобы ничего не перезаписать. Подставь те же данные `subject`, что и для уже созданных ключей; не задавай пароль.

```sh
cd ~/LOS20 || exit
subject='/C=US/ST=State/L=City/O=Organization/OU=Android/CN=Android/emailAddress=you@example.com'
keys_dir=vendor/lineage-priv/keys
mkdir -m 700 -p "$keys_dir"

key_list='bluetooth media networkstack nfc platform releasekey sdk_sandbox shared testkey verifiedboot'

# Check every existing pair first. Do not generate anything if any pair is partial.
for key in $key_list; do
  private="$keys_dir/$key.pk8"
  public="$keys_dir/$key.x509.pem"
  if { [ -e "$private" ] && [ ! -f "$private" ]; } ||
     { [ -e "$public" ] && [ ! -f "$public" ]; }; then
    echo "Unexpected file type for $key; inspect $private and $public" >&2
    exit 1
  elif [ -e "$private" ] && [ ! -e "$public" ] ||
       [ ! -e "$private" ] && [ -e "$public" ]; then
    echo "Incomplete key pair for $key; inspect $private and $public" >&2
    exit 1
  fi
done

# Keep complete pairs and generate only pairs where both files are absent.
for key in $key_list; do
  private="$keys_dir/$key.pk8"
  public="$keys_dir/$key.x509.pem"
  if [ -f "$private" ] && [ -f "$public" ]; then
    echo "Keeping existing key pair: $key"
  else
    # LOS 20 make_key may return 1 from its EXIT trap even after producing both files.
    if ./development/tools/make_key "$keys_dir/$key" "$subject"; then
      make_key_status=0
    else
      make_key_status=$?
    fi
    if [ -f "$private" ] && [ -f "$public" ]; then
      echo "Generated key pair: $key (make_key exit status: $make_key_status)"
    else
      echo "make_key did not produce a complete pair for $key (exit status: $make_key_status)" >&2
      exit 1
    fi
  fi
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
