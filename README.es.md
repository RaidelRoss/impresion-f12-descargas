# F12 Print para Rongta F12 en Windows

[Read in English](README.md)

Aplicación gratuita para imprimir **PDF, PNG y JPG** en la **impresora térmica Rongta F12** por USB o Bluetooth desde Windows. Permite reunir varios archivos en un solo trabajo, decidir qué páginas imprimir y ajustar cómo saldrán en el papel térmico.

**[Descargar Impresión F12 para Windows](https://github.com/RaidelRoss/impresion-f12-descargas/releases/latest)**

En la sección **Assets** de la versión, descarga el archivo **ImpresionF12-Setup-…-x64.exe**.

![Impresión F12 con una vista previa de un documento de prueba](capturas/vista-previa.jpg)

## Requisitos

- Windows 10 versión 2004 o posterior, o Windows 11. El instalador es para Windows de 64 bits (x64).
- Rongta F12 con papel térmico, conectada por USB o emparejada por Bluetooth en Windows.
- Controlador de Windows de Rongta. Busca **Controlador de impresora portátil A4 (Windows)**, que incluye la F12, en la [página del fabricante](https://www.rongtatech.com/es/driver-download/2/). En Windows, la cola de la impresora debe aparecer como **F12 Printer**.

El instalador incorpora el runtime de .NET y prepara Microsoft Edge WebView2 si hace falta. Para instalar WebView2 puede necesitar conexión a Internet. El instalador de Impresión F12 carece de firma digital y Windows puede mostrar un aviso de SmartScreen. Cada release incluye la suma SHA-256 del archivo.

## Versión e idioma

La barra superior muestra la versión instalada junto al nombre de la aplicación.

La app abre en inglés por defecto. Pulsa el engranaje de la cabecera y elige **Español**. La app recuerda tu elección.

## Primer trabajo

1. Instala el controlador y abre Impresión F12. Conecta el cable USB o empareja la F12 desde la configuración de Bluetooth de Windows. La cabecera indica **Rongta F12 · USB** cuando usas el cable. Por Bluetooth, muestra **Bluetooth emparejado** en reposo y un indicador verde cuando el enlace está activo. La app abre el enlace al imprimir o mover el papel. Si ambas conexiones están disponibles, usa USB.
2. Arrastra un PDF o una imagen a la ventana. Desde el panel izquierdo puedes añadir archivos, ordenar páginas, excluirlas o quitarlas.
3. Revisa la vista previa. Desde el panel derecho puedes ajustar el papel, los márgenes, la escala, la alineación, el contraste y las marcas de corte.
4. Pulsa **▶** para imprimir. Durante el trabajo el botón cambia a **⏸**. Vuelve a pulsar **▶** para reanudar, o pulsa **■** y confirma si quieres detenerlo.

## Al imprimir

La configuración de fábrica ajusta el documento al área imprimible, lo centra, usa un margen de 0 mm y activa las marcas de corte. Una sola línea discontinua separa las hojas y las copias. La distancia entre cortes se mantiene igual que en la primera hoja. Con las marcas activadas, la impresora solo avanza el papel extra para cortar al final del trabajo.

- **Impresión simple.** Imprime sin el retroceso inicial, con un ritmo adaptado a la cantidad de negro de cada tramo. Por Bluetooth, agrupa los datos de cada tramo y reduce la espera entre tramos.
- **Remarcado por página.** Da dos pasadas por tramos. Actívalo solo cuando necesitas reforzar el negro y el papel está plano y tiene espacio para retroceder.
- **Progreso estimado.** La línea azul aproxima el avance. Al pausar, puede seguir saliendo papel mientras termina el tramo en curso.
- **Movimiento manual.** Con la impresora libre puedes sacar 5 mm de papel o meter 15 mm previa confirmación.

Impresión F12 es un proyecto personal e independiente de Rongta. El instalador se ofrece gratis para instalar y usar la aplicación. Los componentes de terceros se rigen por sus propias licencias, incluidas en el instalador.
