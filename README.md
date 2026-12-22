# Formulador de raciones de mínimo costo

Aplicación web de un solo archivo (`index.html`) para formular raciones balanceadas de mínimo costo para monogástricos: aves (pollos, ponedoras, gallinas criollas, patos, pavos, codornices), cerdos, conejos y cuyes. Resuelve la ración por programación lineal (método símplex de dos fases) y funciona en el navegador, sin servidor y sin conexión a internet.

Autor: Ing. Zoot. Guido Hernán Vicente Montes, Samanguilla, Ayabaca, Piura (Perú).

## Funciones principales

- Formulación por mínimo costo con base de proteína bruta o de proteína ideal.
- Perfiles de requerimientos por especie y fase productiva.
- Base de ingredientes editable, con buscador y ficha técnica por insumo.
- Fórmulas guardadas, editables y con control de versiones.
- Gráficos de barras dobles: nutriente requerido frente a nutriente aportado.
- Cálculo de necesidad de alimento, costo y precio de venta.
- Etiquetas para saco (A5) y para bolsas de 5 kg y de 1 kg, con pliego A4 para imprimir.

## Cómo usarla

Abre `index.html` en cualquier navegador moderno (Chrome, Edge, Firefox). Los datos que ingreses (precios, fórmulas, ingredientes propios) se guardan en el almacenamiento local del navegador de cada equipo; no se suben a ningún servidor.

## Uso sin internet

Abre la página una vez con conexión desde https://guidovicent120-prog.github.io/formulador-raciones/ e instálala desde Chrome o Edge (menú ⋮ → «Transmitir, guardar y compartir» → «Instalar página como aplicación»). A partir de entonces la aplicación se abre y funciona sin internet, porque `sw.js` guarda una copia en el equipo. Cuando haya conexión, descarga sola la versión más reciente.

Al publicar una versión nueva de `index.html`, cambia también el valor de `VERSION` en `sw.js` (por ejemplo, de `formulador-v41` a `formulador-v42`) para que los equipos renueven su copia.

## Fuentes de los datos

Los requerimientos y la composición de los ingredientes provienen, entre otras, de estas fuentes técnicas, que deben consultarse en su versión original:

- NRC (1994). *Nutrient Requirements of Poultry* (9.ª ed. rev.). National Academy Press.
- Rostagno, H. S. et al. (2024). *Tablas brasileñas para aves y cerdos* (5.ª ed.). Universidade Federal de Viçosa.
- FEDNA (2019). *Tablas de composición y valor nutritivo de alimentos para la formulación de piensos compuestos* (4.ª ed.).
- FEDNA. *Normas FEDNA de requerimientos nutricionales para pavos*.
- Dean, W. F. y otros autores sobre nutrición de patos Pekín.

Los valores de las tablas son referenciales. Antes de usar una fórmula con fines comerciales, conviene confirmar la composición de los insumos y del alimento terminado con análisis de laboratorio.

## Aviso

Esta herramienta apoya el trabajo del formulador, pero no reemplaza el criterio de un nutricionista o de un médico veterinario cuando haya medicamentos, aditivos regulados o riesgos sanitarios.
