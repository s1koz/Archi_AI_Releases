# Archi 0.0.6

Un compañero de escritorio para Windows con **IA local**. Ve tu pantalla, charla contigo, lleva tu agenda, busca en
internet y abre programas o carpetas, siempre con tu permiso. Puede usarse solo o desde el menú de **SAO Utils 2**.

El modelo funciona en tu ordenador: no hace falta cuenta ni clave.

## Requisitos

| | Mínimo | Recomendado |
|---|---|---|
| Sistema | Windows 10 22H2 de 64 bits | Windows 11 |
| RAM | 16 GB | 32 GB |
| Espacio libre | 15 GB | 20 GB |
| Gráfica | No hace falta una dedicada | Dedicada con 10 GB de memoria o más |

Son recomendaciones a partir de las medidas de más abajo, hechas en un solo equipo.

## Instalar

1. Descarga el `.zip` de la [última versión](https://github.com/s1koz/Archi_AI_Releases/releases) y descomprímelo en la carpeta donde vaya a quedarse.
2. Si quieres el menú de SAO Utils 2 (opcional), instálalo desde
   [Steam](https://store.steampowered.com/app/877280), ábrelo una vez y ciérralo con Settings -> Exit.
3. Haz doble clic en **`instalar.bat`**.

El instalador enseña lo que falta y pregunta antes de empezar. Instala:

- [Ollama](https://ollama.com), con `winget`, desde su fuente oficial
- el modelo `gemma3:12b`
- el menú de Archi en SAO Utils 2, si lo tienes. Antes guarda una copia de tu configuración

Archi ya viene listo en la carpeta `programa`: no hace falta Python. Son unos 10,4 GB de descarga si no tienes nada. Si se corta, vuelve a abrir `instalar.bat`: solo hace lo que falte.

¿Instalas SAO Utils 2 más tarde? Ábrelo una vez, ciérralo y haz doble clic en `Poner menu en SAO Utils.bat`.

Windows puede avisar de que no reconoce `Archi.exe`, porque no está firmado. El instalador se puede leer: es
`instalar.ps1`.

| Opción | Para qué |
|---|---|
| `.\instalar.bat -SinSao` | No tocar SAO Utils 2 |
| `.\instalar.bat -Si` | No preguntar antes de empezar |

## Usar

- **Sin SAO Utils:** abre `Iniciar Archi.bat`. El personaje tarda unos 8 segundos en salir. Haz clic en él para
  escribirle, arrástralo para moverlo y usa el clic derecho para ver las opciones.
- **Con SAO Utils:** abre SAO Utils 2, que arranca Archi, y pulsa Alt+S. Hay un botón para cada función, y en
  **Ajustes** están todas las opciones.

Con el menú instalado, SAO Utils y Archi se abren al encender el ordenador. Se quita en Ajustes -> Iniciar todo
con Windows. El personaje, sus comentarios espontáneos y la voz vienen apagados.

## Cuánto ocupa

| Parte | En disco |
|---|---|
| Modelo `gemma3:12b` | 8,2 GB |
| Ollama | 3,6 GB |
| SAO Utils 2 (opcional) | 0,36 GB |
| Archi | 0,17 GB |
| **Total** | **unos 12,3 GB** (12 GB sin SAO Utils) |

Casi todo Ollama son componentes para gráficas NVIDIA y AMD, que instala aunque no las tengas.

## Cuánto consume

Medido en un portátil con Intel i7-12800H, 32 GB de RAM y gráfica integrada Iris Xe, sin gráfica dedicada:

| Programa | RAM |
|---|---|
| Modelo cargado en Ollama | 7,6 GB |
| SAO Utils 2 | 0,25 GB |
| Archi | 0,09 GB |
| Resto de Ollama | 0,08 GB |
| **Total** | **unos 8 GB** |

| Situación | CPU | Tiempo |
|---|---|---|
| En reposo | Casi 0 % | |
| Respuesta corta, solo texto | 1 % (trabaja la gráfica) | 3 s |
| Respuesta corta, con captura de pantalla | 38 % de media | 26 s |

- Son medidas sueltas con una pregunta muy corta. Las respuestas reales de Archi llevan más contexto y tardan más.
- Escribe a unas 7 palabras o trozos de palabra por segundo. Con una gráfica dedicada debería ir bastante más rápido,
  y el modelo ocuparía la memoria de la gráfica en vez de la RAM.
- El modelo se queda cargado 2 horas desde el último uso. Para liberar la memoria antes: `ollama stop gemma3:12b`.
- Para que responda antes, apaga **Ver la pantalla en cada mensaje**.

## Privacidad

- Tus conversaciones y capturas no salen de tu ordenador. A internet solo van las búsquedas y las páginas que lee,
  y se puede apagar en Ajustes.
- Lo que guarda (memoria, notas, agenda y registro) está en `programa\datos`, que se crea al usarlo. No la compartas.
- Archi no tiene ninguna función para borrar, mover ni sobrescribir tus archivos.

## Actualizar

Cierra Archi y SAO Utils 2, descomprime la versión nueva encima de la anterior y abre `instalar.bat`. La carpeta
`programa\datos` se conserva. Si mueves la carpeta de sitio, vuelve a abrir `instalar.bat`.

## Desinstalar

1. Si instalaste el menú, cierra SAO Utils 2 y abre `Quitar menu de SAO Utils.bat`.
2. Borra el modelo: `ollama rm gemma3:12b`
3. Desinstala Ollama y SAO Utils 2 si no los usas para otra cosa.
4. Borra la carpeta de Archi. Dentro está `programa\datos`, con tus notas y tu memoria.

## Problemas frecuentes

| Qué pasa | Qué hacer |
|---|---|
| «Falta winget» | Instala Ollama desde [ollama.com](https://ollama.com) y repite |
| No encuentra Ollama recién instalado | Cierra la ventana y abre otra vez `instalar.bat` |
| No encuentra SAO Utils 2 | `& ".\Poner menu en SAO Utils.bat" --ruta "X:\...\SAO Utils 2"` en PowerShell |
| Las búsquedas fallan | Baja la última versión: los buscadores cambian a menudo |

## Licencia

Este repositorio publica el programa, no su código fuente. Puedes descargarlo y usarlo; no incluye permiso para
modificarlo ni redistribuirlo. Las librerías que lleva dentro conservan sus propias licencias.

## Créditos

- Modelo [Gemma 3](https://ollama.com/library/gemma3), de Google, con sus propias condiciones de uso
- [Ollama](https://ollama.com), Qt y PySide6 (LGPL), Pillow, pyttsx3, ddgs y psutil. Sus licencias están en la
  carpeta `licencias`
- [SAO Utils 2](https://store.steampowered.com/app/877280), de Studio GPBeta. El menú parte de su tema SAO
