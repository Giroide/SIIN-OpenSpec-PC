# Plan de ejecución paso a paso — PC 800 €

> **Regla de trabajo:** ejecutar **una sola tarea cada vez**. No avanzar a la siguiente hasta comprobar y aprobar el resultado de la actual.

- [ ] **Tarea 1 — Definir plataforma base (CPU + placa base + 16 GB RAM)**
  - **Dependencia:** ninguna.
  - **Reglas a verificar:** `R-COMP-01`, `R-COMP-03` (16 GB RAM), `R-FIS-03` (formato placa), `R-ECON-03` (piezas nuevas).
  - **Acción:** seleccionar un pack compatible (valorando coste total DDR4 vs. DDR5), indicando socket, chipset, compatibilidad de BIOS, formato (ATX/micro-ATX), cantidad de ranuras DIMM, ranuras M.2 NVMe y puertos SATA disponibles, más si la CPU incluye disipador.
  - **Criterio de validación:** compatibilidad 100 % confirmada en especificaciones oficiales y precio acumulado dentro del margen previsto para el resto del equipo.

- [ ] **Tarea 2 — Elegir almacenamiento (1 TB SSD NVMe + 2 TB HDD)**
  - **Dependencia:** Tarea 1.
  - **Reglas a verificar:** `R-COMP-02`, `R-COMP-03` (capacidades mínimas), `R-ECON-03` (piezas nuevas).
  - **Acción:** seleccionar 1 TB SSD M.2 NVMe y 2 TB HDD, indicando formato exacto (M.2 2280 y 3,5" o 2,5"), interfaz, confirmación de ranuras/puertos libres en la placa base elegida y si se incluye cable SATA.
  - **Criterio de validación:** ambas unidades encajan sin conflictos en la placa de la Tarea 1 y suman capacidades exigidas.

- [ ] **Tarea 3 — Seleccionar GPU y decidir refrigeración de CPU**
  - **Dependencia:** Tarea 1.
  - **Reglas a verificar:** `R-ECON-03` (piezas nuevas), `R-COMP-04` (refrigeración), preparación para `R-FIS-01`, `R-FIS-02`, `R-ELEC-01` y `R-ELEC-02`.
  - **Acción:** proponer una GPU dedicada adecuada para gaming (incluyendo VRAM razonable para juegos actuales) y decidir entre disipador de serie o torre dedicada. Registrar obligatoriamente: **longitud exacta de GPU (mm)**, **altura exacta de disipador (mm)**, **consumo/TDP**, **PSU recomendada por fabricante** y **conectores PCIe exactos**.
  - **Criterio de validación:** todas las medidas físicas y eléctricas extraídas de la ficha oficial; presupuesto restante suficiente para chasis, PSU y envíos.

- [ ] **Tarea 4 — Elegir chasis (nuevo o de segunda mano)**
  - **Dependencia:** Tareas 1, 2 y 3.
  - **Reglas a verificar:** `R-ECON-03`, `R-FIS-01`, `R-FIS-02`, `R-FIS-03`, `R-FIS-04`, `R-COMP-04`.
  - **Acción:** seleccionar una caja compatible comprobando numéricamente que: largo máx. GPU > largo GPU + margen; altura máx. disipador > altura disipador; soporta formato de placa y PSU; tiene bahía para el HDD elegido; ocupa ≤ 1 m²; incluye ventilación adecuada (o añadir ventiladores). Si es de segunda mano, verificar estado, tornillería/separadores, panel frontal y envío.
  - **Criterio de validación:** ninguna incompatibilidad física ni térmica; dimensiones documentadas en mm.

- [ ] **Tarea 5 — Elegir fuente de alimentación (PSU)**
  - **Dependencia:** Tareas 1, 2, 3 y 4.
  - **Reglas a verificar:** `R-ELEC-01`, `R-ELEC-02`, `R-ELEC-03`, `R-FIS-03`, `R-ECON-03` (nueva).
  - **Acción:** seleccionar una PSU nueva de marca reconocida con certificación ≥ 80 Plus Bronze y protecciones eléctricas básicas. Contrastar potencia frente al cálculo con margen y recomendación oficial de la GPU, listar conectores nativos (24p, EPS, PCIe exactos, SATA) y comprobar su formato/longitud en el chasis elegido.
  - **Criterio de validación:** cero adaptadores necesarios, potencia con margen de seguridad y compatibilidad física confirmada con el chasis.

- [ ] **Tarea 6 — Auditoría final y tabla de presupuesto definitivo**
  - **Dependencia:** Tareas 1 a 5 aprobadas.
  - **Reglas a verificar:** **todas** (`R-ECON-01` a `R-COMP-04`) y criterios de aceptación de `spec.md`.
  - **Acción:** elaborar la tabla final con cada componente exacto, estado (nuevo / 2.ª mano si es el chasis), tienda o referencia, precio con IVA, gastos de envío y suma total. Adjuntar checklist final de cumplimiento con todas las medidas críticas (mm, vatios, conectores, socket, RAM, bahías).
  - **Criterio de validación:** total final **≤ 800,00 €** con IVA y envío incluidos y 0 reglas pendientes o incumplidas.

- [ ] **Tarea 7 — Redactar la guía de montaje físico paso a paso**
  - **Dependencia:** Tarea 6 aprobada.
  - **Reglas a verificar:** alcance confirmado en `proposal.md`.
  - **Acción:** escribir la guía de montaje personalizada para los modelos concretos elegidos en la Tarea 6 (siguiendo los 6 bloques de `design.md`), incluyendo verificación de primer arranque en BIOS y detección de SSD, HDD y RAM.
  - **Criterio de validación:** un alumno puede seguir la guía de principio a fin sin dudas sobre qué cable o tornillo corresponde a cada componente.