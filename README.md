# CALA · Piscina 3D · 10 × 3 m

Maqueta interactiva en español de una piscina de obra con depuradora enterrada. Abre [el visor](https://pedri77.github.io/piscina-3d/). Three.js 0.160.1 se descarga desde jsDelivr o unpkg. Para trabajar sin conexión, descarga el [visor clásico](https://pedri77.github.io/piscina-3d/clasico.html) y abre ese archivo en el navegador.

## Recorrido

1. Gira la vista de conjunto arrastrando y usa la rueda o los botones de zoom. Usa Órbita para el giro automático, Noche para encender los focos y ⊞ para ver la planta.
2. En Construcción cambia la fase con el desplegable para ver excavación, base, acero, vaso, instalaciones, impermeabilización, mosaico y terraza.
3. En Sección pulsa Vaciar y Llenar. El chorro representa un aporte exterior independiente. Puedes pausar y mover el nivel.
4. Con el vaso lleno pulsa Arrancar depuradora. En Circuito sigue la aspiración azul desde los skimmers y el retorno naranja. Depuradora amplía el equipo sin tapa.

## Cómo funciona

El archivo `index.html` contiene la escena, cámara en perspectiva y materiales procedurales. Las funciones `scene`, `plant` y `garden` generan los sólidos en metros. En WebGL 2 el agua se dibuja con GLSL. Sin WebGL 2 el motor compatible proyecta la misma geometría de Three.js en Canvas 2D con un búfer de profundidad y una aproximación de los reflejos.

Una hora simulada equivale aproximadamente a un segundo de animación. El tiempo puede variar si se ralentiza el dispositivo o se oculta la pestaña. A 9 m³/h, la bomba mueve 45 m³ en cinco horas simuladas. El contador mide volumen acumulado y puede superar la capacidad de la piscina. No representa la eficacia del tratamiento ni la proporción exacta de agua limpia. Los puntos blancos indican dirección de circulación. La línea de lavado es ilustrativa.

El fondo interior se sitúa en y = 0. La lámina nominal llega a 1,50 m, con 45 m³ brutos. Al 50 % hay 22,5 m³. A 3 m³/h, llenar desde cero requiere 15 horas teóricas. Se ignoran pérdidas y desplazamientos. El panel conserva el nivel aunque una vista oculte el agua.

## Alcance

Modelo didáctico. La profundidad, los materiales, espesores, armados, equipos y recorridos son hipótesis visuales. Los huecos, uniones y pasos de muro están simplificados. Las rejillas del fondo son simbólicas. No se dimensionan estructura, drenaje, electricidad, ventilación, seguridad hidráulica ni tratamiento de agua. Requiere proyecto técnico para construir.

## Publicación

Contenido estático en la raíz de gh-pages. Para actualizar, sincroniza esa rama con main y revisa el resultado en GitHub Pages.
