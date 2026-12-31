# flash-release-next-updates

Публичный репозиторий готовых сборок **Flash Release Next** для Windows.

## Скачать

Откройте раздел **[Releases](../../releases/latest)** и выберите нужный выпуск:

- `FlashReleaseNext-<версия>-setup.exe` — установщик;
- `FlashReleaseNext-<версия>-portable.zip` — портативная папка;
- `FlashReleaseNext-<версия>-portable.exe` — однофайловый портатив;
- `FlashReleaseNext-<версия>-docs.zip` — документация.

## Обновления из программы

В настройках Flash Release Next укажите адрес подписанного манифеста:

```text
https://github.com/denzel519/flash-release-next-updates/releases/latest/download/manifest.json
```

Публичный ключ Ed25519 для проверки подписи:

```text
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEArGiptB00N/L3m00DyBTsyF1/lzxLgj7THg6wnHNfb8g=
-----END PUBLIC KEY-----
```

Манифест подписан ключом издателя. Файлы обновлений проверяются по SHA-256 и размеру.
