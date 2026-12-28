# Módulo 4. Laminado y parámetros FDM (3 h)

Sesión 4, primera parte.

## Qué queremos conseguir

Que el grupo entienda qué hace el laminador con su modelo y qué
parámetros mueven el resultado: tiempo, resistencia, acabado y coste.
Laminar no es pulsar un botón: es decidir cómo se construye la pieza.

## Contenidos

### El laminador

- **UltiMaker Cura** (UltiMaker, código abierto) para la S6.
- **Bambu Studio** (Bambu Lab) para las P1S con AMS.
- Del modelo al G-code: capas, trayectorias, vista previa capa a capa.

### Parámetros clave

- Altura de capa: 0,2 mm como compromiso; 0,12 mm para detalle,
  0,28 mm para rapidez. Afecta a tiempo y acabado, no a resistencia
  tanto como se cree.
- Paredes/perímetros: la resistencia viene sobre todo de las paredes.
- Relleno: porcentaje y patrón (giroide, rejilla, rayo); por encima del
  40 % aporta poco en piezas de maqueta.
- Soportes: normales y en árbol; orientarlos para que dejen la menor
  marca y se retiren fácil.
- Adherencia: falda, borde (*brim*) y balsa; primera capa lenta.
- Temperaturas: PLA 2,85 mm en la UltiMaker; PLA y PETG 1,75 mm en
  Bambu, con perfiles del fabricante como punto de partida.
- Velocidad, aceleración y tiempo estimado; gramos de material y coste
  por pieza.

### Multicolor con AMS

Asignación de colores por pieza o pintado en Bambu Studio, torre de
purga y coste en tiempo y material de cada cambio de color. A veces
imprimir por piezas de un solo color y montar es más rápido y limpio.

## Qué hacemos: actividad práctica

1. **Laminado comparado (60 min).** Cada participante lamina su pieza
   del módulo 3 para la UltiMaker S6 en Cura y para una P1S en Bambu
   Studio, y anota tiempo y gramos en cada caso. ¿Qué máquina conviene
   y por qué?
2. **Experimento de parámetros (45 min).** Una misma pieza pequeña con
   tres combinaciones: capa 0,12/0,2/0,28 mm y relleno 10/40 %. Se
   comparan estimaciones y se eligen dos para imprimir en el módulo 5.
3. **Reparto de producción (45 min).** Laminamos las piezas del kit
   arquitectónico de ArchitectureKIT y de la casa HO de Jonathan
   Piasecki (ver `modelos/`), repartidas entre la S6 y las P1S y entre
   los colores del AMS, con una hoja de producción común: qué imprime
   cada máquina y en qué orden.

## Evaluación

Hoja de producción completa y justificación de parámetros por grupo.

## Referencias

UltiMaker Cura, Bambu Lab y Prusa Research. Documentación oficial en
`referencias/documentacion-oficial.md`.
