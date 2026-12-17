# Diseño técnico y arquitectura — PC 800 € (Gaming y programación)

> **Alcance de este documento:** define decisiones de arquitectura, criterios de dimensionado y reglas de verificación **sin elegir todavía marcas ni modelos concretos** (eso se resuelve en `tasks.md`).

## 1. Reparto orientativo del presupuesto (800,00 € IVA y envío incluidos)
Distribución interna de partida para mantener equilibrio entre gaming y programación; no representa precios de mercado y se podrá reajustar en `tasks.md` sin superar nunca el tope de `R-ECON-01`:

| Partida | % orientativo | Tope orientativo (€) | Prioridad |
| --- | --- | --- | --- |
| Tarjeta gráfica (GPU) | 32 % | ~256 € | Alta (gaming) |
| Procesador (CPU) | 17 % | ~136 € | Alta (programación y gaming) |
| Almacenamiento (1 TB SSD + 2 TB HDD) | 14 % | ~112 € | Obligatoria (`R-COMP-03`) |
| Placa base | 12 % | ~96 € | Media (compatibilidad y expansión) |
| Fuente de alimentación (PSU) | 8 % | ~64 € | Obligatoria (seguridad y estabilidad) |
| Memoria RAM (16 GB) | 6 % | ~48 € | Obligatoria (`R-COMP-03`) |
| Chasis (nuevo o 2.ª mano) | 6 % | ~48 € | Ajustable según mercado |
| Disipador / ventiladores extra y margen de envío | 5 % | ~40 € | Reserva para `R-ECON-02` y `R-COMP-04` |
| **Total objetivo** | **100 %** | **800,00 €** | **Nunca superar 800,00 €** |

## 2. Plataforma, formato y memoria
- **Factor de forma preferente:** torre **micro-ATX** o **ATX** estándar con fuente **ATX**. Se evita mini-ITX por sobrecoste habitual y menor espacio para discos duros y flujo de aire.
- **Elección de plataforma (DDR4 vs. DDR5):** se decidirá en `tasks.md` comparando el **coste total del pack CPU + placa base + 16 GB RAM**, priorizando que la plataforma no recorte presupuesto a la GPU dedicada ni al almacenamiento obligatorio.
- **CPU y BIOS:** procesador orientado a uso mixto (gaming y compilación/entornos de programación). La placa base debe soportar el procesador de fábrica o disponer de actualización de BIOS sin necesidad de otra CPU.
- **RAM:** configuración mínima de **16 GB en Dual Channel (2 × 8 GB)** para aprovechar mejor el ancho de banda en gaming. Siempre que encaje en presupuesto, preferir placa con **4 ranuras DIMM** para poder ampliar a 32 GB en el futuro.
- **GPU:** tarjeta gráfica dedicada para gaming. Aunque no se destine a IA local, se comprobará que disponga de una cantidad de VRAM adecuada para juegos actuales en la resolución objetivo, además de registrar su longitud exacta en mm y su consumo.

## 3. Arquitectura de almacenamiento
- **Unidad principal — 1 TB SSD M.2 NVMe:** sistema operativo, herramientas de programación y juegos principales. La placa debe tener al menos **1 ranura M.2 NVMe** compatible (formato estándar 2280).
- **Unidad secundaria — 2 TB HDD:** datos, proyectos, copias de seguridad y juegos menos frecuentes. La placa debe ofrecer al menos **1 puerto SATA libre**, confirmar disponibilidad de cable de datos SATA y verificar el tamaño físico del disco: si es HDD de **3,5"**, el chasis debe incluir **al menos una bahía de 3,5"**.

## 4. Arquitectura eléctrica y térmica
- **Dimensionado de la PSU (`R-ELEC-01`):** tomar el mayor valor entre:
  1. `(Consumo pico CPU + consumo pico GPU + ~75 W de placa, RAM, discos y ventiladores) × 1,30` (30 % de margen).
  2. La potencia mínima recomendada oficialmente por el fabricante de la GPU elegida.
