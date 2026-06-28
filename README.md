# Google Studio

Uma aplicação Android desenvolvida com Android Studio e Gradle.

## Configuração

Este projeto está configurado com:
- Android SDK 34
- Java 11
- Gradle 7.4.2

## Build

### Compilar Debug APK
```bash
./gradlew assembleDebug
```

### Compilar Release APK
```bash
./gradlew assembleRelease
```

## GitHub Actions

O workflow automático `.github/workflows/build-apk.yml` faz:
- ✅ Checkout do código
- ✅ Configuração do Java 11
- ✅ Configuração do Android SDK
- ✅ Build com Gradle
- ✅ Compilação de APK Debug
- ✅ Compilação de APK Release
- ✅ Upload dos artefatos

O workflow é acionado automaticamente em:
- Push para `main` ou `develop`
- Pull requests para `main` ou `develop`
