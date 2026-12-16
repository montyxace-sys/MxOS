# Cambios — MxOS

## 1.1 Beta — 14-12-2026 (preparada, sin publicar)
La 1.0 publicada hoy (beta-6 64 bits / beta-1 32 bits) queda como está.
Esta 1.1 es la siguiente ISO, para probar antes de publicar.

### Nuevo
- Apps propias nuevas: Mnotas 1.0.1, Mpaint 1.0.1, Mclima 1.0.1,
  Mreloj 1.0.1, Mconversor 1.0.1, Mmusica 1.0.0, Mgaleria 1.0.0 y
  Moptimiza 1.0.0 (limpieza/arranque/sistema, nada borra sin confirmar).
- Ayuda de MxOS y Acerca de MxOS en español, créditos, licencias,
  changelog y documentación.
- Mzip y Betterbird actualizados con permisos corregidos.
- Optimización de arranque: sin esperar a la red, CUPS por socket,
  fstrim semanal, zram lz4 y ajustes de caché de disco.

### Duplicadas retiradas (y por qué)
- Thunderbird: había tres correos. Queda Betterbird (completo, derivado
  de Thunderbird) y Mbird (propio, ligero).
- GIMP: Mpaint + Mphoto cubren al usuario medio; GIMP se puede instalar
  desde la tienda si se necesita.
- Ristretto (visor Xfce): lo sustituye Mgaleria.
- Mousepad: lo sustituye Mnotas, también para texto plano.
- Synaptic: queda la tienda de software gráfica.
- Blueman: Bluetooth desactivado en MxOS; el applet solo estorbaba.
- Git: herramienta de desarrollo, no de usuario medio; instalable.
- Firmware de servidor/datacenter (Netronome, NVIDIA Tesla, Marvell
  Prestera, Cavium, QLogic, Myricom, NetXen, Broadcom bnx2x): no es de
  PC domésticos antiguos. Se mantiene Wi-Fi, gráficos y sonido comunes.

### Conocido / pendiente
- Msearch 1.0.0 nuevo (WebKitGTK 4.1 del sistema, DuckDuckGo) sustituye
  al MiSearch 0.1.3 roto, retirado. Firefox ESR sigue por defecto.
- Mfiles 1.0.0 nuevo: explorador de archivos propio con pestañas, doble
  panel, comprimidos como carpetas y vista previa con Espacio; queda en
  el panel y como gestor de carpetas por defecto (Thunar sigue dentro).
- Instalador Calamares: verificado el asistente y el inicio de copia en
  VM; instalación completa + arranque instalado aún sin verificar.
- Iconos Canva definitivos de Monty integrados en la beta.

## 1.0 — 13/14-12-2026
- 64 bits live probada en USB real; 32 bits live probada en Lenovo viejo.
- Instalador Calamares añadido en beta-6 (en pruebas).
- 14 apps propias integradas, tema MxOS Fluent, logo pingüino.
