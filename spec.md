# Especificación y restricciones obligatorias — PC 800 €

## 1. Restricciones económicas
- **R-ECON-01 (Presupuesto tope):** El coste total no puede superar los **800,00 €**.
- **R-ECON-02 (Qué incluye el precio):** [ IVA y gastos de envío incluidos].
- **R-ECON-03 (Estado de las piezas):** Todos los componentes presupuestados deben ser nuevos [solo se permite segunda mano en el chásis].

## 2. Restricciones físicas y de espacio
- **R-FIS-01 (Longitud de la GPU):** La tarjeta gráfica elegida (mm) debe ser más corta que la longitud máxima admitida por la caja, dejando margen para instalación y flujo de aire.
- **R-FIS-02 (Altura del disipador):** La altura del disipador de CPU (mm) debe ser inferior al límite máximo del chasis.
- **R-FIS-03 (Formatos compatibles):** El formato de la placa base (ATX, micro-ATX, mini-ITX) y el de la fuente de alimentación (ATX/SFX) deben estar soportados por la caja.
- **R-FIS-04 (Espacio exterior):** no hay límite de espacio, siempre que no supere el metro cuadrado.

## 3. Restricciones eléctricas
- **R-ELEC-01 (Potencia mínima):** La fuente de alimentación (PSU) debe cubrir el consumo estimado de CPU + GPU + resto de componentes con margen de seguridad (el mínimo exacto en vatios se concretará al definir el uso y la GPU).
- **R-ELEC-02 (Conectores necesarios):** La PSU debe incluir de forma nativa todos los conectores requeridos por la placa base y la tarjeta gráfica (sin depender de adaptadores).
- **R-ELEC-03 (Fiabilidad):** Fuente de marca reconocida con protecciones eléctricas básicas y certificación de eficiencia mínima recomendada (p. ej. 80 Plus Bronze o superior).

## 4. Restricciones técnicas y de compatibilidad
- **R-COMP-01 (Plataforma):** Socket de CPU, chipset/BIOS de la placa base y estándar de memoria RAM (DDR4/DDR5) 100 % compatibles entre sí.
- **R-COMP-02 (Almacenamiento):** La placa base debe contar con las ranuras M.2 NVMe y/o puertos SATA necesarios para los discos elegidos (y capacidad suficiente para el uso previsto).
- **R-COMP-03 (Requisitos según uso):** [mínimo 16gb de RAM, 1TB SDD y 2TB HDD, VRAM no importa porque no está destinado a IA local].
- **R-COMP-04 (Refrigeración):** Ventilación suficiente de serie o añadida dentro de presupuesto para garantizar un flujo de aire adecuado.

## 5. Criterios de aceptación (cuándo damos por buena la lista)
- Total final **≤ 800,00 €**.
- Ninguna regla física, eléctrica o lógica incumplida ni sin comprobar.
- Cada medida crítica (mm de GPU/disipador, vatios y conectores de PSU, socket y tipo de RAM) queda documentada antes de redactar el presupuesto definitivo.