- **Conectividad nativa (`R-ELEC-02`):** ATX 24 pines, EPS CPU (4+4 pines o el requerido por la placa), conectores PCIe de alimentación exactos exigidos por la GPU **sin adaptadores** y conectores de alimentación SATA suficientes para el HDD.
- **Calidad (`R-ELEC-03`):** formato ATX (o el admitido por el chasis), marca reconocida, certificación **80 Plus Bronze o superior** y protecciones eléctricas básicas documentadas (OVP, UVP, OCP, OPP, SCP).
- **Refrigeración (`R-COMP-04`):** aprovechar disipador incluido si la CPU lo trae y rinde adecuadamente; en caso contrario, añadir disipador de torre dentro de presupuesto. Flujo de aire mínimo en chasis: entrada frontal y extracción trasera (al menos 2 ventiladores operativos).

## 5. Criterios para validar chasis de segunda mano (`R-ECON-03`)
Solo el chasis puede ser de segunda mano. Para darlo por válido antes del presupuesto final:
1. Identificar el modelo exacto y contrastar en ficha oficial: longitud máx. GPU (mm), altura máx. disipador (mm), formatos de placa/PSU y bahía de 3,5" (si el HDD es de ese tamaño).
2. Confirmar que conserva separadores (*standoffs*), tornillería esencial, cableado del panel frontal en buen estado y ventiladores funcionales (o presupuestar su reemplazo dentro de los 800 €).
3. Comprobar que su huella no supera **1 m²** (`R-FIS-04`), requisito fácil de cumplir en cualquier torre estándar.
4. Sumar gastos de envío si se compra a distancia (`R-ECON-02`).

## 6. Estructura de la guía de montaje físico paso a paso
Al final de `tasks.md` se redactará una guía adaptada a los modelos exactos elegidos, con estos bloques:
1. Herramientas necesarias, superficie de trabajo y prevención de electricidad estática (ESD).
2. Premontaje fuera del chasis (CPU, RAM en ranuras correctas, SSD M.2 y disipador).
3. Preparación del chasis (separadores, chapa I/O si no es integrada, instalación de PSU y gestión previa de cables).
4. Instalación de placa base, HDD de 2 TB y tarjeta gráfica.
5. Conexiones eléctricas y de datos (24 pines, EPS, PCIe GPU, SATA datos + energía, panel frontal y ventiladores).
6. Comprobación visual, primer encendido (POST), configuración básica de BIOS (perfil XMP/EXPO y detección de los dos discos) y revisión inicial de temperaturas.

## 7. Matriz de verificación (`spec.md` → `design.md`)
| Regla | Qué se comprueba antes del presupuesto final |
| --- | --- |
| `R-ECON-01` / `R-ECON-02` | Suma total de piezas + IVA + envíos ≤ 800,00 €. |
| `R-ECON-03` | Todos los componentes nuevos salvo, opcionalmente, el chasis. |
| `R-FIS-01` / `R-FIS-02` | Longitud GPU (mm) y altura disipador (mm) menores al máximo oficial del chasis (con margen de montaje). |
| `R-FIS-03` / `R-FIS-04` | Formatos placa/PSU compatibles con el chasis y superficie ocupada ≤ 1 m². |
| `R-ELEC-01` / `R-ELEC-02` / `R-ELEC-03` | Vatios con margen, conectores nativos sin adaptadores, certificación ≥ 80 Plus Bronze y protecciones. |
| `R-COMP-01` / `R-COMP-02` | Socket, chipset/BIOS, DDR4/DDR5, ranura M.2 NVMe y puerto SATA compatibles. |
| `R-COMP-03` / `R-COMP-04` | ≥ 16 GB RAM, 1 TB SSD, 2 TB HDD y ventilación adecuada en chasis y CPU. |