# Módulo 2. Escaneado 3D y fotogrametría (4 h)

Sesiones 1 (segunda parte) y 2.

## Qué queremos conseguir

Que el grupo sea capaz de pasar un objeto real a un modelo 3D
imprimible por tres vías —escáner de escritorio, escáner portátil y
fotogrametría con el móvil— y de juzgar cuándo basta cada una. En
edificación esto sirve para levantar elementos existentes: una moldura,
un herraje, un rincón del aula o una fachada.

## Contenidos

### Principios

- **Luz estructurada:** el escáner proyecta un patrón de luz y calcula
  la deformación sobre el objeto. Es el principio del CR-Scan Lizard
  (LED + infrarrojo cercano) y del RANGE 3.
- **Triangulación:** medir ángulos desde dos puntos conocidos.
- **Fotogrametría (SfM, *structure from motion*):** reconstruir la
  geometría a partir de muchas fotos solapadas; el programa busca
  puntos comunes entre imágenes.

### Creality CR-Scan Lizard con CR Studio 2

- Importación del fichero de calibración y comprobación previa.
- Modo plato giratorio: objetos pequeños, captura automática por
  rotación; mantener el objeto a 300–400 mm del escáner.
- Modo a mano: rodear el objeto despacio, con solape constante.
- Fusión de capturas, relleno de agujeros y exportación STL/OBJ/PLY.
- Limitaciones: superficies brillantes, negras o transparentes;
  ayuda el spray mate o la luz difusa.

### Revopoint RANGE 3 con Revo Scan 6

- Escáner portátil para objetos grandes y levantamientos, con color.
- Requisitos de ordenador elevados: procesador y gráfica potentes; se
  trabaja con el equipo del docente si el aula no llega.
- Distancia de trabajo, velocidad de captura y seguimiento por color y
  por geometría.

### Fotogrametría con el móvil

- **Scaniverse Classic** (Niantic Spatial): gratuito, sin cuenta,
  procesa en el propio móvil y exporta OBJ. Opción principal para los
  24 participantes. Usar modo Mesh, no Splat.
- **KIRI Engine** (KIRI Innovations): nivel Basic gratuito con STL
  directo; sube las fotos a su nube, así que se usa con la cuenta del
  docente y un objeto de referencia.
- **Meshroom** (AliceVision, código abierto) en ordenador, para quien
  quiera seguir en casa; necesita gráfica NVIDIA para el paso denso.
- Evitar RealityScan (Epic Games) con menores de 18 años: su licencia
  lo prohíbe.
- Técnica: 40–80 fotos rodeando el objeto, luz difusa, una referencia
  de escala conocida en la escena y nada de objetos en movimiento.

### Limpieza de mallas

Con MeshLab (Visual Computing Lab, ISTI-CNR) y Blender (Blender
Foundation): cerrar agujeros, quitar ruido y partes sobrantes, reducir
triángulos, orientar la pieza y escalarla a tamaño real con la
referencia medida. Una malla «bonita» no siempre es imprimible: debe
ser cerrada, sin caras invertidas y con espesor.

## Qué hacemos: actividad práctica

1. **Escaneo guiado (45 min).** El docente escanea un elemento
   constructivo —moldura, herraje o pieza de maqueta— con el Lizard en
   plato giratorio, explicando cada paso de CR Studio 2.
2. **Tres vías, un objeto (90 min).** Por grupos, el mismo objeto con
   Lizard a mano, con el móvil (Scaniverse) y, un grupo, un rincón del
   taller con el RANGE 3. Cada grupo anota tiempo, equipo necesario y
   problemas encontrados.
3. **Limpieza y escala (60 min).** Cada grupo limpia su malla, la
   escala con la referencia y la deja cerrada y orientada, lista para
   laminar en el módulo 4.
4. **Comparativa (30 min).** Puesta en común con tabla en la pizarra:
   precisión, tiempo, coste, tamaño máximo y qué vía elegirían para una
   moldura, una silla y una fachada.

## Evaluación

Malla cerrada, escalada y exportada por grupo, y la tabla comparativa.

## Referencias

Creality, Revopoint, Niantic Spatial, KIRI Innovations, AliceVision,
MeshLab (ISTI-CNR) y Blender Foundation. Documentación oficial en
`referencias/documentacion-oficial.md`.
