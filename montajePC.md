# Guía de montaje físico paso a paso — PC Gaming y Programación

## Resumen de componentes del montaje

| Partida | Modelo exacto | Referencia / Nota de montaje |
| :--- | :--- | :--- |
| **CPU** | AMD Ryzen 5 5600 3,5 GHz Box | Socket AM4, sin gráficos integrados (el monitor va a la GPU). |
| **Disipador** | AMD Wraith Stealth | Incluido en la caja de la CPU, pasta térmica preaplicada. |
| **Placa base** | MSI B550M PRO-VDH WIFI | micro-ATX, 4 ranuras DDR4, `M2_1` con disipador metálico, `JFP1`, Flash BIOS Button. |
| **RAM** | G.Skill Aegis 16 GB (2 × 8 GB) DDR4-3200 CL16 | Instalar en ranuras `DIMMA2` y `DIMMB2` (2.ª y 4.ª desde la CPU). |
| **SSD (1 TB)** | Forgeon Nimbus 500 1 TB M.2 NVMe | Ranura `M2_1` (bajo el disipador *Shield Frozr*). |
| **HDD (2 TB)** | Seagate BarraCuda 3,5" 2 TB SATA III | Bahía inferior de 3,5" en el chasis. |
| **GPU** | Zotac Gaming GeForce RTX 4060 Twin Edge 8 GB | 221,4 mm, 2 slots, requiere 1 × PCIe 8 pines (6+2). |
| **Chasis** | MSI MAG FORGE M100R Negra | Frontal *mesh*, 4 ventiladores ARGB de 120 mm y hub trasero. |
| **PSU** | Seasonic CORE BC-650 (650 W, 80+ Bronze) | 140 mm, cables fijos, conectores nativos. |

---

> **Aviso de seguridad eléctrica y pines AM4**
> - Nunca abras ni manipules el interior de la fuente **Seasonic CORE BC-650**, y no enchufes el cable de corriente a la pared hasta haber revisado todas las conexiones internas (con el interruptor trasero en posición **O / apagado**).
> - Sujeta siempre el **AMD Ryzen 5 5600** por los bordes laterales: los pines dorados van en el propio procesador y se doblan con facilidad si lo apoyas o fuerzas en el socket.

---

## Paso 1 — Preparar herramientas, espacio y seguridad antiestática (ESD)
*Duración estimada: 5–10 min*

1. Trabaja sobre una mesa dura, amplia y sin moqueta debajo.
2. Reúne:
   - Destornillador de estrella **PH2** de punta larga (preferiblemente imantada).
   - Destornillador pequeño **PH1** para el tornillo del SSD M.2.
   - Bridas para recoger cables.
   - Un cuenco o bandeja para separar tornillos (caja, placa y fuente).
3. Saca los componentes de sus bolsas **solo cuando los vayas a usar** y descarga electricidad estática tocando la chapa metálica sin pintar del chasis **MSI MAG FORGE M100R** cada pocos minutos.
4. Verifica el contenido básico de las cajas: al menos **1 cable SATA** y los **tornillos M.2** en la caja de la placa base, y que el **Ryzen 5 5600** incluya su disipador **Wraith Stealth**.

**Verificación:** todas las piezas identificadas, herramientas listas y mesa despejada.

---

## Paso 2 — Premontaje fuera del chasis (CPU, RAM, SSD M.2 y disipador)
*Duración estimada: 15–20 min*

Apoya la **MSI B550M PRO-VDH WIFI** encima de su propia caja de cartón (nunca sobre la bolsa antiestática plateada, que es conductora por fuera).

1. **Procesador (Ryzen 5 5600):**
   - Levanta la palanca metálica lateral del socket AM4 hasta que quede vertical (90°).
   - Alinea el **triángulo dorado** de una esquina del procesador con el **triángulo marcado en el plástico del socket**.
   - Déjalo caer por su propio peso **sin apretar**; debe quedar completamente plano. Baja la palanca hasta encajarla en su pestaña.
2. **Memoria RAM (G.Skill Aegis 2 × 8 GB):**
   - Abre las pestañas superiores de las ranuras **2.ª y 4.ª contando desde la CPU** (`DIMMA2` y `DIMMB2`).
   - Alinea la muesca inferior de cada módulo con el tabique de la ranura y presiona verticalmente con ambos pulgares hasta oír un clic firme y ver las pestañas cerradas.
