# GDevelop Yandex Mobile Ads SDK 8 — Cordova plugin 4.2.0

Поддерживается Android-сборка GDevelop/Cordova:

- Yandex Mobile Ads SDK 8.7.1;
- адаптивный sticky-баннер, который по умолчанию не перекрывает игру;
- App Open;
- interstitial;
- rewarded;
- Cordova Android 15.x, Android API 36, Build Tools 36.0.0;
- обратная совместимость с `window.SurvivalYandexAds` и событиями `survival:yandex:*`.

## Баннер без перекрытия интерфейса

Начиная с версии 4.1.0 баннер по умолчанию резервирует место сверху или снизу и уменьшает область Cordova WebView/GDevelop. Игровой интерфейс больше не остаётся под рекламой.

- `bannerWidthDp: 0` — адаптивная ширина по экрану;
- `bannerHeightDp: 0` — высота берётся из фактического размера, рассчитанного Yandex SDK;
- `bannerHeightDp: 100` — зарезервировать не менее 100 dp;
- `bannerReserveSpace: true` — уменьшать игровую область;
- `bannerReserveSpace: false` или `bannerOverlay: true` — показывать баннер поверх игры.

При скрытии или удалении баннера исходный размер игровой области автоматически восстанавливается.

Основной JS-объект: `window.GDevelopYandexAds`.

События: `gdevelop:yandex:initialized`, `bannerLoaded`, `bannerFailedToLoad`, `bannerShown`, `bannerHidden`, `appOpenLoaded`, `appOpenShown`, `appOpenDismissed`, `interstitialLoaded`, `interstitialShown`, `interstitialDismissed`, `rewardedLoaded`, `rewardedShown`, `rewarded`, `rewardedDismissed` и соответствующие события ошибок/кликов/показов.

Плагин содержит hook совместимости, который перед компиляцией выставляет compile/target API 36 и дополнительно проверяет код баннера.

## Обновление 4.2.0 / расширение 2.6.0 (SDK 8.7.1)

- Используется Yandex Mobile Ads SDK 8.7.1 (релиз от 1 декабря 2026 года).
- Официальный Maven-репозиторий `https://ads.maven.yandex.net/` подключается автоматически через Gradle-скрипт плагина с фильтрацией групп зависимостей.
- Идентификатор плагина, JavaScript API, события, форматы рекламы и настройки баннера не изменены.
- Android API 36 / Cordova Android 15.x сохранены.
- [Скачать расширение GDevelop 2.6.0 (JSON)](./YandexMobileAds_RU_2.5.9_FIXED_WIDTH.json?raw=true). Имя файла сохранено для совместимости со старыми ссылками.

### Обновление существующего проекта

Импортируйте JSON поверх существующего расширения `YandexMobileAds`. Заново экспортируйте Android-проект. Если собираете уже существующий локальный Cordova-проект, переустановите плагин, чтобы не использовать старую копию:

```sh
cordova plugin remove cordova-plugin-gdevelop-yandex-mobile-ads-sdk8
cordova plugin add https://github.com/artemkz147-ship-it/cordova-plugin-gdevelop-yandex-mobile-ads-sdk8.git#main
cordova prepare android
cordova build android
```

Проверьте в Logcat сообщения Yandex Ads об интеграции и инициализации версии 8.7.1, затем отдельно проверьте баннер, App Open, interstitial и rewarded на Android-устройстве. Для проверки используйте тестовые рекламные блоки. Сборка APK и проверка показов на устройстве для этого обновления ещё не выполнены.

Документация: [интеграция Android SDK](https://ads.yandex.com/helpcenter/ru/dev/android/quick-start), [история изменений](https://ads.yandex.com/helpcenter/ru/dev/android/changelog-android).
