<!--
SPDX-FileCopyrightText: 2026 Nextcloud GmbH and Nextcloud contributors
SPDX-License-Identifier: GPL-2.0-or-later
-->

# Источники и лицензии

Форк основан на [Nextcloud Desktop](https://github.com/nextcloud/desktop), авторы Nextcloud GmbH, Nextcloud contributors и исторические ownCloud contributors указаны в исходных SPDX/copyright headers. Последняя установленная база —35.0.1; текущие исходники Unreleased0.6.8 перенесены с master cc930c7ce5703c37c40cd1b8dc84e1c6c9f1d119 относительно ad4a8503bcbb1749ea4f5955a65688cbe32305df; метаданные Git snapshot не заменяют историю upstream. Локальные изменения форка, включая pending connectionName, описаны в FORK.md/CHANGELOG/DEVELOPMENT_LOG.

Сохранены COPYING и LICENSES/, REUSE metadata и per-file SPDX. Они являются источником применимых условий; этот индекс не меняет лицензию чужих файлов. Основной код GPL-2.0-or-later; часть существующих тестов имеет собственные CC0 headers, их не заменять. Новые файлы этого среза имеют GPL-2.0-or-later headers по правилам проекта.

Сторонние компоненты src/3rdparty имеют собственные headers и документы; CMake scripts также содержат cmake/modules/COPYING-CMAKE-SCRIPTS. Swift dependencies/версии определяются Package.swift/Package.resolved; не представлять все зависимости как одну лицензию проекта. Полный dependency/license audit перед распространением остаётся необходимым, этот документ не объявляет его выполненным.

Новых внешних зависимостей и заимствованных фрагментов кода для local connectionName не добавлено. Работа использует существующие Account/QSettings/Qt Widgets и public NSFileProviderManager APIs; Apple API declarations не копировались как реализация. Ранее исследованный недокументированный naming plist key описан отдельно с доказательствами, без включения реализации Apple в исходники.

При коммите AI-assisted content требуется Assisted-by с фактическим именем/моделью агента; Signed-off-by добавляет только человек. Текущий срез выполнялся Codex и делегированными GPT-6.1 Sol агентами; это не copyright attribution внешнему разработчику. Репозиторий origin — приватный sawabeckham/nextcloud-fork; публичных PR/issue/комментариев от имени владельца не отправлялось.


Установщик0.6.6: новое graceful-quit поведение и тесты написаны в проекте, внешние фрагменты/зависимости не добавлены. Использованы существующий CLI Nextcloud Application::parseOptions(--quit), системные launchctl/sudo/pgrep/stat/id/sleep; прежние атрибуции Nextcloud/ownCloud в installer scripts сохранены. Новые test sources GPL-2.0-or-later/SPDX.


## Полный source import master —07.11.2026

Официальный источник https://github.com/nextcloud/desktop/commit/cc930c7ce5703c37c40cd1b8dc84e1c6c9f1d119; diff относительно ad4a8503bcbb1749ea4f5955a65688cbe32305df (v35.0.1). Авторство сохранено per-file SPDX/copyright и в официальной истории; все incoming файлы происходят из upstream, не объявляются нашей оригинальной реализацией. Local adaptations: exact-ID auxiliary guard/root label overlay в Extension/FileProviderExtension.swift и Item/Item.swift; native queue/display names в fileproviderdomainmanager/settingscontroller и swizzled FileProviderXPCUtils tests. Protected AGENTS и Transifex translations не заменяются; это явные исключения к полному импорту.

Новая upstream зависимость GRDB.swift (https://github.com/groue/GRDB.swift, MIT, copyright Gwendal Roué и участники — точный текст проверять в license зависимостей). Package.swift требует from7.11.0; реально проверен7.12.0/rev92a554cd0d5e8d67cb18993c6054e73fe42c066c. Локальный checkout LICENSE проверен: Copyright(C)2015–2025 Gwendal Roué, стандартные MIT terms. NextcloudKit повышен upstream до from7.6.3. Фактически RealmSwift20.0.6/realm-core20.1.5; RealmSwift from20.0.5 ещё нужен для legacy import, прежняя лицензия сохраняется. Новый полный dependency/license audit перед распространением не заявляется выполненным. Код cancellation/scanning/GRDB и соответствующие тесты сохраняют upstream GPL headers, существующие COPYING/LICENSES не удаляются.


## Выборочный перенос macOS fixes — 11.11.2026

Источник — официальный nextcloud/desktop; полная основа остаётся master `cc930c7ce5703c37c40cd1b8dc84e1c6c9f1d119`, этот этап не является новым полным master import. Переносятся production diffs и соответствующие regression tests:

- [PR11030](https://github.com/nextcloud/desktop/pull/11030), author commit `fd862b05bddcfb05c9b08b477d5ffdb10cbdc690`, merge `c4963aa0780417ee8e9d3c167cd05530955c0976`: working-set scan stale-path404/current upload status, автор Julius van der Vaart.
- [PR11024](https://github.com/nextcloud/desktop/pull/11024), author commit `de3498ec1ce0c0d048bd2131564c2bd7d9229cc2`, merge `4767b541a5a02e72e7add297ea4dc6e3f8532a93`: parent-listed permissions, автор Julius van der Vaart; upstream Co-Authored-By Claude Opus5.5.
- [PR11253](https://github.com/nextcloud/desktop/pull/11253), author commit `10d065951dea5429acf55b0374b9be70d1471b2b`, merge `8fa118b4f48ac48cf02499b808b7b099e4feb05f`: ignored-package warning, автор Julius van der Vaart; upstream Co-Authored-By Claude Opus5.5.
- [PR11145](https://github.com/nextcloud/desktop/pull/11145), author commit `2e13396d6ce4050fdc10044548959cc213a17d37`: client certificate selection/cached bytes, C++/QML и regression tests; автор Fabian Ising (GitHub Murgeye).

Существующие per-file SPDX/Nextcloud copyright и лицензии сохранены; новых внешних зависимостей нет. Шесть затронутых production-файлов Swift package имеют LGPL-3.0-or-later; C++/QML PR11145 сохраняют свои GPL-2.0-or-later headers. Применимость лицензий каждого теста определяется его сохранённым SPDX; общий GPL репозитория не заменяет LGPL Swift package. Upstream AI disclosure/trailers отражают происхождение, а не передачу copyright модели. Наши адаптации/дополнительные проверки описаны в итоговом DEVELOPMENT_LOG. Этот перенос не является отправкой upstream PR и не добавляет от имени владельца DCO Signed-off-by.


ARM64 packaging gate11.11 написан локально на существующих Pythonstdlib и Apple lipo/codesign, без новых external code/dependencies. Известные Mach-O magic constants являются форматом, не включением сторонней реализации; прежние GPL-2.0-or-later SPDX обоих затронутых файлов сохранены. Только diagnostic tests временно компилируют Intel/universal/arm64e fixtures, эти файлы не входят в продукт и удалены после проверки.


11.11.2026 relocation0.6.4: все11existingpublicassets (PKG, Qt/non-Qt/projectsource companions, source manifest, AUTHORS, GPLv2/GPLv3, build/relink/source README, SHA256SUMS) скопированы побайтно в Releases того же publicsource repo. GitHubserverSHA256/size всехassets и anonymousPKG pin совпали. Это сохранение опубликованного комплекта и авторства, не новыйfulllicenseaudit/reproduciblebuildclaim. Historicaltagbaseb8a3273 не включает тогдаdirty0.6.4source: source-review+companions остаются предоставленнымsnapshot. Другие owner-source repos не раскрывались.


## 16.12.2026 — выборочный перенос исправлений Nextcloud Desktop

Исходники и тесты перенесены с сохранением SPDX каждого файла (Swift-изменения File Provider Kit — LGPL-3.0-or-later; для C++ см. заголовки конкретных файлов). Новых зависимостей в коде нет.

| Источник | Коммиты / автор | Модули |
|---|---|---|
| [#10704](https://github.com/nextcloud/desktop/pull/10704), stable-35 [#11343](https://github.com/nextcloud/desktop/pull/11343) | `872bf7c660e9bbf0e68ba6221350ff2df9ed2c9a`, Camila Ayres | File Provider Kit: база, выдача Finder, создание элементов, регрессии пустого ID |
| [#11057](https://github.com/nextcloud/desktop/pull/11057), stable-35 [#11409](https://github.com/nextcloud/desktop/pull/11409) | `4ec534971394c0a01c22af8b149719f2b36a38a5`, `b84508bdcb0da8a7119ff751dcfab9243f7d1d33`, Claudio Cambra | File Provider Kit: materialized enumeration, тестовый enumerator и регрессии страниц |
| [#11403](https://github.com/nextcloud/desktop/pull/11403), stable-35 [#11417](https://github.com/nextcloud/desktop/pull/11417) | `f804d934b5a0b0e37ba0001791540046acd77afd`, Claudio Cambra | AccountSettings, FolderDefinition, FolderTest |
| [#11573](https://github.com/nextcloud/desktop/pull/11573) | `a42bad481c0b8e5a298120f916750f5e857ec501`, krotkeN (имя в Git) | DateFieldBackend и тест часовых поясов |

## 17.12.2026 — движок синхронизации и сборка macOS

Источники взяты из [Nextcloud Desktop 35.0.6](https://github.com/nextcloud/desktop/releases/tag/v35.0.6), тег `v35.0.6`, коммит `24f5fe9`. Сохранены исходные заголовки Nextcloud GmbH and Nextcloud contributors и ownCloud. Зависимости и канал распространения не изменились.

| Источник | Коммиты / автор | Применение в форке |
|---|---|---|
| [#11463](https://github.com/nextcloud/desktop/pull/11463) | `48b69274aaaf9f34b34e14534ddc15d2fa05ce66`, Claudio Cambra | Настройка ключа Sparkle, шаблон Info.plist и CMake-тест. GPL-2.0-or-later. |
| [#11571](https://github.com/nextcloud/desktop/pull/11571) | `9d66a9c448862eddb4f30aa31f998a96b987d3ca`, `a4630f75618248adc0df99df8806fc116115ac0f`, Claudio Cambra | Регистрация тестов на macOS (GPL-2.0-or-later) и переносимая проверка конфликта имён в SyncEngine (CC0-1.0). |
| [#11581](https://github.com/nextcloud/desktop/pull/11581) | `c3005e3f994501ce7ddef6cb32c8760e5eda4542`, Claudio Cambra | Проверка виртуальных типов в discovery (GPL-2.0-or-later). В форке условие вынесено в ProcessDirectoryJob для прямой проверки в LocalDiscoveryTest. |
| [#11651](https://github.com/nextcloud/desktop/pull/11651) | `8acf363950237a983d51907bd129260e5257623c`, Matthieu Gallien | Порядок обновления журнала в SyncJournalDb (LGPL-2.1-or-later). Сохранено локальное освобождение блокировки версии перед изменением схемы. |

Новые регрессионные сценарии форка в `testlocaldiscovery.cpp` и `testsyncjournaldb.cpp` распространяются на условиях соответствующих файлов (CC0-1.0).

## 0.7.0 — материалы сборки 17.12.2026

Код приложения и сборочные сценарии распространяются с оригинальными SPDX и файлами COPYING, AUTHORS.md и LICENSES. Для сборки с Qt сохраняется ранее применявшийся вариант GPLv3 в рамках предоставленных лицензий. Условия отдельных библиотек сохраняются. Сопутствующие архивы содержат исходники Qt 6.12.0, рецепты и патчи, остальные зависимости Homebrew, KDSingleApplication 1.2.1, Swift-пакеты и исходники подмодулей. Для этой сборки проверены новые исходники D-Bus 1.16.4, HarfBuzz 15.2.0, KArchive 6.32.0 и QtKeychain 0.18.0 по контрольным суммам соответствующих формул. Реальные ревизии интеграции включают [NextcloudKit 7.8.3](https://github.com/nextcloud/NextcloudKit/commit/45a88d5291b6dbbb056aa47a0ccf1166ed2170c7) и [GRDB.swift 7.12.0](https://github.com/groue/GRDB.swift/commit/92a554cd0d5e8d67cb18993c6054e73fe42c066c) с SQLiteCustom/src `69395d1f72e61f37cf2e5164c054d85c80d5481c`. Файлы лицензий и перечень ревизий входят в комплект исходников. Это сведения о происхождении сборки, побитовая воспроизводимость не проверялась.
