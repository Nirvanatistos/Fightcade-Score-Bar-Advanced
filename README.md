# Fightcade Score Bar Advanced

Marcador personalizable para las partidas online de Fightcade FBNeo. Funciona tanto al jugar como al mirar una partida en directo. Incluye **Fightcade ScoreBar Layout Designer**, una aplicación para editar el marcador con vista previa.

**Versión 1.6.11** · **Windows** · **Fightcade 2.1.45 con FBNeo 0.2.97.44-55**

[Descargar instalador v1.6.11](https://github.com/Nirvanatistos/Fightcade-Score-Bar-Advanced/releases/tag/v1.6.11)

![Marcador de Fightcade Score Bar Advanced durante una partida de Garou](docs/images/marcador-en-partida.png)

*Marcador durante una sesión de espectador. La partida ranked muestra el límite FT en la parte inferior.*

![Marcador superpuesto durante un K.O. en Garou](docs/images/marcador-durante-la-pelea.png)

*Marcador durante un K.O. en Garou, con banderas, rangos y puntajes de ambos jugadores.*

La versión 1.6.11 corrige el congelamiento con «Guru Meditation» observado al jugar online como participante. La corrección se probó en Samurai Shodown III.

## Qué muestra el mod

- **Marcador en vivo.** El VS queda centrado, con los nicks, puntajes, banderas y rangos a los lados. El signo `?` indica que el jugador aún no tiene rango en esa sala.
- **Avisos del set.** `Win` y `Lose` aparecen brevemente al sumar una victoria. En ranked, `Match Point` indica que falta una victoria para completar el FT. El aviso queda visible de forma predeterminada mientras el jugador tenga Match Point. Marca **10 s** en la fila **Match Point** para que se retire automáticamente, con un temporizador independiente para cada jugador. Al finalizar el set, aparecen `Winner` y `Loser`.
- **Información de la partida.** El bloque inferior muestra el contador de espectadores y el tipo de partida. En ranked muestra también el límite de victorias, por ejemplo `Ranked Match (FT5)`.
- **Animaciones.** El fondo, las banderas, el bloque inferior y el marcador entran por etapas. Los puntajes cambian con una transición suave. El mod respeta **Big Overlay**.

## Instalación

1. Descarga el archivo `fightcade-score-bar-advanced-v1.6.11.exe` desde [Releases](https://github.com/Nirvanatistos/Fightcade-Score-Bar-Advanced/releases/tag/v1.6.11).
2. Cierra Fightcade, FBNeo y Layout Designer si están abiertos.
3. Ejecuta el instalador. Usa **Examinar** para seleccionar la carpeta que contiene `Fightcade2.exe`.
4. Revisa los archivos que se respaldarán y completa la instalación. Abre **Fightcade ScoreBar Layout Designer.exe** desde esa misma carpeta.

El instalador reemplaza `emulator/fbneo/fcadefbneo.exe`, ajusta las opciones del overlay en `fcadefbneo.ini` e instala el diseñador y el desinstalador. Las imágenes personalizadas, los perfiles y los temas existentes se conservan durante la instalación. El changelog registra los archivos afectados y la ubicación de los respaldos. Los datos auxiliares se guardan en la carpeta oculta `Score Bar Advanced`. Para abrir los temas personales desde el diseñador, pulsa **Abrir carpeta**.

Puedes instalar una versión nueva encima del mod existente. Cierra Fightcade, FBNeo y Layout Designer y selecciona la misma carpeta de Fightcade en el instalador. La actualización conserva el punto de restauración creado en la primera instalación.

## Layout Designer

![Layout Designer 1.6.4 con la casilla de 10 segundos para Match Point y el botón Contorno](docs/images/layout-designer-v1.6.4.png)

*Layout Designer 1.6.4 con el diseño Oro negro. La casilla **10 s** está desmarcada, de modo que **Match Point** permanece visible mientras dure esa situación.*

| Opción | Cómo usarla |
| --- | --- |
| **Grilla** | La vista previa se centra al redimensionar. En ventanas estrechas los controles se reorganizan y aparecen barras de desplazamiento si hace falta. El cambio manual de tamaño de las columnas está bloqueado. |
| **Paréntesis del puntaje** | Marca o desmarca la casilla **( )** en **Puntaje P1** y **Puntaje P2**. Puedes elegir el formato de cada jugador por separado. |
| **Color y opacidad** | Elige un color en la paleta de Windows o escribe `#RRGGBB` o `#AARRGGBB`. Usa **Ocultar** para dejar el elemento transparente. |
| **Fuente** | Selecciona una fila de texto para cambiar su tipografía, tamaño, negrita, cursiva o subrayado. **Usar fuente original** restaura solo la fila seleccionada. |
| **Contorno** | Selecciona una fila de texto y pulsa **Contorno…**. Elige el color y un ancho de 0 a 4. Con 0 se quita el contorno. **Usar contorno original** recupera el de esa fila. La vista previa muestra los cambios y el ajuste se guarda con el perfil o el tema. |
| **Animaciones** | Configura la entrada y salida de cada elemento. Puedes elegir fundidos, desplazamientos o movimiento desde el centro. **Probar entrada y salida** reproduce un ejemplo. |
| **Posición** | Haz clic en un elemento de la vista previa y arrástralo o usa las flechas. Las banderas, rangos, nicks y puntajes se mueven horizontalmente dentro de su mitad. El VS permanece fijo. |
| **Segunda fila** | Mueve los avisos del set entre la fila principal y la secundaria con el mouse o con ↑ y ↓. En la segunda fila, los avisos se ajustan a los bordes y al centro de su mitad. |
| **Superposición** | El bloqueo viene activado por defecto. El rango sí puede colocarse sobre la bandera de su jugador. |
| **Temas** | Elige uno de los diez temas incluidos y se cargará en la vista previa. **Guardar tema** guarda tus ajustes y las imágenes actuales en `Score Bar Advanced/Temas/Personales`. Puedes recuperar tus temas desde el mismo listado. |
| **Modo oscuro** | Cambia la apariencia del diseñador. La barra dentro del juego conserva su tema. |

Las imágenes de la barra y del contador se cargan desde `emulator/fbneo/ui/background.png` y `emulator/fbneo/ui/spectators.png`. El botón **Ayuda** muestra las dimensiones del fondo actual. Después de cambiar una de esas imágenes, usa **Recargar imágenes**.

**Guardar** aplica el diseño al volver a abrir FBNeo. Elegir un tema actualiza la vista previa y puedes ajustarlo antes de guardarlo.

## Modo Torneo

![Modo Torneo en Layout Designer 1.6.4 con la categoría Torneo, un logo de ejemplo y la interfaz oscura](docs/images/modo-torneo-v1.6.4.png)

1. Activa **Modo Torneo** y elige **Torneo**, **Liga**, **Rey de la Colina** o **Casuals**.
2. Pulsa **Añadir logo** para cargar una imagen. Haz clic en el logo de la vista previa y arrástralo para moverlo. Arrastra una esquina del marco para cambiar su tamaño conservando las proporciones. **Editar logo** ofrece los mismos ajustes con valores numéricos y permite ajustar la opacidad.
3. Guarda y vuelve a abrir FBNeo.

La posición inicial del logo está centrada en la parte inferior, encima de la categoría elegida. **Restablecer logo** recupera esa posición, el tamaño y la opacidad originales. En este modo se ocultan el icono y el número de espectadores. La categoría reemplaza a `Ranked Match` o `Unranked Match`.

## Actualizaciones y compatibilidad

La barra de título de Layout Designer muestra la versión instalada. El diseñador consulta GitHub al abrirse y, con **Buscar actualizaciones**, puedes comparar la versión instalada con la última publicada. Si hay una versión nueva.
- **Actualizar ahora** descarga el instalador y verifica su tamaño y huella SHA-256. Guarda el diseño y cierra Fightcade y FBNeo antes de continuar. El diseñador se cerrará, el instalador aplicará la actualización en la misma carpeta de Fightcade y volverá a abrir Layout Designer al terminar.
- **Recordar mañana** aplaza el aviso por 24 horas.
- **Saltar esta versión** silencia ese aviso hasta que se publique una versión posterior. Puedes volver a consultar en cualquier momento con **Buscar actualizaciones**.

El mod instala una versión modificada de FBNeo. Una actualización de Fightcade puede reemplazar ese ejecutable o cambiar la compatibilidad, incluso si el marcador de Fightcade sigue disponible. El diseñador avisa si detecta otra versión de Fightcade o si cambió el ejecutable de FBNeo. En ese caso, consulta la compatibilidad indicada en la publicación antes de instalar el mod.

Consulta el [historial de cambios](CHANGELOG.md) para ver qué incorporó cada versión.

Si actualizas desde una versión anterior a la 1.6.0, usa una vez el instalador de la publicación. A partir de la 1.6.0 puedes instalar las siguientes actualizaciones desde Layout Designer.

## Desinstalar

1. Cierra Fightcade, FBNeo y Layout Designer.
2. Abre **Desinstalar Fightcade Score Bar Advanced.exe** en la carpeta principal y confirma la restauración.

El desinstalador restaura la configuración y los archivos que había antes del mod.
Los temas personales quedan en `Score Bar Advanced/Temas/Personales` y vuelven a aparecer en el listado al reinstalar en la misma carpeta.
Selecciona tu tema y pulsa **Guardar** para volver a aplicarlo.
El desinstalador guarda los respaldos en la carpeta oculta `.scorebar-archives` dentro de Fightcade.
El instalador queda disponible para volver a usarlo.

Si desinstalaste con la versión 1.6.2 o anterior, busca tus temas en `Score Bar Advanced - Archivo …/Score Bar Advanced/Temas/Personales`, junto a la carpeta de Fightcade. Copia las carpetas de los temas que quieras recuperar a `Score Bar Advanced/Temas/Personales` dentro de Fightcade.

## Firma, código fuente y soporte

El instalador se distribuye sin firma Authenticode y Windows SmartScreen puede mostrar un aviso de editor desconocido.

El mod está basado en [Fightcade FBNeo](https://github.com/fightcadeorg/fightcade-fbneo). La [release v1.6.11](https://github.com/Nirvanatistos/Fightcade-Score-Bar-Advanced/releases/tag/v1.6.11) incluye el código fuente, la licencia original de FBNeo y los archivos de compilación del diseñador, el instalador y el desinstalador.

Creado por **[OSG]~Nirvana**. Para preguntas o sugerencias, usa **Soporte/Ideas** en Layout Designer o visita el [Discord del proyecto](https://discord.gg/rVyrXzDaE7).
