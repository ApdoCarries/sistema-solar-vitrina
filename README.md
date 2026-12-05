# Sistema Solar en tiempo real: gráficos 3D y física en el navegador

**Andres Carlos Valdez Amparo** · Graficación, Unidad 5 · Ingeniería en Sistemas Computacionales · Instituto Tecnológico de Tijuana (TecNM) · Noviembre de 2026

Ver en línea: **https://sistema-solar-u5.vercel.app** · computadora y teléfono

> **Documento informativo.** El código fuente de este repositorio no se publica. Este texto describe qué hace la aplicación y cómo está planteada.

---

## Resumen

El Sistema Solar tal como está hoy, en el navegador. Las posiciones parten de los elementos orbitales de JPL para la fecha actual y después se mueven por la gravedad entre todos los cuerpos. Cada planeta se puede seleccionar para ver sus datos, el tiempo se puede acelerar, detener o invertir, y la escena se explora en 2D o en 3D. El proyecto está hecho con p5.js sobre WebGL, con sombreadores GLSL propios para superficies y atmósferas.

---

## Ficha técnica

| Concepto | Detalle |
|---|---|
| Tipo | Aplicación web interactiva, sin instalación |
| Tecnología | p5.js 1.9 en modo WEBGL, sombreadores GLSL y Web Audio |
| Tamaño | ≈ 4,500 líneas de código propio |
| Física | Elementos orbitales de JPL como estado inicial; N cuerpos con integrador *leapfrog* |
| Orientación de los astros | Polo y meridiano según las definiciones de la IAU |
| Imágenes | Texturas de NASA y Solar System Scope, y datos de Natural Earth |
| Publicación | Vercel |

![Figura 1. El sistema completo en 3D](img/img01_sistema.jpg)

*Figura 1. Sistema completo en 3D, con las posiciones del día, órbitas, cinturón de asteroides y radar en vista cenital.*

---

## Qué hace

- **Tiempo real.** El reloj de la simulación sigue al del equipo. Se puede cambiar la velocidad, pausar, invertir el tiempo y volver a «hoy».
- **Física comprobable.** La pantalla muestra el error relativo de energía de la simulación. Se puede alternar entre N cuerpos y órbitas de Kepler.
- **Dos escalas y dos vistas.** Escala didáctica o real, y vista 2D o 3D.
- **La Tierra con detalle.** Mapas de día, noche y nubes, y una vista del país del visitante.
- **Eventos.** Asteroides que dejan cráteres, tormenta solar y un final en la galaxia.
- **Recorrido guiado** con trayectorias de curvas de Bézier.
- **Sonido sintetizado** en el momento, sin archivos de audio.

![Figura 2. Saturno seleccionado](img/img02_saturno.jpg)

*Figura 2. Al elegir un astro se muestran su distancia al Sol, velocidad orbital, periodo, radio, temperatura y lunas.*

![Figura 3. La Tierra](img/img03_tierra.jpg)

*Figura 3. La Tierra con relieve, nubes y la Luna en su posición.*

![Figura 4. Vista 2D](img/img04_vista_2d.jpg)

*Figura 4. Vista cenital en 2D.*

![Figura 5. Modo asteroide](img/img05_asteroide.jpg)

*Figura 5. Modo asteroide: se elige el planeta o la luna donde va a impactar.*

---

## Cómo está planteado

1. **Estado inicial.** A partir de la fecha actual se calculan posición y velocidad de cada cuerpo con sus elementos orbitales.
2. **Integración.** Un integrador *leapfrog* avanza el sistema; conserva bien la energía en simulaciones largas.
3. **Dibujo.** Cada superficie usa su textura real o, si no hay red, una textura generada por el programa. Las atmósferas modelan la dispersión de Rayleigh y Mie.
4. **Entrada.** El teclado, el ratón y los toques controlan las mismas acciones, con una interfaz adaptada a teléfonos.

## Verificación

Los sombreadores se compilan en una prueba automática, un recorrido completo en un navegador sin ventana revisa que no haya errores en consola, los toques se prueban a tamaños de teléfono y las posiciones se contrastan con fórmulas independientes.

## Limitaciones

- La escala didáctica altera tamaños y distancias para que todo sea visible.
- El rendimiento depende de la tarjeta gráfica; en equipos modestos conviene reducir los efectos.
- Las pruebas en teléfono se hicieron principalmente con un navegador que los imita.

## Créditos

Texturas: [Solar System Scope](https://www.solarsystemscope.com/textures/) (CC BY 4.0) y NASA (Blue Marble y Black Marble), vía Wikimedia Commons. Datos geográficos: [Natural Earth](https://www.naturalearthdata.com). Elementos orbitales: [JPL](https://ssd.jpl.nasa.gov/planets/approx_pos.html). Biblioteca: [p5.js](https://p5js.org).

---

<sub>© 2026 Andres Carlos Valdez Amparo. Todos los derechos reservados. El código fuente no se distribuye; este repositorio es solo informativo.</sub>
