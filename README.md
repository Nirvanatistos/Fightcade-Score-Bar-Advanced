# Fightcade Score Bar Advanced

Fightcade Score Bar Advanced mejora la barra de partidas online de Fightcade FBNeo. Se activa automáticamente al iniciar una partida, tanto si participas como si la ves en directo.

**Versión del mod:** 1.2  
**Compatibilidad:** Fightcade 2.1.45 para Windows, con FBNeo 0.2.97.44-55.

## Características

- **Marcador en vivo.** Los puntajes muestran las victorias del set y cambian con una transición suave. El `VS` queda fijo en el centro de la barra, con los puntajes y los nicks a ambos lados.
- **Banderas y rangos.** Cada bandera se ajusta al tamaño de la barra y aparece en su extremo, con el rango al lado. Si el jugador todavía está sin rango, se muestra `?`.
- **Animación de entrada.** Aparecen en orden el fondo de la barra, las banderas y los rangos, el bloque inferior y, finalmente, los nicks, los puntajes y el `VS`.
- **Avisos durante el set.** `Win` y `Lose` aparecen junto a los nicks durante unos tres segundos tras cada punto. En partidas ranked, `Match Point` indica que falta una victoria para ganar el set. Al completarlo, se muestran `Winner` y `Loser` antes de la salida animada.
- **Información inferior.** El contador de espectadores aparece centrado sobre `Ranked Match (FT…)` o `Unranked Match`. El texto del tipo de partida se dibuja sin fondo.
- **Personalización.** El mod respeta `Big Overlay`. El instalador conserva los archivos `background.png` y `spectators.png` de tu carpeta `emulator\fbneo\ui`.

## Instalación

1. Descarga `fightcade score bar advanced.exe` desde **Releases**.
2. Cierra Fightcade y cualquier ventana de FBNeo.
3. Ejecuta el instalador y usa **Examinar** para seleccionar la carpeta que contiene `Fightcade2.exe`.
4. Revisa el resumen de archivos y completa la instalación.

El instalador reemplaza `emulator\fbneo\fcadefbneo.exe` y ajusta las opciones del overlay en `emulator\fbneo\config\fcadefbneo.ini`, conservando los demás ajustes. Cada instalación crea su propio respaldo en `Score Bar Advanced\Respaldos`. El archivo `Fightcade Score Bar Advanced - Changelog.txt` registra los cambios y la ubicación del respaldo.

## Cómo volver al original

Cierra Fightcade y FBNeo. Busca en el changelog el respaldo correspondiente a la instalación que quieres revertir. Para volver a la versión original de Fightcade, usa el respaldo anterior a la primera instalación del mod.

- Copia `fcadefbneo.exe` del respaldo a `emulator\fbneo\`.
- Copia `fcadefbneo.ini` del respaldo a `emulator\fbneo\config\`. Si esa instalación creó el `.ini` desde cero, el changelog indica cómo retirarlo.

## Firma y licencia

El instalador v1.2 no tiene firma Authenticode. Windows SmartScreen puede mostrar un aviso de editor desconocido. Microsoft Defender no encontró amenazas en el análisis local del instalador publicado para esta versión.

El mod se basa en [Fightcade FBNeo](https://github.com/fightcadeorg/fightcade-fbneo). El instalador incluye la licencia original de FBNeo y el código fuente modificado en `FBNeo-source.zip`.

## Créditos y soporte

Mod creado por **[OSG]~Nirvana**. Para ayuda, reportes o sugerencias, visita el [Discord de soporte](https://discord.gg/rVyrXzDaE7).
