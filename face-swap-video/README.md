# Face Swap Video — proyecto inicial

Interfaz de preparación para un vídeo vertical de 29 segundos con dos sustituciones faciales autorizadas.

## Configuración del proyecto

- Vídeo de entrada: original, duración objetivo 29 s.
- Personaje A: persona de camiseta roja y gorra amarilla → personaje que viste de blanco.
- Personaje B: persona de camiseta negra → personaje que viste de verde.
- Mantener: audio original, cuerpos, ropa, movimientos, fondo y encuadre.
- Salida prevista: MP4 vertical 9:16, 720 × 1280.

## Estado y alcance

Esta carpeta contiene una interfaz local para seleccionar los archivos y descargar un manifiesto JSON de edición. **No realiza por sí sola el reemplazo facial ni sube archivos a un proveedor.** Para renderizar se debe conectar un motor de edición compatible que admita el uso autorizado de las imágenes de referencia y permita conservar la pista de audio original.

## Uso

1. Descarga esta carpeta o abre `index.html` en un navegador moderno.
2. Selecciona el vídeo original y las dos imágenes de referencia.
3. Revisa las asignaciones de personajes.
4. Genera y descarga `edit-config.json`.
5. Entrega el manifiesto y los medios al motor de edición autorizado.
6. Al terminar, comprueba sincronía labial, seguimiento facial, continuidad de fotogramas y que el audio exportado sea el original.

## Requisitos del renderizador

El adaptador de renderizado que se conecte después debe:
- procesar el vídeo completo sin cambiar las identidades de los dos personajes;
- mantener los fotogramas, movimientos, vestuario y composición de la fuente;
- conservar la pista de audio original sin regenerarla;
- exportar MP4 H.264/AAC a 720 × 1280 y 29 segundos, ajustando duración solo si la fuente realmente lo requiere;
- permitir revisión antes de publicar.

No se incluyen credenciales, servicios de terceros ni cargas automáticas.
