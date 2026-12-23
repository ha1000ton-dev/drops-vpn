# Drops VPN (Android)

Aplicativo `com.dropstecnologia.vpn.limitada` 0.6.5 da **Drops Tecnologia**: o
[NetBird para Android](https://github.com/netbirdio/android-client) 0.6.5 com o nome, o ícone e o servidor da Drops.
Projeto independente, **não** afiliado nem endossado pela NetBird GmbH.

## Código-fonte

O código completo, já modificado, está na release
[`0.6.5-1`](https://github.com/ha1000ton-dev/drops-vpn/releases/tag/0.6.5-1).
[`drops.patch`](drops.patch) mostra as alterações de texto em relação ao original:

| Parte | Commit de origem |
|---|---|
| `netbirdio/android-client` v0.6.5 | `2370dfa80de8906dd445ea81c40c8d89931b8cea` |
| `netbirdio/netbird` (pasta `netbird/`) | `1cbd780bbed539a0e8bd2f62b201110f9f81ba8c` |

## O que muda

- Nome, ícones, `applicationId` e servidor padrão.
- Permissão de ID de publicidade removida.
- Somente `arm64-v8a`, sem símbolos de depuração e com bibliotecas comprimidas, para diminuir o tamanho.

## Compilar

Com Android SDK, a versão do NDK indicada em `build-android-lib.sh`, Go, `gomobile` e `gobind`, na pasta do código:

```bash
echo "sdk.dir=$ANDROID_HOME" > local.properties
gomobile init
bash ./build-android-lib.sh 1cbd780
./gradlew assembleRelease -PversionName=0.6.5 -PversionCode=6005
```

Assine o APK com a sua própria chave usando `apksigner`.

## Licença

O aplicativo é distribuído sob a [GPL-3.0](LICENSE), a mesma do NetBird para Android. A pasta `netbird/` segue as
licenças indicadas nela (BSD-3-Clause e, em partes do servidor, AGPL-3.0). Copyright © NetBird GmbH e colaboradores;
modificações © Drops Tecnologia.
