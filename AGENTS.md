# Conversor Excel — Hábitat de los Andes
## Guía de continuidad para ChatGPT, Codex y otros asistentes

Última documentación: 26 de diciembre de 2026.
Responsable del proyecto: Mauricio Caballero.

## 1. Punto de partida

- Repositorio: https://github.com/mauricio-caballero/conversor-excel
- Aplicación publicada: https://mauricio-caballero.github.io/conversor-excel/
- Rama de publicación: `main`, carpeta raíz (`/ (root)`), GitHub Pages.
- Versión inicial documentada: 1.0 (carga inicial del código).
- Idioma de la interfaz y documentación: español.

Este archivo es una guía del proyecto, no un sustituto del código fuente actual.
Antes de trabajar, inspeccionar la versión más reciente del repositorio (rama y
commit), leer el README, este archivo, el código y los cambios recientes. No
presuponer que la versión 1.0 sigue siendo la última. Si no hay acceso al
repositorio, solicitar un ZIP actualizado o la carpeta local.

## 2. Problema que resuelve

SINCO ERP exporta algunas planillas de inventario como documentos HTML con
extensión .xls. Excel de escritorio puede interpretarlos, pero Excel Online
puede rechazarlos. Cambiar la extensión no corrige el problema.

El conversor lee las tablas HTML y genera un libro .xlsx real que se puede
editar en Excel Online, OneDrive y SharePoint.

## 3. Arquitectura inicial

| Archivo | Responsabilidad |
| --- | --- |
| index.html | Estructura, textos, selección de archivos y zona de arrastrar y soltar. |
| style.css | Estilos responsivos, colores verdes e imagen visual corporativa. |
| converter.js | Decodificación del contenido, análisis de tablas HTML, interpretación de números y creación del XLSX/ZIP mediante JavaScript. |
| app.js | Selección y cola de archivos, conversiones, errores y descargas individuales o agrupadas. |
| README.md | Descripción pública del repositorio. |
| AGENTS.md | Contexto, reglas y protocolo de continuidad del proyecto. |

La versión 1.0 es un sitio estático de HTML, CSS y JavaScript, sin backend,
sin base de datos y sin dependencia de Excel instalado. Los archivos se
procesan en el navegador; no se transmiten a un servidor de conversión.
No hay dependencias externas de ejecución en la versión inicial.

Funciones de referencia en converter.js: decode, parse, make, zip y numberValue.
El XLSX se construye como un paquete ZIP con documentos XML de Office Open XML.

## 4. Funciones que se deben preservar

- Conversión de exportaciones HTML de SINCO con extensión .xls, .html o .htm.
- Selección múltiple, arrastrar y soltar, cola de archivos y estado de conversión.
- Descarga individual de XLSX y descarga agrupada como ZIP.
- Conservación de filas, columnas, texto y datos numéricos, incluidas separaciones
  decimales y de miles, cuando el formato permite identificarlas inequívocamente.
- Conservación de códigos con ceros iniciales como texto y combinaciones de
  celdas de las tablas (rowspan/colspan).
- Compatibilidad con codificación ISO-8859-1/Windows-1252 y UTF-8; verificar
  tildes, ñ y caracteres especiales.
- Interfaz en español, verde corporativo, accesible y sin inicio de sesión.
- Límite inicial de 50 MB por archivo; no elevar sin evaluar memoria y rendimiento.

Limitaciones conocidas de la versión inicial: no interpreta XLS binario genuino,
no ejecuta macros ni reconstruye fórmulas, gráficos, imágenes o todos los estilos
originales. No garantiza todos los formatos numéricos ambiguos. Los valores
originales del reporte deben conservarse; no recalcular ni alterar totales sin
autorización. Revisar resultados financieros y de inventario antes de utilizarlos.

## 5. Seguridad y publicación

El repositorio es público. No incluir planillas reales de SINCO, datos
personales, credenciales, tokens, claves, rutas internas ni información
confidencial. Utilizar únicamente datos ficticios o anonimizados en pruebas.

