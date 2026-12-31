# Guia de uso de Skin Studio

## Programa
1. Abrir SkinStudio.exe (o `python programa.py`) y elegir idioma.
2. Elegir build.psa, patch1.psa (opcional), ETMODZ.psa original y la carpeta de extraccion.
3. Pulsar "1. Extraer todo" y esperar a "Terminado".
4. Pulsar "2. Abrir editor" y elegir un arma.

## Editor
- Boton derecho: girar el arma. Central: mover. Rueda: zoom.
- "Importar imagen": arrastrar para mover, esquinas para el tamano, punto superior para girar. Enter pega, Esc quita.
- Capas y atajos: B pincel, E goma, I cuentagotas, G cubo, V mover, Ctrl+Z deshacer, Ctrl+Shift+N capa nueva.
- "Guardar proyecto" antes de cerrar.
- "Exportar al juego": crea skin_export\ETMODZ.psa dentro de la carpeta de extraccion.

## Instalar en la PS Vita
Hace falta una Vita con homebrew, VitaShell y el EBOOT modificado de ETMODZ (el que carga ETMODZ.psa).

1. Cerrar el juego.
2. Conectar la Vita con VitaShell (USB o FTP).
3. Guardar en el PC una copia del ETMODZ.psa que haya en la consola.
4. Copiar el nuevo archivo directamente a **ux0:app/PCSB00213/ETMODZ.psa**.
5. Comprobar en VitaShell que el tamano coincide con el del PC.
6. Abrir el juego y revisar las armas en primera persona.

PCSB00213 es el ID de la version europea. Para otra version, usar ux0:app/ID_DEL_JUEGO/; esas versiones no se han probado.

## Si la skin no cambia
- Mirar que no haya otro ETMODZ.psa en ux0:patch/PCSB00213/ o ux0:rePatch/PCSB00213/: tendria prioridad sobre el de ux0:app. Renombrarlo.
- Confirmar que el EBOOT que se ejecuta es el modificado.
- Si el juego se cuelga, restaurar la copia del paso 3.