3. **SSD principal (Forgeon Nimbus 500 1 TB):**
   - Desatornilla y retira el disipador metálico superior (`M.2 Shield Frozr`) que cubre la ranura **`M2_1`**.
   - Inserta el SSD en un ángulo de 20–30° con la etiqueta hacia arriba hasta que los contactos entren a fondo.
   - Bájalo suavemente y **retira el plástico protector** de la almohadilla térmica gris pegada bajo el disipador metálico antes de volver a colocarlo y atornillarlo (usa el tornillo/anclaje de la caja de la placa).
4. **Disipador (AMD Wraith Stealth):**
   - Desatornilla los **dos soportes negros de plástico** que rodean el socket AM4 y guárdalos (no tires la **chapa metálica trasera** que queda suelta debajo; mantén la placa plana sobre el cartón).
   - Sin tocar la **pasta térmica preaplicada**, coloca el disipador orientando su cable de 4 pines hacia el conector **`CPU_FAN1`** (borde superior derecho).
   - Aprieta los 4 tornillos con muelle **en cruz (X)**, dando solo 2 o 3 vueltas a cada uno en cada ronda, hasta que hagan tope sin forzar.
   - Conecta el cable del ventilador en **`CPU_FAN1`**.

**Verificación:** CPU plana con palanca cerrada, 2 módulos RAM a la misma altura, disipador firme sin balanceo y cable en `CPU_FAN1`.

---

## Paso 3 — Preparar el chasis y montar la fuente de alimentación
*Duración estimada: 15–20 min*

1. Retira los tornillos moleteados traseros y extrae el **lateral de cristal templado** (apóyalo sobre una cama o cartón, nunca directamente sobre suelo cerámico) y el **lateral metálico derecho**.
2. **Separadores (`standoffs`):** comprueba que los **8 separadores de latón** coinciden exactamente con los **8 orificios** de la placa micro-ATX. Si sobra alguno en una posición sin agujero, desenróscalo para evitar cortocircuitos.
3. **Chapa trasera I/O:** colócala desde dentro en el hueco rectangular trasero del chasis (con las aberturas de audio y red orientadas según la placa) y presiona firmemente las 4 esquinas hasta que haga clic.
4. **Fuente de alimentación (Seasonic CORE BC-650, 140 mm):**
   - Introdúcela en la cámara inferior desde el lateral derecho con el **ventilador mirando hacia abajo** (hacia la rejilla inferior con filtro) y la toma de corriente hacia atrás.
   - Fíjala con los **4 tornillos gruesos** incluidos con la fuente.
   - Pasa ya el cable **`CPU 4+4p`** por detrás de la bandeja hasta el agujero superior izquierdo (suele quedar estrecho una vez atornillada la placa).

**Verificación:** chapa I/O plana sin pestañas dobladas, 8 separadores alineados y fuente bien sujeta.

---

## Paso 4 — Instalar placa base, HDD de 2 TB y tarjeta gráfica
*Duración estimada: 20–25 min*

Sigue este orden para que la gráfica no te tape el acceso a los puertos SATA:

