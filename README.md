<div align="center">

<img src="imagenes/logo.png" width="96" alt="Logo de Brisa">

# Brisa

**Un navegador ligero para Windows, con pestañas verticales y bloqueador de anuncios.**

[![Última versión](https://img.shields.io/github/v/release/Quantumpulse477/brisa-releases?label=versi%C3%B3n&color=2F8F78)](../../releases/latest)
[![Descargas](https://img.shields.io/github/downloads/Quantumpulse477/brisa-releases/v0.16.11/Brisa-instalador-0.16.11.exe?label=descargas&color=2F8F78)](../../releases/latest)
![Windows 10 y 11](https://img.shields.io/badge/Windows-10%20%C2%B7%2011-2F8F78)

### [⬇ Descargar Brisa](../../releases/latest)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="imagenes/brisa-oscuro.png">
  <img src="imagenes/brisa-claro.png" alt="Brisa con la página de nueva pestaña y las pestañas en la barra lateral" width="860">
</picture>

</div>

## Qué tiene

- 🗂️ **Pestañas verticales** en una barra lateral que se pliega, a la izquierda o a la derecha, y pestañas fijadas.
- ⌨️ **Paleta de comandos** (Ctrl+L): busca, abre direcciones, salta entre pestañas y lanza cualquier acción desde el teclado.
- 🪶 **Poca memoria**: las pestañas que no usas se congelan y luego se duermen solas. Un contador muestra lo que gasta Brisa, con la misma cifra que el Administrador de tareas.
- 🛡️ **Bloqueador de anuncios y rastreadores** con las listas de EasyList y uBlock Origin, scriptlets contra los anuncios más pesados (también los de YouTube) y un botón para desactivarlo en una web concreta.
- 🧩 **Extensiones de Chrome**, desde la Chrome Web Store o desde una carpeta.
- 🔒 **Privacidad**: ventana privada, perfiles separados (trabajo, casa…), modo solo HTTPS, permisos de cada web bajo control y borrado de datos al cerrar.
- 📚 **Marcadores con carpetas**, que se importan de Chrome, Edge, Brave o Firefox; historial y lista de «Leer luego».
- 📥 **Descargas** en un panel propio, con pausa y reanudación.
- 🎨 **Tema claro u oscuro** (o el de Windows), modo oscuro forzado para todas las webs y modo zen sin distracciones.
- 📸 **Capturas** de lo que se ve o de la página entera, imprimir y guardar como PDF.
- 🔄 **Se actualiza sola**: descarga las versiones nuevas y se instalan con un clic, sin perder las pestañas.

## Instalar

1. Descarga `Brisa-instalador-<versión>.exe` de la [última versión](../../releases/latest).
2. Ábrelo y pulsa **Instalar**. Se instala solo para tu usuario, sin permisos de administrador.

> [!NOTE]
> El instalador no está firmado, así que Windows puede mostrar «Windows protegió su PC». Pulsa **Más información** y luego **Ejecutar de todas formas**.

Brisa funciona en Windows 10 y 11 con **Microsoft Edge WebView2**, que ya viene con Windows 11. Si falta, el instalador te lleva a la página de Microsoft para descargarlo.

## Actualizaciones

Desde la 0.7.0, Brisa mira aquí si hay una versión nueva al abrirse (y cada 12 horas). Si la hay, la descarga y comprueba su tamaño y su huella SHA-256 con los de `brisa-version.json`, que va publicado con cada versión. Cuando está lista aparece **Actualizar Brisa** en la barra lateral: al pulsarlo, Brisa se cierra, se instala la versión nueva y vuelve a abrirse con tus pestañas.

Se puede apagar en **Configuración › Sistema › Buscar versiones nuevas de Brisa**. Las versiones anteriores a la 0.7.0 hay que actualizarlas a mano una vez.

## Atajos

| Atajo | Acción |
|---|---|
| Ctrl+L / F6 | Paleta de comandos |
| Ctrl+T / Ctrl+W | Nueva pestaña / cerrar pestaña |
| Ctrl+Tab / Ctrl+Mayús+Tab | Pestaña siguiente / anterior |
| Ctrl+B | Mostrar u ocultar la barra lateral |
| Ctrl+D | Añadir o quitar marcador |
| Ctrl+Mayús+O | Marcadores |
| Ctrl+J | Descargas |
| Ctrl+Mayús+N | Ventana privada |
| Ctrl+, | Configuración |
| F11 | Modo zen |

## Desinstalar

Desde **Configuración de Windows › Aplicaciones**, busca Brisa y pulsa **Desinstalar**. Tus datos (historial, marcadores, contraseñas…) solo se borran si marcas la casilla para hacerlo.
