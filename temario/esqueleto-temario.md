# Curso de Especialización: Generación de Modelos e Impresión 3D para Proyectos de Edificación

## Documentación digital del temario — esqueleto v1 (18/12/2026)

IES Fuente de la Peña (Jaén) · Departamento de Edificación y Obra Civil
Docente: José Antonio Vacas Martínez · 24 participantes · 30 horas presenciales

### Sesiones confirmadas

| Sesión | Fecha | Horario | Horas |
|---|---|---|---|
| 1 | Martes 12 de enero de 2027 | 16:30–21:30 | 5 h |
| 2 | Miércoles 13 de enero de 2027 | 16:30–19:30 | 3 h |
| 3 | Jueves 14 de enero de 2027 | 16:30–21:30 | 5 h |
| 4 | Martes 19 de enero de 2027 | 16:30–21:30 | 5 h |
| 5 | Miércoles 20 de enero de 2027 | 16:30–19:30 | 3 h |
| 6 | Martes 26 de enero de 2027 | 16:30–21:30 | 5 h |
| 7 | Miércoles 27 de enero de 2027 | 16:30–20:30 | 4 h |

Equipamiento del centro: escáner 3D de escritorio 3D Makerpro, escáner
Creality CR-Scan Lizard, impresora FDM UltiMaker S6 (filamento de
**2,85 mm**), impresoras Bambu Lab P1S con AMS e impresora de resina
Creality HALOT-ONE-PLUS. Adquirido para el curso con el presupuesto de
materiales de ~700 €: escáner Revopoint RANGE 3, estación de
lavado/curado Elegoo Mercury Plus V3.0, filamentos y EPI (ver
`materiales/`).

> Nota de planificación: las impresiones largas se lanzan al principio de cada
> sesión y se recogen en la siguiente; entre sesiones el docente revisa el
> estado de las máquinas. El miércoles 27 la última hora coincide con la
> tutoría del máster del docente (19:30–20:30): dejar esa hora para
> evaluación/cierre autónomo o ajustar con el centro.

---

## Módulo 1. Introducción a la impresión 3D (3 h) — Sesión 1, primera parte

- Historia y evolución de la fabricación aditiva; patentes clave y expiración
  de la patente FDM de Stratasys (Scott Crump) y nacimiento del proyecto
  RepRap (Adrian Bowyer, Universidad de Bath), base del movimiento maker.
- Tecnologías: FDM/FFF, SLA/LCD (fotopolimerización), SLS, Binder Jetting.
  Comparativa de materiales, precisión, coste y aplicaciones.
- Aplicaciones en edificación y arquitectura: maquetas, prototipos de
  detalles constructivos, encofrados, rehabilitación y patrimonio.
- Seguridad y EPI: ventilación, resinas (guantes de nitrilo, gafas,
  mascarilla), quemaduras, gestión de residuos de resina e IPA.
- Recorrido por el equipamiento del centro y normas de uso del aula-taller.

Práctica: identificación de piezas impresas en FDM y resina; primera
impresión de demostración en la UltiMaker S6.

Referencias: RepRap Project (reprap.org); Prusa Research, *Prusa 3D Printing
Handbook* (Josef Prusa y equipo); UltiMaker, documentación oficial de la
serie S; Creality, manual de la HALOT-ONE-PLUS.

## Módulo 2. Escaneado 3D y fotogrametría (4 h) — Sesiones 1 (2.ª parte) y 2

- Principios del escaneado: luz estructurada, triangulación láser y
  fotogrametría (SfM, *Structure from Motion*).
- Escáner de escritorio 3D Makerpro: calibración, captura, fusión de
  escaneados y exportación (STL/OBJ/PLY).
- Fotogrametría con el móvil: captura fotográfica sistemática (solape,
  iluminación, fondo), procesado en la nube o en PC y escalado con
  referencias conocidas. *(Aplicaciones concretas: ver informe de compras;
  candidatas KIRI Engine, Polycam, Scaniverse de Niantic, RealityScan de
  Epic Games y, en PC, Meshroom de AliceVision y COLMAP de Johannes
  Schönberger/ETH Zürich.)*
- Limpieza y reparación de mallas: MeshLab (Visual Computing Lab,
  CNR-ISTI, Pisa) y Blender (Blender Foundation): cerrar agujeros,
  reducir polígonos, orientar y escalar.

Práctica: escanear un elemento constructivo (pieza, moldura, herraje) con
el Makerpro y con el móvil; comparar resultados y dejar la malla lista
para imprimir.

Referencias: 3D Makerpro, documentación oficial; AliceVision/Meshroom;
COLMAP; MeshLab; Blender Foundation.

## Módulo 3. Modelado 3D para impresión (5 h) — Sesión 3

- Modelado paramétrico y de sólidos: FreeCAD (comunidad FreeCAD, software
  libre) y, como entrada suave, Tinkercad (Autodesk).
- Modelado de elementos constructivos/arquitectónicos: perfiles, detalles
  de carpintería, piezas de maqueta a escala.
- Criterios de diseño para fabricación aditiva (DfAM): espesores mínimos,
  voladizos, tolerancias, orientación y apoyos; diferencias FDM/resina.
- Formatos de exportación: STL, OBJ y 3MF (consorcio 3MF, liderado por
  Microsoft); unidades y escala.

