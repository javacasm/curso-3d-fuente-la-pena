# Módulo 3. Modelado 3D para impresión (5 h)

Sesión 3.

## Qué queremos conseguir

Que cada participante diseñe una pieza propia pensada para imprimirse,
no solo modelada: con espesores que la máquina puede hacer, voladizos
controlados y tolerancias para que las piezas encajen. Es el paso que
separa «descargar un STL» de «fabricar lo que necesito».

## Contenidos

### Herramientas

- **Tinkercad** (Autodesk): entrada suave, formas básicas y
  operaciones booleanas; ideal para la primera pieza.
- **FreeCAD** (comunidad FreeCAD, software libre): modelado paramétrico
  con croquis y medidas; la herramienta para seguir en el centro.
- Mención a Blender (Blender Foundation) para formas orgánicas y
  reparación de mallas escaneadas.

### Modelado de elementos constructivos

- Perfiles y secciones: vigas, pilares, carpintería.
- Piezas de maqueta a escala: muros con huecos, cubiertas, escaleras.
- Uso de medidas reales y escala de trabajo (1:50, 1:100) desde el
  primer croquis.

### Diseño para fabricación aditiva (DfAM)

- Espesor mínimo de pared según boquilla (0,4 mm): paredes de 1,2 mm
  o más para piezas resistentes.
- Voladizos: hasta unos 45° sin soporte en FDM; chaflanes en lugar de
  voladizos horizontales.
- Puentes, huecos y agujeros: el agujero horizontal sale ovalado;
  compensar o reorientar.
- Tolerancias de encaje: 0,2–0,4 mm de holgura en FDM según máquina.
- Orientación: la pieza es más débil entre capas; orientar según el
  esfuerzo que soportará.
- Resina: espesor mínimo, huecos con drenaje y ventosas; se retoma en
  el módulo 6.

### Formatos

STL (malla sin unidades ni color), OBJ (con color y textura) y 3MF
(unidades, color y ajustes de impresión). Exportar siempre comprobando
unidades en milímetros y escala.

## Qué hacemos: actividad práctica

1. **Estudio de despiece (30 min).** Analizamos el kit arquitectónico
   de ArchitectureKIT (ver `modelos/`): cómo se dividen vigas, pilares,
   forjados, escaleras y tabiques para imprimirse y encajar.
2. **Primera pieza guiada (60 min).** Siguiendo al docente en
   Tinkercad o FreeCAD: un detalle constructivo sencillo con medidas,
   por ejemplo un tramo de muro con hueco de ventana a escala 1:50.
3. **Pieza propia (120 min).** Cada participante modela su pieza
   —detalle constructivo o elemento de maqueta— aplicando las reglas
   DfAM. El docente revisa espesores y voladizos antes de exportar.
4. **Exportación y revisión (30 min).** STL/3MF en milímetros,
   comprobación de la malla y nombre de fichero con autor y escala.
   Las piezas se laminan en el módulo 4.

## Evaluación

Pieza exportada que cumple espesores, voladizos y escala, revisada por
el docente.

## Referencias

FreeCAD, Tinkercad (Autodesk), Blender Foundation, 3MF Consortium y
Prusa Research. Documentación oficial en
`referencias/documentacion-oficial.md`.
