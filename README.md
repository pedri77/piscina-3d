# Piscina 3D · 10 × 3 m

Maqueta interactiva en español de una piscina de obra con depuradora enterrada. Abre [el visor](https://pedri77.github.io/piscina-3d/) o descarga y abre `index.html` directamente. No requiere servidor, librerías ni conexión.

## Recorrido

1. Gira la vista de conjunto arrastrando y usa la rueda o los botones de zoom. Planta orienta la cámara en vertical.
2. En Construcción cambia la fase con el desplegable para ver excavación, base, acero, vaso, instalaciones, impermeabilización, mosaico y terraza.
3. En Sección pulsa Vaciar y Llenar. El chorro representa un aporte exterior independiente. Puedes pausar y mover el nivel.
4. En Circuito sigue la aspiración azul desde los skimmers y el retorno naranja. Depuradora amplía el equipo sin tapa.

## Cómo funciona

El código de index.html contiene la interfaz, el modelo en metros y un rasterizador por software con proyección ortográfica y búfer de profundidad. Las funciones scene y plant generan los sólidos. draw superpone el agua y las etiquetas. tick integra el caudal constante con una hora simulada por segundo de animación en condiciones normales.

El fondo interior se sitúa en y = 0. La lámina nominal llega a 1,50 m, con 45 m³ brutos. Al 50 % hay 22,5 m³. A 3 m³/h, llenar desde cero requiere 15 horas teóricas. Se ignoran pérdidas y desplazamientos. El panel conserva el nivel aunque una vista oculte el agua.

## Alcance

Modelo didáctico. La profundidad, los materiales, espesores, armados, equipos y recorridos son hipótesis visuales. Los huecos, uniones y pasos de muro están simplificados. Las rejillas del fondo son simbólicas. No se dimensionan estructura, drenaje, electricidad, ventilación, seguridad hidráulica ni tratamiento de agua. Requiere proyecto técnico para construir.

## Publicación

Contenido estático en la raíz de gh-pages. Para actualizar, sincroniza esa rama con main y revisa el resultado en GitHub Pages.
