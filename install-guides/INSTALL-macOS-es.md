# Instalar Jenila Mix en macOS

Jenila Mix es gratuito.

## 1. Descargar y copiar

1. Abre la **[última versión](https://github.com/jenila-app/jenila-mix/releases/latest)** y descarga
   `jenila-mix-<version>-macos-arm64.dmg`.
2. Abre el archivo descargado.
3. Arrastra **Jenila Mix** a la carpeta **Aplicaciones**.
4. Expulsa el disco «Jenila Mix» desde la barra lateral del Finder.

## 2. Abrir

Abre **Jenila Mix** desde Aplicaciones. macOS lo comprueba una vez y te pide
confirmar que quieres abrir una aplicación descargada de internet: haz clic en
**Abrir**.

## Verificar la descarga (opcional)

Cada versión incluye la suma SHA-256 de la imagen de disco en `SHA256SUMS.txt`:

```sh
shasum -a 256 ~/Downloads/jenila-mix-*-macos-arm64.dmg
```

El valor debe coincidir con el publicado en la versión.

## Primer uso

- Jenila Mix solicita acceso a las carpetas de música que añadas; nunca las sube a internet.
- El primer inicio muestra un breve recorrido de bienvenida. Puedes repetirlo desde **Ajustes › Acerca de**.
- Los modelos de IA se descargan solos en el primer inicio, una sola vez, desde Hugging Face, y se verifican antes de usarlos. La separación de stems y el análisis neural de tempo y tonalidad los necesitan; mientras tanto, los stems no están disponibles y el análisis es más simple. **Ajustes › Análisis** muestra el progreso y la licencia de cada modelo.

## Actualizar

Descarga la nueva versión y sustituye la aplicación en Aplicaciones. Tu
biblioteca, ajustes y análisis se conservan.

## Desinstalar

Mueve Jenila Mix de Aplicaciones a la Papelera. Sus datos están en
`~/Library/Containers/com.jenila.mix`; elimina esa carpeta para borrarlos también.
