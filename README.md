# Curvas y superficies de revolución

Proyecto de Computación Gráfica. Se dibuja el perfil 2D de un objeto en SVG y se gira alrededor del eje Y para obtener una superficie 3D, que se muestra con WebGL.

Objetos: **florero**, **peón** y **vaso**.

![Panel de control](captura.jpg)

## Archivos

| Archivo | Descripción |
|---|---|
| `index.html` | Panel de control: desde aquí se abre cada objeto |
| `florero.html` | Florero 3D |
| `peon.html` | Peón de ajedrez 3D |
| `vaso.html` | Vaso 3D |
| `florero.svg`, `peon.svg`, `vaso.svg` | Perfiles 2D de cada objeto |

## Cómo usarlo

1. Abre `index.html` en el navegador (Chrome, Edge o Firefox).
2. En el panel, pulsa **Ver aquí** para cargar el objeto en el visor, o **Abrir página** para verlo en una pestaña nueva.
3. En cada objeto puedes:
   - cambiar los **puntos del perfil** y las **divisiones angulares**;
   - elegir el modo: superficie sólida, malla de triángulos o vértices;
   - arrastrar con el ratón para rotar el objeto.

## Cómo funciona

1. **Muestreo:** se toman puntos a lo largo del trazado SVG con `getTotalLength()` y `getPointAtLength()`.
2. **Cambio de coordenadas:** cada punto pasa a radio `r` (distancia al eje) y altura `h`.
3. **Revolución:** cada punto gira alrededor del eje Y:
   `x = r·cos(θ)`, `y = h`, `z = r·sin(θ)`.
4. **Triangulación:** cada cuadrado entre dos anillos se divide en dos triángulos.
5. **Dibujo:** WebGL dibuja los triángulos con iluminación difusa.

## Cambios respecto a la versión anterior

- Nuevo **panel de control** (`index.html`) para abrir los tres objetos.
- El florero (antes `index.html`) ahora es `florero.html` y tiene los mismos controles que el peón y el vaso.
- `copa.html` pasó a llamarse `vaso.html`.
- Barra de navegación en cada página para volver al panel o pasar a otro objeto.
- Se corrigió la iluminación: las normales quedaban hacia adentro y los objetos se veían oscuros.

## Subir a GitHub

```bash
git init
git add .
git commit -m "Curvas y superficies de revolución"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/curvas-superficies.git
git push -u origin main
```

Para verlo en línea: en el repositorio ve a **Settings → Pages**, elige la rama `main` y la carpeta `/ (root)`. La página quedará en `https://TU-USUARIO.github.io/curvas-superficies/`.