Práctica: modelar una pieza propia (detalle constructivo o elemento de
maqueta) y exportarla en STL/3MF lista para laminar.

Referencias: FreeCAD (freecad.org); Tinkercad (Autodesk); 3MF Consortium;
Prusa Research, guías de diseño para impresión 3D.

## Módulo 4. Laminado y parámetros de impresión FDM (3 h) — Sesión 4, primera parte

- El laminador (*slicer*): UltiMaker Cura (UltiMaker, código abierto) para
  la S6 y, si se incorpora una Bambu Lab, Bambu Studio / OrcaSlicer
  (comunidad OrcaSlicer, derivado de PrusaSlicer de Prusa Research y de
  Bambu Studio).
- Parámetros: altura de capa, paredes, relleno (tipos y porcentaje),
  soportes, adherencia, temperaturas según material (PLA 2,85 mm en la
  UltiMaker; PLA 1,75 mm en Bambu), velocidad y tiempo estimado.
- Generación y revisión del G-code; vista previa capa a capa.

Práctica: laminar la pieza del módulo 3 para la UltiMaker S6 y estimar
tiempo y gramos de filamento.

Referencias: UltiMaker Cura; PrusaSlicer (Prusa Research); OrcaSlicer;
Bambu Lab, wiki oficial.

## Módulo 5. Impresión y mantenimiento FDM (5 h) — Sesiones 4 (2.ª parte) y 5

- Puesta en marcha de la UltiMaker S6: carga de filamento de 2,85 mm,
  calibración de la cama, primera capa.
- Impresión de las piezas del alumnado; resolución de problemas habituales
  (adherencia, *stringing*, atascos, capas despegadas).
- Mantenimiento preventivo: limpieza de boquilla y cama, almacenamiento
  del filamento (humedad), repuestos básicos.
- Si se incorpora la Bambu Lab: comparación de flujo de trabajo, AMS lite
  y multicolor/multimaterial básico.

Práctica: imprimir, retirar y evaluar las piezas; registro de incidencias.

Referencias: UltiMaker, guías de mantenimiento de la serie S; Bambu Lab,
wiki oficial; Prusa Research, *3D Printing Handbook*.

## Módulo 6. Laminado e impresión de resina (5 h) — Sesión 6

- Tecnología LCD: pantalla, fuente UV, resinas estándar y lavables al
  agua; seguridad reforzada (EPI, ventilación, residuos).
- Laminado para resina: CHITUBOX (CBD-Tech) / Lychee Slicer (Mango3D):
  orientación, soportes, huecos y agujeros de drenaje, exposición.
- Impresión en la HALOT-ONE-PLUS: nivelado, cubeta, película FEP,
  tiempos de exposición según resina.
- Lavado y curado: con estación de lavado/curado si se compra; si no,
  lavado manual con agua (resina lavable) o IPA y curado con lámpara UV,
  según indicaciones del fabricante.

Práctica: laminar e imprimir una pieza de detalle (elemento decorativo o
de maqueta) y dejarla lavando/curando para la sesión 7.

Referencias: Creality, manual HALOT-ONE-PLUS; CHITUBOX; Lychee Slicer
(Mango3D); Elegoo/Anycubic, guías de seguridad con resinas.

## Módulo 7. Postprocesado, mantenimiento y cierre (5 h*) — Sesión 7

- Curado final y acabado de piezas de resina; lijado, imprimación y
  pintura de piezas FDM y resina.
- Limpieza y mantenimiento de ambas impresoras; almacenamiento seguro de
  resinas, IPA y filamentos; gestión de residuos.
- Evaluación de las piezas impresas frente a los objetivos del curso.
- Conclusiones, recursos para seguir (comunidades y repositorios de
  modelos: Printables de Prusa Research, Thingiverse de MakerBot/UltiMaker,
  MakerWorld de Bambu Lab) y encuesta de satisfacción.

\* El módulo suma 5 h en la propuesta; la sesión 7 es de 4 h, la hora
restante se integra en la sesión 6 (inicio del postprocesado).

Referencias: Printables (Prusa Research); Thingiverse; MakerWorld
(Bambu Lab); El Cacharreo (blog del docente, elcacharreo.com).

---

## Pendiente de decidir

- Fotogrametría: recomendadas Scaniverse Classic (Niantic Spatial, sin
  cuenta, en el móvil) para el alumnado y KIRI Engine (KIRI Innovations,
  STL directo) con cuenta del docente; evitar RealityScan con menores de
  18 años por su licencia. Confirmar con el centro.
- Qué hacer con la última hora del miércoles 27 (tutoría del docente).
- Estado de la impresora de resina tras probarla en casa desde el 8 de
  enero: posible reparación y repuestos (FEP, pantalla, cubeta).

## Créditos

Documento preparado por José Antonio Vacas Martínez a partir de su
propuesta v4.2 (28/11/2026). Las herramientas y proyectos citados
pertenecen a sus respectivos creadores y comunidades, enlazados en cada
módulo; se reconoce especialmente el trabajo de la comunidad RepRap,
Prusa Research, FreeCAD, Blender Foundation, AliceVision y UltiMaker por
publicar documentación y software abierto que hace posible este curso.
