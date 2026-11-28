# ⚙️ Mount Modes Documentation / Документация режимов монтирования

## Navigation / Навигация

* 🇬🇧 [English](#english)
* 🇷🇺 [Русский](#русский)
* 🇺🇦 [Українська](#українська)
* 🇦🇲 [Հայերեն](#հայերեն)
* 🇨🇳 [中文](#中文)
* 🇯🇵 [日本語](#日本語)
* 🇪🇸 [Español](#español)
* 🇦🇪 [العربية](#العربية)
* 🇮🇳 [हिन्दी](#हिन्दी)
* 🇵🇱 [Polski](#polski)
* 🇩🇪 [Deutsch](#deutsch)

---

## <a id="русский"></a>🇷🇺 Русский

Установщик предлагает четыре режима. Номер режима совпадает с первым полем в `ext/modes.prop`, а название в меню совпадает с названием в WebUI.

| № | Режим | Ключ `-modes=` |
| :-: | :--- | :--- |
| 1 | 🧩 Metamodule (auto) | `meta` |
| 2 | 🍰 NakanoVFS | `vfs` |
| 3 | ⚡ OverlayFS Image | `overlayimg` |
| 4 | 💿 Static Mount (Legacy) | `legacy` |

Режимы 2 и 3 используют один и тот же путь монтирования: образ `odm.img` монтируется в `/mnt/DV/odm`. Различается то, как содержимое накладывается на `/odm`.

### Сравнение режимов

| Параметр | 🧩 Metamodule (auto) | 🍰 NakanoVFS | ⚡ OverlayFS Image | 💿 Static Mount (Legacy) |
| :--- | :--- | :--- | :--- | :--- |
| **Реализация** | Монтирование передаётся обнаруженному провайдеру | EROFS-образ + модуль ядра `nakanovfs.ko`, который перенаправляет пути `/odm` | EROFS-образ + OverlayFS поверх `/odm` | Выборочные bind-mount файлов и каталогов |
| **Хранение данных** | `odm/` или `system/odm/`, зависит от провайдера | `odm.img` (EROFS), изменения в `upperdir/` | `odm.img` (EROFS) | `odm/` в каталоге модуля |
| **Loop-устройство** | Зависит от провайдера | Да: `/mnt/DV/odm` | Да: `/mnt/DV/odm` | Нет |
| **Модуль ядра** | Не нужен | Нужен: `nakanovfs.ko` под ядро устройства | Не нужен | Не нужен |
| **Требования** | Установленный и включённый провайдер | Ядро, для которого есть `nakanovfs.ko`; root с правом `insmod` | `mkfs.erofs` при установке; EROFS, OverlayFS и loop в ядре | Существующие цели в `/odm`; поддержка bind-mount |
| **Горячее применение** | Да для NoMount, Hybrid Mount и FinaSU (VFS) | Да | Нет | Нет |

### 1. 🧩 Metamodule (auto)

Режим не содержит собственной реализации монтирования. Установщик копирует библиотеку метамодуля и определяет активный провайдер в таком порядке:

1. **FinaSU**: если root-решение отвечает на `ksud mount status`, провайдер определяется им (Magic Mount или VFS).
2. **Метамодуль**: модуль с `metamodule=1` в `module.prop` или известный ID модуля.
3. **Folk Mount API (builtin)**: если включён `.magic_mount_enable`.

Поддерживаемые провайдеры: **NoMount**, **Hybrid Mount**, **Mountify**, **Magic Mount rs**, **Folk Mount API**, **FinaSU** (Magic Mount и VFS). Если провайдер не найден, установщик предлагает выбрать другой режим или профиль вручную. Ручной профиль предполагает, что соответствующий движок установлен и включён отдельно.

**Hot Apply:** поддерживается для NoMount, Hybrid Mount и FinaSU в режиме VFS. Для остальных провайдеров горячее применение не заявлено, изменения применяются после перезагрузки.

### 2. 🍰 NakanoVFS

Режим использует модуль ядра `nakanovfs.ko`. Он собирается под ветку ядра устройства: для OnePlus Ace 5 это ядро 6.1.

**Установка:** `odm/` упаковывается в EROFS-образ `odm.img` (lz4hc, уровень 12, fragments, блок 65536). Если в `upperdir/` есть ваши изменения, они сливаются в образ.

**Загрузка:** образ монтируется только для чтения через loop в `/mnt/DV/odm`, после чего модуль ядра перенаправляет открытие путей под `/odm` в этот каталог. Точка монтирования, `/mnt/DV` и loop-устройство скрываются, поэтому на `/odm` не накладывается OverlayFS.

**Особенности**
- Изменения можно вносить в `upperdir/`: они сохраняются при обновлении модуля и попадают в образ при следующей установке.
- Горячее применение без перезагрузки (VFS hot-reload) доступно через WebUI.
- Если в прошлой загрузке модуль не завершил старт, он отключается, чтобы не зациклить загрузку. Чтобы включить его снова, переустановите модуль.

**Ограничения**
- Перенаправляются пути, переданные напрямую. Если путь идёт через символическую ссылку внутри `/odm`, перенаправления может не быть.
- Если для вашего ядра нет `nakanovfs.ko`, режим недоступен.

### 3. ⚡ OverlayFS Image

На этапе установки содержимое `odm/` упаковывается в EROFS-образ `odm.img` с параметрами lz4hc, уровень 12, fragments и блок 65536 с помощью `mkfs.erofs`, который входит в модуль. Для каталогов камеры и сенсоров выставляется opaque-флаг OverlayFS, после чего исходный `odm/` удаляется.

При загрузке образ монтируется только для чтения через loop в `/mnt/DV/odm`, затем OverlayFS накладывает его на `/odm` (`lowerdir=/mnt/DV/odm:/odm`).

**Требования и ограничения**
- При установке нужен встроенный `mkfs.erofs`; сборка образа может занять заметное время.
- В ядре должны быть поддержка EROFS, OverlayFS и loop.
- Горячее применение не поддерживается: изменения вступают в силу после перезагрузки.

### 4. 💿 Static Mount (Legacy)

Режим генерирует `post-fs-data.sh`, который использует `mount --bind`. Каталоги `lib64/camera`, `etc/camera/config`, `etc/devices_config`, `etc/sensor`, `etc/permissions`, `etc/temperature_profile` и `firmware/fastchg` монтируются целиком, но только если целевой каталог существует в `/odm`. Остальные файлы монтируются по одному и только если такой файл уже есть в `/odm`.

**Особенности**
- Не создаёт образ и не использует loop-устройство.
- Это выборочное монтирование, а не подмена всего дерева `/odm`.
- Работает, если в `/odm` есть нужные цели. Если их нет, соответствующие файлы просто не подключаются.
- Горячее применение не поддерживается.

### Рекомендации по выбору

- **Metamodule (auto)**: если на устройстве уже работает совместимый метамодуль или FinaSU. Mountify и Magic Mount rs — это провайдеры внутри этого режима, а не отдельные режимы.
- **NakanoVFS**: если есть `nakanovfs.ko` под ваше ядро и нужен горячий перезапуск без OverlayFS на `/odm`.
- **OverlayFS Image**: если модуля ядра нет, а ядро поддерживает EROFS, OverlayFS и loop.
- **Static Mount (Legacy)**: если остальные режимы не работают. Это самый простой вариант, но он заменяет меньше файлов.

---

## <a id="english"></a>🇬🇧 English

The installer offers four modes. The number matches the first field in `ext/modes.prop`, and the name in the menu matches the WebUI.

| No. | Mode | `-modes=` key |
| :-: | :--- | :--- |
| 1 | 🧩 Metamodule (auto) | `meta` |
| 2 | 🍰 NakanoVFS | `vfs` |
| 3 | ⚡ OverlayFS Image | `overlayimg` |
| 4 | 💿 Static Mount (Legacy) | `legacy` |

Modes 2 and 3 use the same mount path: the `odm.img` image is mounted at `/mnt/DV/odm`. They differ in how the contents are applied to `/odm`.

### Mode comparison

| Parameter | 🧩 Metamodule (auto) | 🍰 NakanoVFS | ⚡ OverlayFS Image | 💿 Static Mount (Legacy) |
| :--- | :--- | :--- | :--- | :--- |
| **Implementation** | Mounting is delegated to a detected provider | EROFS image + kernel module `nakanovfs.ko` that redirects `/odm` paths | EROFS image + OverlayFS over `/odm` | Selective bind mounts of files and directories |
| **Storage** | `odm/` or `system/odm/`, provider-dependent | `odm.img` (EROFS); your changes in `upperdir/` | `odm.img` (EROFS) | `odm/` in the module directory |
| **Loop device** | Provider-dependent | Yes, at `/mnt/DV/odm` | Yes, at `/mnt/DV/odm` | No |
| **Kernel module** | Not required | Required: `nakanovfs.ko` for the device kernel | Not required | Not required |
| **Requirements** | Installed and enabled provider | Kernel with a matching `nakanovfs.ko`; root with `insmod` | `mkfs.erofs` at install time; EROFS, OverlayFS and loop in the kernel | Existing targets under `/odm`; bind-mount support |
| **Hot Apply** | Yes for NoMount, Hybrid Mount and FinaSU (VFS) | Yes | No | No |

### 1. 🧩 Metamodule (auto)

This mode has no mounting code of its own. The installer copies the metamodule library and detects the active provider in this order:

1. **FinaSU**: if the root solution answers `ksud mount status`, FinaSU selects the provider (Magic Mount or VFS).
2. **Metamodule**: a module with `metamodule=1` in `module.prop`, or a known module ID.
3. **Folk Mount API (builtin)**: if `.magic_mount_enable` is present.

Supported providers: **NoMount**, **Hybrid Mount**, **Mountify**, **Magic Mount rs**, **Folk Mount API**, and **FinaSU** (Magic Mount and VFS). If no provider is found, the installer offers another mode or a manual profile. A manual profile assumes the corresponding engine is installed and enabled separately.

**Hot Apply** is supported for NoMount, Hybrid Mount, and FinaSU in VFS mode. For other providers, hot apply is not claimed and changes take effect after reboot.

### 2. 🍰 NakanoVFS

This mode uses the kernel module `nakanovfs.ko`, built for the device's kernel branch. For OnePlus Ace 5 this is kernel 6.1.

**Installation:** `odm/` is packed into the EROFS image `odm.img` (lz4hc, level 12, fragments, block size 65536). If `upperdir/` contains your changes, they are merged into the image.

**Boot:** the image is mounted read-only through a loop device at `/mnt/DV/odm`. The kernel module then redirects paths opened under `/odm` to that directory. The mount point, `/mnt/DV` and the loop device are hidden, so no OverlayFS is applied to `/odm`.

**Notes**
- You can make changes in `upperdir/`. They are kept when the module is updated and included in the image at the next install.
- Hot reload without reboot (VFS hot-reload) is available from the WebUI.
- If the previous boot did not finish, the module disables itself to prevent a boot loop. Reinstall the module to enable it again.

**Limitations**
- Only paths passed directly are redirected. Paths that go through a symbolic link inside `/odm` may not be redirected.
- If there is no `nakanovfs.ko` for your kernel, the mode is not available.

### 3. ⚡ OverlayFS Image

During installation, the contents of `odm/` are packed into the EROFS image `odm.img` with lz4hc, level 12, fragments and block size 65536, using the bundled `mkfs.erofs`. Overlay opaque flags are set on camera and sensor directories, and the source `odm/` directory is removed.

At boot the image is mounted read-only through a loop device at `/mnt/DV/odm`, and OverlayFS is applied over `/odm` (`lowerdir=/mnt/DV/odm:/odm`).

**Requirements and limitations**
- The bundled `mkfs.erofs` is required at install time. Building the image can take a noticeable amount of time.
- The kernel must support EROFS, OverlayFS and loop mounts.
- Hot Apply is not supported: changes take effect after reboot.

### 4. 💿 Static Mount (Legacy)

This mode generates `post-fs-data.sh`, which uses `mount --bind`. The directories `lib64/camera`, `etc/camera/config`, `etc/devices_config`, `etc/sensor`, `etc/permissions`, `etc/temperature_profile` and `firmware/fastchg` are bind-mounted as a whole, but only if the target directory exists under `/odm`. Other files are bind-mounted one by one, and only if the file already exists under `/odm`.

**Notes**
- No image is built and no loop device is used.
- This is selective mounting, not a replacement of the whole `/odm` tree.
- It works only where the targets exist in `/odm`. Missing targets are skipped.
- Hot Apply is not supported.

### Choosing a mode

- **Metamodule (auto)**: if a compatible metamodule or FinaSU is already working on the device. Mountify and Magic Mount rs are providers inside this mode, not separate modes.
- **NakanoVFS**: if `nakanovfs.ko` exists for your kernel and you want hot reload without OverlayFS on `/odm`.
- **OverlayFS Image**: if there is no kernel module and the kernel supports EROFS, OverlayFS and loop.
- **Static Mount (Legacy)**: if the other modes do not work. It is the simplest option, but it replaces fewer files.

---

## <a id="українська"></a>🇺🇦 Українська

Інсталятор пропонує чотири режими: 🧩 Metamodule (auto), 🍰 NakanoVFS, ⚡ OverlayFS Image і 💿 Static Mount (Legacy).

| Параметр | 🧩 Metamodule (auto) | 🍰 NakanoVFS | ⚡ OverlayFS Image | 💿 Static Mount (Legacy) |
| :--- | :--- | :--- | :--- | :--- |
| **Реалізація** | Монтування передається виявленому провайдеру | Образ EROFS + модуль ядра `nakanovfs.ko` | Образ EROFS + OverlayFS поверх `/odm` | Вибіркові bind-mount файлів і каталогів |
| **Зберігання** | `odm/` або `system/odm/`, залежно від провайдера | `odm.img`; ваші зміни в `upperdir/` | `odm.img` | `odm/` у модулі |
| **Вимоги** | Встановлений і увімкнений провайдер | `nakanovfs.ko` для ядра пристрою; root з правом `insmod` | `mkfs.erofs`; EROFS, OverlayFS, loop | Наявні цілі в `/odm` |
| **Hot Apply** | Так для NoMount, Hybrid Mount і FinaSU (VFS) | Так | Ні | Ні |

NakanoVFS перенаправляє відкриття шляхів під `/odm` на образ, змонтований у `/mnt/DV/odm`, і не накладає OverlayFS на `/odm`. OverlayFS Image накладає образ на `/odm` через OverlayFS. Static Mount монтує лише вибрані файли та каталоги, які вже є в `/odm`. Metamodule (auto) передає монтування знайденому провайдеру.

---

## <a id="հայերեն"></a>🇦🇲 Հայերեն

Տեղադրիչը առաջարկում է չորս ռեժիմ՝ 🧩 Metamodule (auto), 🍰 NakanoVFS, ⚡ OverlayFS Image և 💿 Static Mount (Legacy)։

| Պարամետր | 🧩 Metamodule (auto) | 🍰 NakanoVFS | ⚡ OverlayFS Image | 💿 Static Mount (Legacy) |
| :--- | :--- | :--- | :--- | :--- |
| **Իրականացում** | Մոնտաժը փոխանցվում է հայտնաբերված մատակարարին | EROFS պատկեր + `nakanovfs.ko` միջուկի մոդուլ | EROFS պատկեր + OverlayFS `/odm`-ի վրա | Ընտրովի bind-mount ֆայլերի և պանակների |
| **Պահպանում** | `odm/` կամ `system/odm/` | `odm.img`; ձեր փոփոխությունները `upperdir/`-ում | `odm.img` | `odm/` մոդուլում |
| **Պահանջներ** | Տեղադրված և միացված մատակարար | Ձեր միջուկի համար `nakanovfs.ko`; `insmod` թույլտվությամբ root | `mkfs.erofs`; EROFS, OverlayFS, loop | Գոյություն ունեցող թիրախներ `/odm`-ում |
| **Hot Apply** | Այո՝ NoMount, Hybrid Mount և FinaSU (VFS)-ի համար | Այո | Ոչ | Ոչ |

NakanoVFS-ը `/odm`-ի ուղիների բացումը վերահղում է `/mnt/DV/odm`-ում մոնտաժված պատկեր, առանց OverlayFS-ի։ OverlayFS Image-ը պատկերը դնում է `/odm`-ի վրա OverlayFS-ով։ Static Mount-ը մոնտաժում է միայն ընտրված ֆայլերն ու պանակները։

---

## <a id="中文"></a>🇨🇳 中文

安装程序提供四种模式：🧩 Metamodule (auto)、🍰 NakanoVFS、⚡ OverlayFS Image 和 💿 Static Mount (Legacy)。

| 参数 | 🧩 Metamodule (auto) | 🍰 NakanoVFS | ⚡ OverlayFS Image | 💿 Static Mount (Legacy) |
| :--- | :--- | :--- | :--- | :--- |
| **实现方式** | 交由检测到的提供程序处理挂载 | EROFS 镜像 + 内核模块 `nakanovfs.ko` | EROFS 镜像 + OverlayFS 叠加到 `/odm` | 选择性 bind mount 文件和目录 |
| **存储** | `odm/` 或 `system/odm/`，取决于提供程序 | `odm.img`；自定义修改放在 `upperdir/` | `odm.img` | 模块内的 `odm/` |
| **要求** | 已安装并启用的提供程序 | 与设备内核匹配的 `nakanovfs.ko`；具有 `insmod` 权限的 root | 安装时需要 `mkfs.erofs`；内核需支持 EROFS、OverlayFS、loop | `/odm` 中存在对应目标 |
| **热应用** | NoMount、Hybrid Mount 和 FinaSU（VFS）支持 | 支持 | 不支持 | 不支持 |

NakanoVFS 将对 `/odm` 路径的访问重定向到挂载在 `/mnt/DV/odm` 的镜像，不在 `/odm` 上叠加 OverlayFS。OverlayFS Image 通过 OverlayFS 将镜像叠加到 `/odm`。Static Mount 只挂载 `/odm` 中已存在的指定文件和目录。Metamodule (auto) 将挂载交给检测到的元模块。

---

## <a id="日本語"></a>🇯🇵 日本語

インストーラーには 🧩 Metamodule (auto)、🍰 NakanoVFS、⚡ OverlayFS Image、💿 Static Mount (Legacy) の 4 つのモードがあります。

| 項目 | 🧩 Metamodule (auto) | 🍰 NakanoVFS | ⚡ OverlayFS Image | 💿 Static Mount (Legacy) |
| :--- | :--- | :--- | :--- | :--- |
| **方式** | 検出されたプロバイダーにマウントを委任 | EROFS イメージ + カーネルモジュール `nakanovfs.ko` | EROFS イメージ + `/odm` 上の OverlayFS | 選択したファイル／ディレクトリの bind mount |
| **保存先** | `odm/` または `system/odm/`（プロバイダーによる） | `odm.img`；変更は `upperdir/` | `odm.img` | モジュール内の `odm/` |
| **要件** | インストール済みかつ有効なプロバイダー | 端末のカーネルに合う `nakanovfs.ko`；`insmod` 権限のある root | インストール時に `mkfs.erofs`；カーネルの EROFS、OverlayFS、loop | `/odm` に対応する対象が存在すること |
| **ホットアプライ** | NoMount、Hybrid Mount、FinaSU（VFS）で対応 | 対応 | 非対応 | 非対応 |

NakanoVFS は `/odm` のパスへのアクセスを `/mnt/DV/odm` にマウントされたイメージへ振り向けます。`/odm` に OverlayFS は重ねません。OverlayFS Image はイメージを OverlayFS で `/odm` に重ねます。Static Mount は `/odm` に既に存在する指定のファイルとディレクトリだけをマウントします。

---

## <a id="español"></a>🇪🇸 Español

El instalador ofrece cuatro modos: 🧩 Metamodule (auto), 🍰 NakanoVFS, ⚡ OverlayFS Image y 💿 Static Mount (Legacy).

| Parámetro | 🧩 Metamodule (auto) | 🍰 NakanoVFS | ⚡ OverlayFS Image | 💿 Static Mount (Legacy) |
| :--- | :--- | :--- | :--- | :--- |
| **Implementación** | El montaje lo hace el proveedor detectado | Imagen EROFS + módulo de kernel `nakanovfs.ko` | Imagen EROFS + OverlayFS sobre `/odm` | Bind mounts selectivos de archivos y carpetas |
| **Almacenamiento** | `odm/` o `system/odm/`, según el proveedor | `odm.img`; tus cambios en `upperdir/` | `odm.img` | `odm/` del módulo |
| **Requisitos** | Proveedor instalado y activado | `nakanovfs.ko` para el kernel del dispositivo; root con permiso `insmod` | `mkfs.erofs` al instalar; EROFS, OverlayFS y loop en el kernel | Destinos existentes en `/odm` |
| **Hot Apply** | Sí con NoMount, Hybrid Mount y FinaSU (VFS) | Sí | No | No |

NakanoVFS redirige el acceso a rutas de `/odm` hacia la imagen montada en `/mnt/DV/odm`, sin superponer OverlayFS a `/odm`. OverlayFS Image superpone la imagen a `/odm` mediante OverlayFS. Static Mount monta solo los archivos y carpetas seleccionados que ya existen en `/odm`.

---

## <a id="العربية"></a>🇦🇪 العربية

يعرض المثبّت أربعة أوضاع: 🧩 Metamodule (auto) و🍰 NakanoVFS و⚡ OverlayFS Image و💿 Static Mount (Legacy).

| المعيار | 🧩 Metamodule (auto) | 🍰 NakanoVFS | ⚡ OverlayFS Image | 💿 Static Mount (Legacy) |
| :--- | :--- | :--- | :--- | :--- |
| **التنفيذ** | يُفوَّض التركيب إلى المزوّد المكتشف | صورة EROFS + وحدة النواة `nakanovfs.ko` | صورة EROFS + OverlayFS فوق `/odm` | ربط انتقائي للملفات والمجلدات |
| **التخزين** | `odm/` أو `system/odm/` حسب المزوّد | `odm.img`؛ تعديلاتك في `upperdir/` | `odm.img` | `odm/` داخل الوحدة |
| **المتطلبات** | مزوّد مثبّت ومفعّل | `nakanovfs.ko` لنواة الجهاز؛ root مع صلاحية `insmod` | `mkfs.erofs` عند التثبيت؛ دعم EROFS وOverlayFS وloop في النواة | وجود الأهداف المقابلة في `/odm` |
| **التطبيق السريع** | مدعوم لـ NoMount وHybrid Mount وFinaSU (VFS) | مدعوم | غير مدعوم | غير مدعوم |

يعيد NakanoVFS توجيه الوصول إلى مسارات `/odm` إلى الصورة المركّبة في `/mnt/DV/odm` دون تطبيق OverlayFS على `/odm`. يطبّق OverlayFS Image الصورة فوق `/odm` عبر OverlayFS. يركّب Static Mount الملفات والمجلدات المحددة الموجودة في `/odm` فقط.

---

## <a id="हिन्दी"></a>🇮🇳 हिन्दी

इंस्टॉलर चार मोड देता है: 🧩 Metamodule (auto), 🍰 NakanoVFS, ⚡ OverlayFS Image और 💿 Static Mount (Legacy)।

| पैरामीटर | 🧩 Metamodule (auto) | 🍰 NakanoVFS | ⚡ OverlayFS Image | 💿 Static Mount (Legacy) |
| :--- | :--- | :--- | :--- | :--- |
| **कार्यान्वयन** | माउंटिंग खोजे गए प्रदाता को सौंपी जाती है | EROFS इमेज + कर्नेल मॉड्यूल `nakanovfs.ko` | EROFS इमेज + `/odm` पर OverlayFS | चुनिंदा फ़ाइलों और फ़ोल्डरों का bind mount |
| **स्टोरेज** | `odm/` या `system/odm/` (प्रदाता पर निर्भर) | `odm.img`; आपके बदलाव `upperdir/` में | `odm.img` | मॉड्यूल का `odm/` |
| **आवश्यकताएँ** | इंस्टॉल और सक्षम प्रदाता | डिवाइस कर्नेल के लिए `nakanovfs.ko`; `insmod` अधिकार वाला root | इंस्टॉल के समय `mkfs.erofs`; कर्नेल में EROFS, OverlayFS, loop | `/odm` में संबंधित लक्ष्य मौजूद हों |
| **Hot Apply** | NoMount, Hybrid Mount और FinaSU (VFS) के लिए हाँ | हाँ | नहीं | नहीं |

NakanoVFS `/odm` के पथों तक पहुँच को `/mnt/DV/odm` पर माउंट इमेज की ओर भेजता है, और `/odm` पर OverlayFS नहीं लगाता। OverlayFS Image इमेज को OverlayFS के जरिए `/odm` पर लगाता है। Static Mount केवल चुनी हुई फ़ाइलों और फ़ोल्डरों को माउंट करता है जो पहले से `/odm` में हैं।

---

## <a id="polski"></a>🇵🇱 Polski

Instalator oferuje cztery tryby: 🧩 Metamodule (auto), 🍰 NakanoVFS, ⚡ OverlayFS Image i 💿 Static Mount (Legacy).

| Parametr | 🧩 Metamodule (auto) | 🍰 NakanoVFS | ⚡ OverlayFS Image | 💿 Static Mount (Legacy) |
| :--- | :--- | :--- | :--- | :--- |
| **Implementacja** | Montowanie przekazane wykrytemu dostawcy | Obraz EROFS + moduł jądra `nakanovfs.ko` | Obraz EROFS + OverlayFS nad `/odm` | Selektywne bind-mounty plików i katalogów |
| **Przechowywanie** | `odm/` lub `system/odm/`, zależnie od dostawcy | `odm.img`; zmiany w `upperdir/` | `odm.img` | `odm/` w module |
| **Wymagania** | Zainstalowany i włączony dostawca | `nakanovfs.ko` dla jądra urządzenia; root z prawem `insmod` | `mkfs.erofs` przy instalacji; EROFS, OverlayFS i loop w jądrze | Istniejące cele w `/odm` |
| **Hot Apply** | Tak dla NoMount, Hybrid Mount i FinaSU (VFS) | Tak | Nie | Nie |

NakanoVFS przekierowuje dostęp do ścieżek `/odm` na obraz zamontowany w `/mnt/DV/odm`, nie nakładając OverlayFS na `/odm`. OverlayFS Image nakłada obraz na `/odm` przez OverlayFS. Static Mount montuje tylko wybrane pliki i katalogi, które już istnieją w `/odm`.

---

## <a id="deutsch"></a>🇩🇪 Deutsch

Der Installer bietet vier Modi: 🧩 Metamodul (auto), 🍰 NakanoVFS, ⚡ OverlayFS-Image und 💿 Statisches Einbinden (Legacy).

| Parameter | 🧩 Metamodul (auto) | 🍰 NakanoVFS | ⚡ OverlayFS-Image | 💿 Statisches Einbinden (Legacy) |
| :--- | :--- | :--- | :--- | :--- |
| **Implementierung** | Das Einbinden übernimmt der erkannte Provider | EROFS-Image + Kernelmodul `nakanovfs.ko` | EROFS-Image + OverlayFS über `/odm` | Selektive Bind-Mounts von Dateien und Verzeichnissen |
| **Speicherort** | `odm/` oder `system/odm/`, je nach Provider | `odm.img`; eigene Änderungen in `upperdir/` | `odm.img` | `odm/` im Modul |
| **Voraussetzungen** | Installierter und aktiver Provider | `nakanovfs.ko` für den Gerätekernel; Root mit `insmod`-Recht | `mkfs.erofs` bei der Installation; EROFS, OverlayFS und Loop im Kernel | Vorhandene Ziele unter `/odm` |
| **Hot Apply** | Ja für NoMount, Hybrid Mount und FinaSU (VFS) | Ja | Nein | Nein |

NakanoVFS leitet Zugriffe auf Pfade unter `/odm` auf das in `/mnt/DV/odm` eingebundene Image um und legt kein OverlayFS auf `/odm`. OverlayFS-Image legt das Image per OverlayFS auf `/odm`. Statisches Einbinden mountet nur die ausgewählten Dateien und Verzeichnisse, die bereits in `/odm` vorhanden sind.

---

## Changes / Изменения

- **Новое:** режим NakanoVFS и провайдер FinaSU. / **New:** NakanoVFS mode and FinaSU provider.
- **Изменено:** OverlayFS Image монтируется в `/mnt/DV/odm` (раньше `/mnt/ace5dv/odm`). Legacy переименован в Static Mount (Legacy).
- **Удалено:** режим OverlayFS Data. Mountify остаётся провайдером в режиме Metamodule.