1. **Placa base:** con el chasis tumbado, desliza la placa hacia la izquierda hasta que los puertos traseros encajen en la chapa I/O (sin que ninguna patilla metálica entre en un puerto USB o Ethernet). Fija los **8 tornillos de placa base** en cruz hasta que queden firmes, sin forzar.
2. **HDD de 2 TB (Seagate BarraCuda 3,5"):** desliza el disco en la jaula inferior de 3,5" (con sus conectores SATA mirando hacia el lado de los cables) y fíjalo con **4 tornillos laterales de HDD** de la caja.
3. **Cable de datos SATA (antes que la GPU):** conecta un extremo del cable **SATA III** en uno de los 4 puertos SATA laterales inferiores derechos de la placa base y llévalo hasta el HDD.
4. **Tarjeta gráfica (Zotac RTX 4060 Twin Edge, 2 slots):**
   - Retira **2 tapas metálicas** traseras alineadas con la ranura PCIe x16 principal (la reforzada en metal).
   - Abre la pestaña de retención del extremo derecho de la ranura PCIe, alinea la gráfica y presiona verticalmente hasta que haga clic.
   - Atorníllala firmemente a la parte trasera del chasis.

**Verificación:** placa centrada en la chapa I/O, HDD sujeto, cable SATA conectado antes de montar la gráfica y RTX 4060 firme y horizontal.

---

## Paso 5 — Conectar cables eléctricos, de datos, ARGB y panel frontal
*Duración estimada: 20–30 min*

Cada cable tiene muesca de seguridad para entrar en una única posición. Empuja recto hasta que las pestañas hagan clic:

1. **Placa y CPU:** conecta **`ATX 24 pines`** (20+4 unidos) en el lateral derecho y **`EPS CPU 4+4 pines`** (etiquetado *CPU*) en la esquina superior izquierda.
2. **GPU:** conecta **1 × `PCIe 6+2 pines`** (unidos formando 8 pines) a la Zotac RTX 4060. Recoge el conector PCIe sobrante con una brida.
3. **HDD SATA:** conecta el extremo libre del cable de **datos SATA** y **1 conector de energía SATA** de la fuente al Seagate BarraCuda 2 TB.
4. **Ventiladores y hub ARGB:** conecta la alimentación **SATA** de la controladora ARGB trasera de la caja a otro conector SATA libre de la fuente. Asegúrate de que los cables de giro de los ventiladores estén conectados a los encabezados **`SYS_FAN`** de la placa.
5. **Panel frontal:**
   - **`USB 3.2 Gen 1`** (cable grueso; alinéalo recto para no doblar sus pines).
   - **`USB 2.0`** en `JUSB1` / `JUSB2`.
   - **`HD AUDIO`** en `JAUD1` (esquina inferior izquierda, guía por el agujero ciego).
   - **`JFP1`** (esquina inferior derecha):

| Fila | Pin izquierda | Pin centro-izq. | Pin centro-der. | Pin derecha | Pin extremo der. |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Superior (pares)** | `2`: Power LED + | `4`: Power LED − | `6`: Power Switch | `8`: Power Switch | `10`: *(Vacío / No Pin)* |
| **Inferior (impares)** | `1`: HDD LED + | `3`: HDD LED − | `5`: Reset Switch | `7`: Reset Switch | `9`: *(Reservado)* |

   *(Power Switch y Reset Switch no tienen polaridad. Si el botón LED del chasis va al hub ARGB *Insta-Light Loop*, déjalo ahí.)*
6. **Antenas Wi-Fi:** enrosca las **2 antenas doradas** en el panel trasero de la placa.

**Verificación:** ningún cable roza con aspas de ventiladores, conectores de energía encajados a fondo y la tapa trasera cierra sin presión excesiva.

---

## Paso 6 — Primer encendido (POST), BIOS y temperaturas iniciales
*Duración estimada: 10–15 min*

1. Deja el lateral de cristal quitado en el primer arranque.
2. Conecta teclado, ratón y el **cable de vídeo (HDMI o DisplayPort) directamente a la Zotac RTX 4060** (nunca a la placa base).
3. Enchufa la fuente, pasa el interruptor trasero de **O a I** y pulsa el botón de encendido.
4. En **BIOS (`Supr` / `Delete` repetidamente)** verifica en *EZ Mode*:
   - **CPU:** AMD Ryzen 5 5600.
   - **RAM:** 16384 MB (16 GB).
   - **M.2_1:** Forgeon Nimbus 500 1 TB.
   - **SATA:** Seagate ST2000DM008 2 TB.
5. Activa **`A-XMP` → `Profile 1`** para que la RAM funcione a **3200 MHz**.
6. Comprueba que la temperatura de la CPU en reposo en BIOS sea estable (normal entre **35 y 50 °C** con Wraith Stealth; si sube por encima de 70–75 °C, apaga y revisa el apriete del disipador).
7. Pulsa **`F10`** para guardar cambios y reiniciar. Cuando confirmes el arranque, apaga y coloca el lateral de cristal y el filtro magnético superior.

> **Nota al instalar Windows:** un HDD nuevo de 2 TB aparece sin inicializar y no sale en «Este equipo» hasta que entres en **Administración de discos**, lo inicialices en **GPT** y crees un **Nuevo volumen simple**.