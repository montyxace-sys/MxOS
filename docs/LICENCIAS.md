# Licencias y código fuente — MxOS 1.1 Beta

MxOS se construye sobre software libre. Cada componente conserva su licencia;
el texto completo de cada paquete instalado está en
`/usr/share/doc/<paquete>/copyright` dentro del sistema.

## Componentes principales
- Núcleo Linux: GPL-2.0 (con la excepción habitual de módulos).
- Debian y la mayoría de paquetes: licencias libres variadas (GPL, LGPL,
  MIT, BSD, Apache…), según cada paquete.
- Xfce: GPL-2.0+ / LGPL-2.0+. LightDM: GPL-3.0+.
- Calamares: GPL-3.0+. Plymouth: GPL-2.0+.
- Firefox ESR y Betterbird: MPL-2.0 (y marcas de sus respectivos dueños).
- Wine: LGPL-2.1+. VLC: GPL-2.0+. LibreOffice: MPL-2.0 / LGPL-3.0+.
- Papirus: GPL-3.0. Inter: OFL-1.1. Noto Color Emoji: OFL-1.1 / Apache-2.0.
- Python: PSF. Pillow: MIT-CMU. ffmpeg: LGPL-2.1+ / GPL según módulos.
- Datos Open-Meteo: CC BY 4.0. Lista iptv-org: Unlicense (dominio público);
  los canales y marcas son de sus emisoras.
- Firmware no libre incluido para Wi-Fi/gráficos: licencias de cada
  fabricante, en `/usr/share/doc/firmware-*/copyright`. Es la parte no
  libre de la ISO y se incluye para que el hardware funcione al arrancar.

## Código fuente
El código de los paquetes Debian se obtiene en https://sources.debian.org
o con `apt-get source <paquete>` activando los repositorios `deb-src`.
Si distribuyes esta ISO, debes cumplir las licencias de sus componentes
(en especial, ofrecer el código fuente de los componentes GPL/LGPL).

## Apps propias MSoft y marca MxOS
© Monty / MSoft. El código propio de MxOS/MSoft se publica bajo
**GPL-3.0-or-later** (ver LICENSE en la raíz del repositorio), decidido
por Monty el 16-12-2026.
El nombre MxOS y el logo pingüino identifican al proyecto de MSoft;
Debian, Firefox, Windows y demás marcas son de sus dueños y su mención
no implica respaldo.
