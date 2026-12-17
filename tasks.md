# Plan de ejecución paso a paso — PC 800 €

> **Regla de trabajo:** ejecutar **una sola tarea cada vez**. No avanzar a la siguiente hasta comprobar y aprobar el resultado de la actual.
git 
- [x] **Tarea 1 — Definir plataforma base** — Ryzen 5 5600 BOX (AM4, 65 W TDP, con Wraith Stealth, sin iGPU) + MSI B550M PRO-VDH WIFI (B550, mATX, 4 DIMM, 2 M.2, 4 SATA, Flash BIOS Button) + 16 GB (2×8 GB) DDR4-3200 CL16. Coste real: [AÑADIR €].

- [x] **Tarea 2 — Elegir almacenamiento (1 TB SSD NVMe + 2 TB HDD)** — Forgeon Nimbus 500 1 TB (`FO-SSD-NIM500-1TB`, M.2 2280, PCIe 4.0 x4 NVMe 1.4, sin disipador propio, 144,99 €) + Seagate BarraCuda 3,5" 2 TB (`ST2000DM008`, SATA III, 7200 RPM, SMR, 139,95 €). Cable SATA en caja de MSI B550M PRO-VDH WIFI: 2 cables en rev. v1.7 (revisar caja por cambio v1.9 de 01/2024; cable suelto 1,98 € si faltase). Subtotal ref. PcComponentes (17/12/2026): 284,94 €.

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