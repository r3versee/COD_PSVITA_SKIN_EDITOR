# Informe: como se consiguio cambiar las skins (Black Ops Declassified, PCSB00213)

## 1. Recorrido paso a paso
1. **Cambiar solo los .p2t en patch1.psa:** no se vio ningun cambio.
2. **Rastreo:** se busco el AK-47 dentro de build.psa, patch1.psa y ETMODZ.psa. Sus texturas tambien tenian copias dentro de paquetes .spk.
3. **Dos resoluciones:** cada .p2t del AK-47 lleva dos texturas GXT (posiciones 1088 y 44944). Los .spk guardan una copia de la pequena.
4. **Probar solo los .spk en patch1.psa:** el arma siguio igual en primera persona.
5. **El ejecutable:** el EBOOT original carga build.psa, patch1.psa y patch2.psa. El modificado carga ETMODZ.psa en lugar de patch2.psa.
6. **Prueba de ruido:** un ETMODZ.psa con las texturas rotas en .p2t y .spk hizo aparecer manchas en el arma. Fue la confirmacion.
7. **Generalizar:** extraccion de texturas y modelos (IT_BASE_FP_*.smf) de las demas armas y editor 3D.

El metodo se confirmo en consola con el AK-47 (prueba de ruido). Las demas armas usan el mismo proceso, pero hay que probarlas.

## 2. Datos tecnicos
- Los .psa son archivos PSARC.
- Texturas de color: gun_clr_*.p2t.
- .spk con copias del AK-47: los cinco misc/Faction*.spk, misc/sp.spk y Mission_06, 11, 13, 15 y 16.
- AK-47 en primera persona: 10 submallas, 6602 vertices, 6334 triangulos.

## 3. Hacerlo a mano (sin el editor)
Se usan los modulos del proyecto. Ejecutar desde la carpeta de los .py, con las rutas propias.

1. Sacar texturas: `python sacar_texturas.py` (lee las rutas de rastrear_ak47.py).
2. Editar el PNG en cualquier programa de imagen, sin cambiar su tamano.
3. Guardar como `montar_manual.py`, ajustar las 4 rutas y ejecutar:

```python
import numpy as np
from PIL import Image          # pip install pillow
from gxt import Textura
from rastrear_ak47 import leer_psarc
from montar_armas import escribir, gxts, parchear_en
from workshop import huellas

BUILD, BASE, SALIDA = r"C:\ruta\build.psa", r"C:\ruta\ETMODZ.psa", r"C:\ruta\nuevo\ETMODZ.psa"
PNG = {"gun_clr_ak47_gunset.p2t": r"C:\ruta\mi_skin.png"}

orig, nuevo, rutas = {}, {}, {}
for n, leer in leer_psarc(BUILD):
    k = n.lower().split("/")[-1]
    if k in PNG:
        orig[k], rutas[k] = leer(), n
        nuevo[k] = Textura(orig[k]).guardar(np.array(Image.open(PNG[k]).convert("RGB")))

indice = {}
for k, d in orig.items():
    for q, ini, tam in gxts(d):
        indice.setdefault(huellas(d, q, ini, tam), []).append(k)

def cambios():
    for k, d in nuevo.items():
        yield rutas[k], d
    for n, leer in leer_psarc(BUILD):
        if n.lower().endswith(".spk"):
            spk, hubo = bytearray(leer()), False
            for q, ini, tam in list(gxts(spk)):
                for k in indice.get(huellas(spk, q, ini, tam), []):
                    hubo = parchear_en(spk, q, orig[k], nuevo[k]) or hubo
            if hubo:
                yield n, bytes(spk)

escribir(BASE, SALIDA, cambios())
```
BASE y SALIDA deben ser archivos distintos. La carpeta de SALIDA debe existir.
Este script repite la logica de exportacion del editor, pero no se ha ejecutado por separado.

## 4. Compilar
Windows, Python 3.15 con numpy, PyQt6 y PyOpenGL. `python compilar.py` crea SkinStudio.exe con PyInstaller
(py2exe no crea un unico exe con Python 3.12 o posterior). La compilacion no se ha comprobado todavia.