Mantener el procesamiento local y la política restrictiva de contenido del
sitio. Tratar el HTML de entrada como datos no confiables; no ejecutar scripts
ni cargar imágenes, recursos o vínculos externos incluidos en el documento.
Las cadenas de entrada deben escribirse como texto, no como fórmulas ejecutables.
No agregar servicios externos, analítica, APIs, cuentas o dependencias que
envíen archivos o contenido fuera del navegador sin autorización explícita.

Conservar la URL pública del proyecto. No borrar archivos, cambiar permisos,
reemplazar el repositorio ni desplegar modificaciones sin la autorización
correspondiente. No compartir contraseñas ni tokens en el chat. Si una nueva
función requiere costos o infraestructura, explicar el impacto antes de adoptarla.

## 6. Cómo trabajar en una modificación

1. Leer la versión actual y revisar `git status`, `git log -5 --oneline`
   y la rama activa si se dispone de un checkout local. No descartar cambios
   no guardados del usuario.
2. Comprender el requerimiento y explicar qué archivos necesitan cambios.
3. Implementar cambios acotados; preservar funciones ya validadas y diseño
   salvo petición expresa. Usar una rama de trabajo para cambios importantes.
4. Revisar el diff y ejecutar pruebas antes de publicar.
5. Entregar archivos modificados o un commit/PR según el acceso y autorización.
   Si el usuario trabaja manualmente, devolver un ZIP de los archivos necesarios
   y explicar qué reemplazar en GitHub.
6. Documentar cambios, pruebas, limitaciones y versión correspondiente.
   Actualizar este archivo solo si cambian las reglas, arquitectura o
   funcionalidades de referencia; registrar historial detallado en CHANGELOG.md
   si es útil.
7. Tras integrar cambios en main, verificar el despliegue en GitHub Pages,
   abrir la aplicación y repetir la prueba sin sesión iniciada.

## 7. Pruebas mínimas de regresión

- `node --check converter.js` y `node --check app.js`, si Node está disponible.
- Abrir index.html en un navegador moderno o servir la raíz con un servidor
  estático local (ejemplo: `python -m http.server 8000`).
- Convertir un HTML/XLS de prueba, con encabezados, celdas combinadas, tildes,
  texto, códigos con ceros iniciales, números decimales y totales.
- Comparar las filas, columnas, cantidades y valores del origen con el XLSX.
- Probar números con puntos y comas y documentar casos ambiguos.
- Convertir más de un archivo; probar descargas, ZIP, eliminación de elementos,
  errores por formato no compatible y mensajes de estado.
- Comprobar que no se transmiten datos ni se ejecutan scripts de la entrada.
- Abrir el XLSX generado en Excel Online y comprobar que los importes son
  numéricos y utilizables en operaciones.
- Verificar que el sitio publicado funciona en una ventana de incógnito.

## 8. Historial inicial y estado de verificación

- Diciembre de 2026: se analizó una planilla de inventario de SINCO con 2.080
  registros. Se confirmó que su contenido era HTML, no un XLS auténtico.
- Se convirtió una copia a XLSX y Mauricio confirmó su apertura en OneDrive.
- Se creó el conversor web corporativo y Mauricio confirmó que la conversión
  desde el alojamiento inicial de ChatGPT Sites abrió en Excel Online.
- Se trasladaron los cuatro archivos originales a GitHub, en el repositorio
  y rama indicados. Se habilitó GitHub Pages; Mauricio confirmó la apertura
  de la interfaz desde una ventana de incógnito.
- Pendiente de confirmación en el historial de esta guía: prueba completa de
  descarga y apertura en Excel Online desde el alojamiento de GitHub Pages.
- Esta guía se basa en el desarrollo y las capturas disponibles de la versión
  inicial; el repositorio vigente debe verificarse en cada nueva sesión.

