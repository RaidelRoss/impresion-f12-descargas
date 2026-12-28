# F12 Print for Rongta F12 on Windows

[Leer en español](README.es.md)

Free Windows app for printing **PDF, PNG, and JPG** on the **Rongta F12 thermal printer** over USB or Bluetooth. Combine multiple files into a single print job, decide which pages to print, and adjust how they look on thermal paper.

**[Download F12 Print for Windows](https://github.com/RaidelRoss/impresion-f12-descargas/releases/latest)**

Under **Assets**, download **ImpresionF12-Setup-…-x64.exe**.

![F12 Print showing a sample A4 document](capturas/vista-previa-en.jpg)

## Requirements

- Windows 10 version 2004 or later, or Windows 11, on a 64-bit PC (x64).
- A Rongta F12 with thermal paper loaded, connected by USB or paired over Bluetooth in Windows.
- The Rongta Windows driver. Find **A4 Portable Printer Driver (Windows)**, which lists the F12, on the [manufacturer's download page](https://www.rongtatech.com/driver-download/2/). The printer should appear in Windows as **F12 Printer**.

The installer includes the .NET runtime and installs Microsoft Edge WebView2 if needed. WebView2 setup may require an internet connection. The app installer is unsigned, so Windows may show a SmartScreen warning. Each release includes a SHA-256 checksum.

## Version and language

The top bar shows the installed version next to the app name.

The app starts in English by default. Click the **gear icon** in the top bar to switch between **English** and **Español**. The app remembers your choice.

## First print

1. Install the Rongta driver and open F12 Print. Use the USB cable or pair the F12 in Windows Bluetooth settings. The top bar shows **Rongta F12 · USB** over USB. With Bluetooth, it shows **Bluetooth paired** while idle and a green indicator when the link is active. The app opens the link automatically when you print or move the paper. If both connections are available, F12 Print uses USB.
2. Drag a PDF or image into the window. Use the left panel to add files and reorder, select, or remove pages.
3. Check the preview. Use the right panel to change the paper size, margins, scaling, alignment, contrast, and page cut marks.
4. Click **▶** to print. The button changes to **⏸** during a job and back to **▶** after pausing. To cancel the job, click **■** and confirm.

## Printing options

Factory settings fit the document to the printable area, center it on the page, use 0 mm margins, and enable cut marks. A single dotted line separates consecutive pages and copies. The distance between cuts stays the same as on the first page. With cut marks enabled, the printer feeds the extra paper for tearing only at the end of the job.

- **Single pass.** Prints without an initial reverse feed and adjusts how quickly it sends each section based on how much black it contains. Over Bluetooth, it groups the data for each section and reduces the wait between sections.
- **Double pass.** Prints twice in short sections on the selected page. Use it when you need darker output and the paper can move backward without folding.
- **Estimated progress.** The blue line approximates the print position. After pausing, the paper may keep moving until the current section finishes.
- **Manual paper feed.** While idle, feed out 5 mm or feed in 15 mm after confirming.

F12 Print is a personal project independent of Rongta. The installer is free to download and use. Third-party components have their own licenses, included in the installer.
