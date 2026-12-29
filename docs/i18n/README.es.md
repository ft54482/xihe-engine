<p align="center">
  <img src="../../assets/xihe-banner.jpg" alt="Xihe — Motor de inferencia audiovisual nativo C++20/CUDA en bare-metal | 9hao Orange / OrangePro" width="100%" />
</p>

<p align="center">
  <a href="../../README.md">简体中文</a> ·
  <a href="./README.en.md">English</a> ·
  <a href="./README.zh-TW.md">繁體中文</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a> ·
  <strong>Español</strong> ·
  <a href="./README.de.md">Deutsch</a> ·
  <a href="./README.fr.md">Français</a>
</p>

<p align="center">
  <a href="https://v.nat6.net/?lang=en#showcase"><img src="https://img.shields.io/badge/Live%203--Way%20Showcase-v.nat6.net-B87D23?style=for-the-badge" alt="Live Showcase v.nat6.net" /></a>
  <a href="https://v.nat6.net/studio"><img src="https://img.shields.io/badge/9Hao%20Online%20Workbench-Open%20Studio-161513?style=for-the-badge" alt="9Hao Online Studio" /></a>
  <a href="https://github.com/ft54482/xihe-engine/releases/tag/v1.9.16-showcase"><img src="https://img.shields.io/badge/1080p%20Audio%20MP4-Showcase%20Release-272522?style=for-the-badge" alt="Showcase Release MP4" /></a>
  <a href="mailto:yuxiang.han@gmail.com"><img src="https://img.shields.io/badge/Business%20%26%20GPU%20Network-yuxiang.han%40gmail.com-161513?style=for-the-badge" alt="Email yuxiang.han@gmail.com" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Pure%20C%2B%2B20%20%2F%20CUDA-302K%2B%20LOC-161513?style=flat-square" alt="Pure C++20 CUDA 302K+ LOC" />
  <img src="https://img.shields.io/badge/Runtime-Zero%20Python%20%7C%20Zero%20PyTorch%20%7C%20PTX%3D0-272522?style=flat-square" alt="Zero Python Zero PyTorch PTX=0" />
  <img src="https://img.shields.io/badge/2K%20Super--Res-5.47%C3%97%20(~10s)-B87D23?style=flat-square" alt="2K Super-Res 5.47x" />
  <img src="https://img.shields.io/badge/Single%20RTX%205090-1.54%C3%97%20vs%20TELA-B87D23?style=flat-square" alt="1.54x vs TELA" />
  <img src="https://img.shields.io/badge/Cloud%20Cold%20Start-4.5%C3%97%20(~20s)-272522?style=flat-square" alt="4.5x Cold Start" />
  <img src="https://img.shields.io/badge/Host%20RAM--95%25%20to%20-97%25%20(~1.2%20GB)-161513?style=flat-square" alt="Host RAM" />
  <img src="https://img.shields.io/badge/Test%20Ratio-1.04%20%3A%201%20%7C%2086%20Falsifications-272522?style=flat-square" alt="Test Ratio 1.04:1 | 86 Falsifications" />
</p>

---

> **Xihe (羲和)** — bautizado en honor al auriga solar del *Shan Hai Jing* (*Clásico de las Montañas y los Mares*), que rige la luz y el tiempo (*Drive the Sun. Weave Light & Time.*) — es un **motor de inferencia multimodal nativo audio-video en C++20 / CUDA bare-metal** reescrito desde cero con una rigurosa paridad capa por capa por **[9hao Orange / OrangePro (9号橙子)](https://v.nat6.net)**.
>
> **Lo que distingue de inmediato a Xihe de cualquier envoltorio de framework**:
> - **302,000+ líneas de C++20 / CUDA de desarrollo propio** — incluidas **154,000+ líneas de suites de verificación automatizadas y de paridad capa por capa** (relación pruebas/código `1.04 : 1`, biblioteca de **86 falsificaciones empíricas en silicio real**) — con **cero Python, cero PyTorch, cero frameworks ML de código abierto y cero JIT en tiempo de ejecución**;
> - **Último avance clave `v1.9.18` en superresolución 2K (ya en producción completa)**: la tubería nativa de superresolución de píxeles 2K, acelerada mediante ejecución implícita en Tensor Cores, logra **`5.47×` de aceleración (`~60.85 s → 9.5–11.3 s`, ahorrando `~50 s` por trabajo 2K)**; una sola RTX 5090 de 32 GB completa un render integral 5s 2K en solo **`~93 s`** (`64.04 dB / 100% ≤ 1 LSB`, cero artefactos de rejilla 2K, pico de VRAM de solo `23.75 GB` con `6 GB` libres);
> - **Avances a nivel de sistema**: **arranque en frío elástico 4.5× más rápido (`~90 s → ~20 s`)**, **RAM del host reducida entre `95%–97%` (hasta `~1.2 GB`)** y **barreras de hardware drásticamente más bajas** (generación conjunta audio-video 15s 768p en una sola GPU de consumo de 32 GB, ampliándose a RTX 4090 / 4080 / 3090 / 4060 / 3060), habilitando **apagado elástico agresivo** y **rentabilidad API multinivel**;
> - **Enfoque de mercado (To B con comercialización profunda + API para desarrolladores y usuarios finales)**: diseñado para **licencias comerciales de motor, integración en plataformas elásticas y personalización empresarial a medida**, mientras atiende a **desarrolladores y usuarios finales** con API de alto valor a través de **[9hao Orange (v.nat6.net)](https://v.nat6.net)** y nuestro próximo ecosistema de escritorio personal en un clic (*vitrina pública de capacidades: el código fuente del núcleo es propietario y no se publica aquí*).

---

## 🎬 Comparaciones de video sincronizadas de 3 vías (RTX 5090 única)

> Todos los casos se ejecutaron en la **misma GPU NVIDIA RTX 5090 (32 GB, `sm_120`)** con imágenes de referencia oficiales, `1344×768`, `seed=42` y prompts idénticos. Izquierda: MiniMax H3 Oficial (2K) · Centro: TELA CLI · Derecha: **Motor Xihe C++20 / CUDA**.
>
> 🔊 **[Comparar audio nativo a ciegas y alternar Xihe-Max en v.nat6.net](https://v.nat6.net/?lang=en#showcase)** · 📥 **[Descargar MP4 1080p con audio nativo (`v1.9.16-showcase`)](https://github.com/ft54482/xihe-engine/releases/tag/v1.9.16-showcase)**

### Caso 01 · Menú UI de Juego y Carrera (`15.1s · Ref2VA · 1344×768`)

<p align="center">
  <a href="https://v.nat6.net/?lang=en#showcase"><img src="../../assets/demos/case01_game_ui_3way.webp" alt="Case 01 Official vs TELA vs Xihe" width="100%" /></a>
</p>

- **Xihe `337.2s`** vs TELA `505.6s` (**`1.50×` más rápido / `-33%`, 168.4 s ahorrados**), `CONFIRM CONFIG` y partículas nítidas, audio `-14.7 LUFS` sin recorte · [▶ MP4 1080p con audio](https://github.com/ft54482/xihe-engine/releases/download/v1.9.16-showcase/case01_game_ui_3way_official_tela_xihe.mp4)

<details>
<summary>🔍 Ver cuadrícula de fotogramas clave de 4 vías (Official / TELA / Xihe-Max / Xihe)</summary>
<p align="center"><img src="../../assets/demos/case01_game_ui_4way_keyframes.jpg" alt="Case 01 4-Way Keyframes" width="100%" /></p>
</details>

### Caso 02 · Videoclip Trap Detectives (`10.1s · Ref2VA · 1344×768`)

<p align="center">
  <a href="https://v.nat6.net/?lang=en#showcase"><img src="../../assets/demos/case02_trap_mv_3way.webp" alt="Case 02 Official vs TELA vs Xihe" width="100%" /></a>
</p>

- **Xihe `212.8s`** vs TELA `332.4s` (**`1.56×` más rápido / `-36%`**), texto `BROTHERS` preciso y audio broadcast **`-1.0 dBTP` sin clipping** · [▶ MP4 1080p con audio](https://github.com/ft54482/xihe-engine/releases/download/v1.9.16-showcase/case02_trap_mv_3way_official_tela_xihe.mp4)

<details>
<summary>🔍 Ver cuadrícula de fotogramas clave de 4 vías (Official / TELA / Xihe-Max / Xihe)</summary>
<p align="center"><img src="../../assets/demos/case02_trap_mv_4way_keyframes.jpg" alt="Case 02 4-Way Keyframes" width="100%" /></p>
</details>

### Caso 03 · Intercambio de Magos en Escena (`6.6s · I2VA · 1344×768`)

<p align="center">
  <a href="https://v.nat6.net/?lang=en#showcase"><img src="../../assets/demos/case03_magicians_3way.webp" alt="Case 03 Official vs TELA vs Xihe" width="100%" /></a>
</p>

- **Xihe `110.4s`** vs TELA `178.4s` (**`1.62×` más rápido / `-38%`**), varitas continuas en el humo y ganador en evaluación a ciegas · [▶ MP4 1080p con audio](https://github.com/ft54482/xihe-engine/releases/download/v1.9.16-showcase/case03_magicians_3way_official_tela_xihe.mp4)

<details>
<summary>🔍 Ver cuadrícula de fotogramas clave de 4 vías (Official / TELA / Xihe-Max / Xihe)</summary>
<p align="center"><img src="../../assets/demos/case03_magicians_4way_keyframes.jpg" alt="Case 03 4-Way Keyframes" width="100%" /></p>
</details>

---

## 📊 Gráficos de rendimiento verificado (RTX 5090 y sistema)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/charts/xihe-speed-overview-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/charts/xihe-speed-overview-light.svg" />
    <img src="../../assets/charts/xihe-speed-overview-light.svg" alt="Xihe vs Xihe-Max vs TELA End-to-End Speed Benchmark" width="100%" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/charts/xihe-systems-impact-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/charts/xihe-systems-impact-light.svg" />
    <img src="../../assets/charts/xihe-systems-impact-light.svg" alt="Xihe Bare-Metal Systems Economics" width="100%" />
  </picture>
</p>

---

## Diferencia fundamental: reconstrucción bare-metal de pila completa de Xihe frente a las pilas de optimización convencionales

La mayoría de las soluciones de optimización de video con IA del mercado siguen siendo **parches superficiales sobre Python + PyTorch / frameworks de nodos de código abierto**: scripts de cuantización genéricos, LoRAs de muestreo rápido o capas de posprocesado y efectos. Como no tocan el sustrato de ejecución, siguen sufriendo **arranques en frío lentos, hinchazón masiva de la RAM del host, dependencia de GPU empresariales y degradación de calidad bajo compresión**.

**Xihe sigue una ruta de sistemas radicalmente distinta: reescribe toda la pila desde las E/S de almacenamiento y las arenas de memoria hasta las bibliotecas nativas de kernels GPU, con verificación capa por capa frente a referencias de alta precisión:**

| Dimensión | Optimizaciones superficiales convencionales (scripts de cuantización / LoRAs rápidos / envoltorios de framework) | Reconstrucción bare-metal de pila completa de Xihe |
|---|---|---|
| **Profundidad arquitectónica** | Complementos superficiales sobre Python / PyTorch / frameworks de grafos de código abierto (compresión genérica, aceleraciones LoRA, capas de efectos) | **302,000+ líneas de C++20/CUDA de desarrollo propio** (con biblioteca nativa de kernels GPU totalmente reescrita y tubería de superresolución), eliminando por completo Python y frameworks ML de terceros |
| **Arranque elástico y gasto en espera** | Arranques en frío de 90s–180s+ con paradas de compilación JIT en ejecución; las plataformas no se atreven a apagar en horas valle | **Arranque en frío de `~20 s` (`4.5×` más rápido) + cero JIT + arranque en frío coordinado con caché de páginas multi-GPU**, con atención inmediata en segundos y **apagado elástico agresivo** |
| **Hardware y suelo de RAM del host** | Atado a servidores empresariales de gran memoria (`25–32 GB` de RAM del host/GPU) y tarjetas de centro de datos de 80–96 GB escasas | **RAM del host reducida `95%–97%` (`~1.2 GB`)**; una sola GPU de 32 GB ejecuta audio-video conjunto de 15s y salida 2K alta resolución en `~93 s` con estabilidad, descendiendo hacia **4090/4080/3090/4060/3060** |
| **Fidelidad y consistencia** | Los atajos con LoRA y la compresión tosca distorsionan las distribuciones nativas del modelo (piel plastificada, movimiento roto, deriva audio-video) | **Paridad numérica capa por capa + 86 falsificaciones en silicio real + puerta de calidad con veto de 4 capas** + compatibilidad con medios sin pérdida en múltiples formatos (C2PA/MPF/WebP), determinismo 100% entre nodos |
| **Techo del modelo de negocio To B** | Curvas de coste idénticas fuerzan guerras de precios con márgenes finos | Habilita **personalización comercial To B**, **matrices de precios API multinivel** y una **red global de suministro elástico con GPU ociosas** |

---

## 1. Por qué el motor de inferencia define la economía unitaria del video con IA

En los últimos dos años, la mayoría de las plataformas de API de video con IA y los flujos de generación internos de las empresas han caído en la misma trampa de rentabilidad — **«modelos potentes, pero cuentas de cómputo que no cuadran»**:

1. **Arranques en frío lentos que obligan a «mantener GPUs encendidas»**: las pilas tradicionales de Python / PyTorch / grafos de nodos tardan 90–180+ segundos en arrancar y sufren picos de compilación JIT en tiempo de ejecución. Las plataformas se ven obligadas a mantener las GPU encendidas en horas de poca demanda solo para proteger la latencia.
2. **La hinchazón de la memoria host encarece los servidores**: la carga convencional de modelos mantiene 25–32+ GB de RAM residente en el host por GPU, lo que obliga a adquirir servidores empresariales de alta memoria.
3. **El muro de 80–96 GB de VRAM fija un único nivel de precios caro**: la generación conjunta de audio y video de larga duración y alta resolución ha dependido históricamente de GPUs de centro de datos escasas y costosas, dejando a los proveedores de API sin capacidad para crear precios escalonados para usuarios sensibles al coste.
4. **La trampa de «velocidad frente a calidad»**: los atajos agresivos o la destilación ingenua inflan las métricas de velocidad a costa de texturas borrosas, movimiento roto y audio desincronizado, lo que provoca la pérdida de tráfico de pago.

**Xihe elimina los cuatro cuellos de botella estructurales y transforma la inferencia de video con IA de un centro de costes pesado y siempre encendido en un motor de negocio elástico, de alto margen y escalable por niveles de hardware.**

---

## 2. Avances comerciales e innovación en el modelo de negocio

```mermaid
flowchart LR
    subgraph OLD["Modelo económico tradicional de inferencia Python / PyTorch"]
        O1["Arranque en frío 90s~180s+<br/>Picos de compilación JIT"] --> O2["Sin apagado seguro · Consumo en espera<br/>Coste de cómputo continuo en horas valle"]
        O3["Memoria host alta + GPU de 80~96GB<br/>Barrera muy alta de compra/alquiler"] --> O4["Único nivel de API caro<br/>No cubre clientes sensibles al precio"]
    end

    subgraph XIHE["Nuevo modelo económico con el motor nativo Xihe"]
        X1["Arranque en frío ~20s (4.5×)<br/>Cero JIT · Atención en segundos"] --> X2["Apagado elástico agresivo<br/>Cierre sin coste en horas valle/muertas"]
        X3["Memoria host -95%~-97% (~1.2GB)<br/>Audio y video de 15s en una sola GPU de 32GB<br/>Hoja de ruta: 4090/3090/4080/4060"] --> X4["Matriz de precios API por niveles<br/>VIP de precisión + niveles populares de alta concurrencia"]
    end

    O2 -.->|"Reduce drásticamente el coste ocioso"| X2
    O4 -.->|"Abre espacio de precios y ganancias en todos los niveles"| X4
```

### 1. Arranque en frío ultrarrápido y programación elástica
- **4.5× más rápido en arranque en frío elástico**: el calentamiento del modelo multimodal completo sobre almacenamiento distribuido en la nube baja de **~90 s a ~20 s**, con **cero compilación JIT en tiempo de ejecución** y disponibilidad inmediata para atender pedidos a plena velocidad.
- **Diseñado para plataformas de cómputo elástico y Serverless GPU**: para las empresas que operan sobre pools de cómputo elástico, Xihe convierte el escalado bajo demanda y la incorporación de GPUs en segundos bajo alta concurrencia en una práctica de producción real, recortando drásticamente el coste de la capacidad de reserva ociosa.

### 2. Apagado elástico agresivo: rentabilidad incluso con pocos pedidos
- **Llevar el coste ocioso prácticamente a cero**: gracias a un arranque rápido y a una recuperación fiable, las **políticas de apagado elástico pueden ser mucho más agresivas que con las arquitecturas tradicionales**. Cuando baja la densidad de pedidos, en las horas valle nocturnas o en la cola larga de los fines de semana, se puede drenar con seguridad y apagar por completo; cuando llega un nuevo pedido, se levanta en segundos.
- **Impulsar equipos internos y estudios pequeños y medianos**: las líneas de negocio internas y los equipos pequeños de publicidad, audiovisual o comercio electrónico ya no necesitan mantener costosos nodos de GPU encendidos 7×24 horas; logran de verdad **«encendido en segundos cuando se usa y apagado sin coste cuando está ocioso»**.

### 3. Caída drástica de las barreras de hardware y despliegue escalonado: nuevos productos de precio API y modelos de rentabilidad
- **Romper la dependencia del «servidor de gran memoria»**: la memoria residente del host por GPU baja de **25–32 GB a ~1.0–1.2 GB (reducción del 95%–97%)**, lo que permite densidades altas de nodos multi-GPU en servidores ligeros y reduce de forma notable el BOM del equipo y el coste de alquiler de servidores en la nube.
- **Matriz de despliegue por niveles con requisitos de VRAM cada vez menores**:
  - **Esquema en producción estable hoy**: nodo insignia **RTX PRO 6000 (96 GB)** con todo el recorrido residente en VRAM + nodo principal elástico **RTX 5090 (32 GB)** que ejecuta con estabilidad generación conjunta de audio y video de 15 segundos en alta resolución sobre una sola GPU.
  - **Hoja de ruta futura**: seguiremos lanzando formatos de despliegue específicos para hardware de menor VRAM, desde **RTX 4090 (24 GB)** hasta **RTX 3090 / RTX 4080 / RTX 4060 / RTX 3060**.
- **Desbloquear nuevos productos API y modelos de rentabilidad**: los proveedores de API ya no quedan atrapados en una única línea de coste elevada y pueden crear productos de precio tridimensionales en torno a **nivel de hardware × canal de calidad/velocidad**:
  - **Canal insignia de alto ticket**: inferencia de precisión completa y pasos completos sin concesiones, para clientes empresariales de primer nivel con tolerancia cero a fallos de calidad, detalle o coherencia;
  - **Canal acelerado elástico de alta concurrencia**: enrutamiento dinámico por pedido en la misma GPU y con los mismos pesos, sin aumento de VRAM y con **~30% menos de tiempo**, elevando el margen unitario del tráfico habitual;
  - **Línea popular de baja VRAM**: para la enorme cola larga sensible al precio y escenarios de prueba frecuente, abre nuevos mercados incrementales y flujo de caja con una barrera de hardware muy baja.

### 4. Red global de cómputo elástico con GPUs ociosas y hoja de ruta del ecosistema «Xihe Personal Desktop Edition»
- **Convocatoria abierta para conectar GPUs ociosas en todo el mundo (cualquier tamaño de VRAM)**: si dispone de capacidad de GPU ociosa —ya sean nodos sobrantes de centro de datos, estaciones de trabajo de estudio o incluso una tarjeta de consumo de baja VRAM—, **puede solicitar la conexión de sus GPUs a nuestra futura red global de cómputo elástico para monetizar capacidad ociosa**.
  - Esas **GPUs de baja VRAM también pueden integrarse en el marco de servicios completo de MiniMax H3** para prestar servicios de generación de forma coordinada. Aunque en **nivel de precio y velocidad de generación** quedarán claramente diferenciadas frente a las tarjetas insignia, permiten **maximizar el aprovechamiento de los recursos de GPU existentes en todo el mundo** y construir un nuevo ecosistema de cómputo compartido y beneficios mutuos.
- **Próximo producto estratégico de consumo · Xihe Personal Desktop Edition**:
  - Una aplicación de escritorio de inferencia con **instalación en un clic y configuración cero** para creadores individuales, entusiastas y equipos pequeños;
  - Permite poner fácilmente a trabajar el hardware doméstico y personal del cliente (por ejemplo, **RTX 4060 / RTX 4080 / RTX 3060 / RTX 3090 / RTX 4090 / RTX 5090**), ya sea para crear en local con privacidad y eficiencia o para conectarse con un clic a la red global de cómputo elástico cuando esté ocioso, cerrando así el ciclo completo **plataforma elástica B2B → red global de GPU ociosas → despliegue de escritorio C-end en un clic**.

---

## 3. Resultados de rendimiento verificados en hardware real

> Todas las cifras siguientes se midieron de extremo a extremo en silicio real NVIDIA Blackwell de producción, con verificación de determinismo byte a byte entre nodos y una puerta de calidad audiovisual comercial de cuatro capas. No hay poda de laboratorio ni extrapolaciones sintéticas. La metodología completa está en [Informe de benchmarks y sistema de verificación](../BENCHMARKS.md).

| Métrica comercial / de ingeniería | Base tradicional / pila PyTorch | Xihe · GPU de consumo de 32 GB (RTX 5090) | Xihe · GPU de estación de trabajo de 96 GB (RTX PRO 6000) | Valor neto del avance |
|---|---:|---:|---:|---|
| **Arranque en frío en almacenamiento en la nube distribuido** | `~90 s` | **`~20 s`** | Carga de tarjeta local **`2.05×`** más rápida | **Despertar ultrarrápido `4.5×`**, habilita apagado elástico agresivo |
| **Memoria física residente del host (`VmRSS`)** | `25–32 GB` | **`~1.2 GB`** (**`−95.2%`**) | **`~0.97 GB`** (**`−97.0%`**) | Adiós a la dependencia de servidores de gran memoria |
| **Generación conjunta audio-video 15 s 768P con múltiples referencias (precisión completa)** | `~1,962 s` (denso inicial) / `~670 s` (PyTorch) | **Se ejecuta estable en 32 GB sin OOM** (`460 s` de generación núcleo) | **`493.7 s`** extremo a extremo completo (`8 min 13 s`) | **`4.26×`** frente a la base inicial · **`1.36×`** frente a PyTorch |
| **Generación conjunta audio-video 5 s 480P (canal insignia de precisión completa)** | `~48 s` (inicial) | **`37–41 s`** (sin saltos de pasos) | **`31.4 s`** (todo el recorrido residente en VRAM) | **Reproducción determinista 100%** entre centros de datos |
| **Generación conjunta audio-video 5 s 480P (canal acelerado elástico de alta concurrencia)** | `~39–42 s` (pasos completos) | **`~28 s`** (**`27%–31%` más rápido**) | Aislamiento en tiempo real por pedido (VIP siempre en precisión completa) | **Cero VRAM adicional · cero pesos extra** |
| **Etapa de superresolución de píxeles 2K en 5 s (nuevo avance `v1.9.18`)** | `~60.85 s` (expansión explícita tradicional) | **`9.5–11.3 s`** (trabajo 2K de 5s **`~93 s`**, pico **`23.75 GB`**) | Actualización gradual según hoja de ruta | **`5.47×` de aceleración en SR** (ahorra `~50 s` por trabajo · `64.04 dB` sin artefactos de rejilla) |
| **Salida 5 s 768P / 2K de alta resolución (precisión completa)** | OOM frecuente en 32 GB | Todas las resoluciones dentro de `≤ 26.8 GB` | **`~86 s` (768P)** · **`~155 s` (2K)** | Entrega comercial fiable de alta fidelidad |
| **Rendimiento medido de operadores nativos Blackwell SM120** | `~233 TF/s` (BF16 convencional) | Capa lineal **`739.5 TOP/s` (`88.2%`)** · atención dispersa **`533.8 TOP/s` (a pleno TDP de `575 W`)** | **`~609 TOP/s`** | **Cero desbordamiento de registros · cero PTX JIT en tiempo de ejecución · rumbo al límite físico del silicio** |

---

## 4. Arquitectura profunda y seis avances desde los primeros principios (a prueba de secretos comerciales)

> **Para arquitectos de sistemas y líderes de infraestructura**: para proteger la propiedad intelectual central y la ventaja competitiva de nuestros socios comerciales, esta sección presenta únicamente el **análisis de cuellos de botella físicos, los principios matemáticos de primer orden y las ideas de arquitectura de sistemas** que impulsan el salto generacional de Xihe, sin exponer los kernels CUDA internos, las recetas de cuantización, los parámetros de planificación ni el diseño binario.

```mermaid
flowchart TB
    subgraph CORE["Motor nativo Xihe · Seis pilares de primeros principios (302K+ LOC C++20/CUDA puro)"]
        P1["1. Arena determinista bare-metal<br/>Cero framework · Cero PTX JIT · Cero fragmentación"]
        P2["2. Low-Bit con remodelado de distribución + líneas rojas de precisión<br/>Equilibrio ortogonal · Aislamiento de rutas sensibles · Banda lateral de alta precisión desacoplada"]
        P3["3. Kernel disperso espacio-temporal guiado por Roofline<br/>Pipeline en chip · Cero desbordamiento de registros · ~600 TOP/s"]
        P4["4. Motor bimodal consciente de la trayectoria<br/>Pesos únicos sin aumento de VRAM · Aislamiento VIP por solicitud"]
        P5["5. Arranque en frío directo adaptado al almacenamiento<br/>Carga directa paralela + recuperación inmediata de RAM del host"]
        P6["6. Jerarquía de memoria desacoplada por niveles<br/>96GB residente → 32GB en pipeline → 24/16/12GB en hoja de ruta"]
    end

    subgraph BIZ["Tres volantes comerciales compuestos"]
        B1["Arranque en frío 4.5× más rápido (~20s) + apagado elástico agresivo<br/>Gasto de GPU ociosa casi nulo"]
        B2["RAM del host −95% a −97% (~1.2GB)<br/>Elimina los costosos servidores de gran memoria"]
        B3["Precios API por niveles + red global de GPU ociosas<br/>VIP insignia · Volumen elástico de alto margen · Escritorio en un clic"]
    end

    P1 & P5 --> B1
    P1 & P5 & P6 --> B2
    P2 & P3 & P4 & P6 --> B3
```

### 1. Ejecución determinista bare-metal: eliminar de raíz los burbujes del grafo dinámico, los picos JIT y el OOM por fragmentación
- **El punto de dolor oculto del sector**: en una tubería multimodal de clase 33B (codificador multimodal → backbone de difusión conjunta → decodificador de video causal 3D → decodificador de audio → escalado), los grafos dinámicos típicos de Python/PyTorch sufren tres impuestos de eficiencia difíciles de erradicar: burbujes de lanzamiento en el host por operaciones de grano fino, fragmentación de la caché genérica causada por huellas heterogéneas por etapa («OOM con 4–6 GB libres»), y paradas imprevisibles de compilación JIT en tiempo de ejecución al arrancar nodos serverless.
- **Solución desde los primeros principios**: Xihe se aparta por completo de Python y de los frameworks de deep learning externos desde la primera línea, construyendo un bucle de ejecución bare-metal de un solo proceso en C++20 / CUDA puro:
  - **Concesión determinista de VRAM estáticamente acotada (Deterministic Arena Admission)**: antes de que la solicitud entre al cálculo, se contabiliza estáticamente el pico de VRAM de toda la cadena según la resolución y la duración de fotogramas, con reutilización por particiones que erradica el OOM por fragmentación desde la estructura de datos;
  - **Cero PTX JIT en tiempo de ejecución y cero desbordamiento de pila**: todos los operadores centrales se precompilan a código máquina nativo para la microarquitectura GPU objetivo, eliminando las irregularidades de compilación al instante en arranques elásticos y el desbordamiento incontrolable de registros.
- **Resultado probado**: en una GPU de consumo de 32 GB el pico de VRAM se mantiene estable en **`≤ 26.8 GB`** y cubre la generación audio-video de 15 segundos a plena resolución; en una tarjeta de estación de trabajo de 96 GB se activa automáticamente la residencia completa de las 5 etapas, reduciendo el tráfico PCIe host↔GPU por solicitud a cientos de KB.

### 2. Remodelado de la distribución de activaciones y «líneas rojas de precisión heterogénea»: la física y las matemáticas contra la maldición de la baja precisión
- **El punto de dolor oculto del sector**: la cuantización de baja precisión agresiva suele fracasar en modelos de difusión multimodales: aparecen superficies «plásticas», se derrumba el detalle de alta frecuencia e incluso surgen saturaciones y distorsiones metálicas en la pista de audio nativa. Y en el ajuste fino de pesos para acelerar pocos pasos, muchos equipos fusionan estáticamente adaptadores de pocos pasos en el backbone de baja precisión, con una pérdida inexplicable de detalle.
- **Causa física y matemática**:
  1. En las redes conjuntas de alto dimensionalidad visión-texto-audio existen **canales de activación con colas pesadas y curtosis extrema (Heavy-Tailed Outlier Kurtosis)**; cuantizar directamente hace que unos pocos valores extremos estiren toda la rejilla de cuantización y devoren los bits efectivos del resto de canales;
  2. **El factor de amplificación del error entre modalidades difiere en varios órdenes de magnitud**: las formas de onda de audio continuas son extremadamente sensibles al ruido de base de cuantización durante la decodificación temporal y no pueden usar el mismo estándar de precisión que las capas lineales visuales de alta redundancia;
  3. **La trampa de la relación señal-ruido en el ajuste fino de pocos pasos**: cuando la norma efectiva del delta de ajuste es mucho menor que el paso de cuantización estática de baja precisión, la fusión estática offline hace que la dirección de actualización aprendida quede sistemáticamente ahogada por el ruido de cuantización.
- **Solución desde los primeros principios**: antes de entrar en el cálculo con Tensor Cores de baja precisión, **transformadas ortogonales matemáticas remodelan la distribución de energía de activación** para aplanar los valores extremos por canal y maximizar la entropía efectiva. Al mismo tiempo se establecen **líneas rojas de protección de precisión heterogénea** infranqueables en toda la cadena (los subsistemas sensibles como la reconstrucción auditiva quedan estrictamente aislados en alta precisión) y, en la hoja de ruta de pocos pasos, se mantiene la **banda lateral de alta fidelidad y bajo rango desacoplada del backbone de baja precisión y ejecutada en paralelo**, bloqueando de raíz la contaminación por ruido de cuantización.

### 3. Kernel disperso espacio-temporal diseñado a contrapelo del Roofline de Blackwell: contra la ilusión de los «FLOPs en papel»
- **El punto de dolor oculto del sector**: las secuencias conjuntas audio-video de 15 segundos en alta resolución alcanzan decenas de miles a cientos de miles de tokens, donde la atención densa cuadrática bloquea el rendimiento; sin embargo, muchos métodos dispersos académicos o de código abierto solo reducen los FLOPs teóricos y al pasar a una GPU real corren *más lentos* por accesos a memoria irregulares, barreras de sincronización extra entre bloques y desbordamiento de registros locales.
- **Causa física**: el techo real del silicio moderno lo determinan conjuntamente el **ancho de banda de la SRAM en chip, la permanencia en el banco de registros y el solapamiento entre acceso asíncrono a memoria y cómputo en Tensor Cores**, no el número teórico de multiplicaciones-acumulaciones.
- **Solución desde los primeros principios**: esculpido a partir del límite físico del **Roofline de NVIDIA Blackwell**, el kernel nativo CUDA de atención dispersa de Xihe aprovecha la correlación local espacio-temporal 3D del video para construir topologías de bloques dispersos alineadas con el hardware, solapando cuantización, reutilización estadística por bloques y prefetch asíncrono en un único pipeline en chip, con **cero desbordamiento de pila en registros locales (`0 local spill`)** como requisito estricto en cada kernel de producción.
- **Resultado probado**: el kernel nativo de atención dispersa sostiene **`~600 TOP/s`** de rendimiento efectivo medido en silicio real (**`>2.5×`** frente a BF16 convencional), impulsando una mejora de **`4.26×`** en el tiempo de generación central de cargas de 15 segundos con múltiples referencias frente a la base inicial.

### 4. Motor elástico bimodal por solicitud consciente de la trayectoria: «VIP de alto ticket» y «alto volumen de alto margen» en una sola GPU y un solo juego de pesos
- **El punto de dolor oculto del sector**: las plataformas API quedan atrapadas entre dos extremos. Todo con alta precisión y pasos completos deja márgenes demasiado finos en el tráfico normal; todo con saltos agresivos de pasos falla con frecuencia en manos complejas, interacciones físicas finas o clientes VIP exigentes. Mantener dos conjuntos de modelos o dos flotas independientes duplica VRAM y almacenamiento y fragmenta la planificación.
- **Causa física**: la curvatura de las trayectorias de ODE de eliminación de ruido / flow matching no se distribuye uniformemente en el tiempo: los primeros pasos de definición semántica y los giros de movimiento de alta frecuencia tienen curvatura muy pronunciada y no pueden omitirse, mientras los tramos medios y finales evolucionan con una continuidad dinámica altamente predecible.
- **Solución desde los primeros principios**: bajo **un mismo proceso, una única copia residente de pesos, cero VRAM adicional y cero almacenamiento adicional**, Xihe construye una **arquitectura de planificación bimodal con aislamiento estricto por solicitud**: la línea insignia VIP queda fijada incondicionalmente al 100% del camino exacto de pasos completos (garantizando 0 deriva byte a byte incluso con tráfico intercalado) mientras el tráfico estándar de alta concurrencia activa dinámicamente la reutilización adaptativa consciente de la trayectoria y un retroceso automático ante escenas complejas.
- **Resultado probado**: **`27%–31%` más rápido** en cargas estándar elásticas sin reentrenamiento y sin VRAM ni almacenamiento extra, permitiendo que la misma GPU sirva simultáneamente pedidos comerciales de dos grados de precio.

### 5. Arranque en frío directo adaptado a la topología de almacenamiento + recuperación inmediata de RAM del host: la «última milla» del apagado elástico agresivo en Serverless
- **El punto de dolor oculto del sector**: cargar modelos de decenas de GB en nodos elásticos de nube mediante E/S de memoria mapeada tradicional del sistema operativo provoca bloqueos de fallos de página monohilo con arranques en frío de 90+ segundos, y además mantiene el archivo completo del modelo en la memoria física del host (hinchazón de 25–32 GB por GPU), haciendo económicamente inviable el «arranque bajo demanda y apagado en horas muertas».
- **Causa física**: los sistemas de archivos distribuidos en la nube y los dispositivos de bloque locales de contenedores tienen perfiles de concurrencia opuestos: los primeros requieren lecturas directas secuenciales de bloques grandes con concurrencia controlada para saturar el ancho de banda agregado, mientras los segundos caen en cuellos de botella con flujos directos masivamente concurrentes. Además, tras subir los pesos a la GPU, la caché de páginas físicas retenida en el host no aporta ningún valor a la inferencia posterior.
- **Solución desde los primeros principios**: **cargador paralelo directo de pesos adaptado a la topología de almacenamiento** y **recuperación inmediata de memoria del host tras la subida**, ambos desarrollados internamente. Selecciona automáticamente la mejor estrategia de carga directa o de cooperación con caché caliente según el medio subyacente y la topología de una o varias GPU, mantiene un techo bajo y acotado de búfer en el host y devuelve la memoria física del host en cuanto los pesos aterrizan en la VRAM.
- **Resultado probado**: el arranque en frío completo desde almacenamiento en la nube distribuido cae de **`~90 s` a `~20 s` (`4.5×` más rápido)**, el almacenamiento de bloques por contenedor de una tarjeta se acelera **`2.05×`** y la RAM residente del host baja de **`25–32 GB` a `~1.0–1.2 GB` (`−95%` ~ `−97%`)**, permitiendo que las plataformas comerciales se atrevan de verdad con el apagado elástico agresivo y dejen de pagar servidores de gran memoria y GPU ociosas.

### 6. Arquitectura de jerarquía de VRAM desacoplada y multinivel: base para «tarjetas de consumo de baja VRAM + red global de GPU ociosas + Xihe Personal Desktop Edition»
- **El punto de dolor oculto del sector**: la mayoría de las optimizaciones de inferencia de alto rendimiento solo codifican lógica estática residente para tarjetas de centro de datos de 80 GB; al pasar a tarjetas de consumo de 24 GB / 16 GB / 12 GB quedan totalmente inservibles, dejando fuera de la oferta comercial de video grandes volúmenes de GPU ya existentes.
- **Solución desde los primeros principios**: Xihe desacopla desde la abstracción superior **la planificación de cómputo, la política de residencia de pesos, la zona de trabajo de activaciones por solicitud y la transmisión por etapas en streaming** en un motor de jerarquía de VRAM dinámicamente orquestable según el nivel de hardware:
  - **Tarjeta de estación de trabajo de 96 GB**: residencia completa de toda la cadena en VRAM, rendimiento insignia de latencia extremadamente baja;
  - **Tarjeta de consumo principal de 32 GB (RTX 5090)**: copia cero por etapas + doble búfer asíncrono en streaming, ejecutando de forma estable la generación conjunta audio-video de 15 segundos a plena resolución;
  - **Hoja de ruta de descenso gradual (RTX 4090 → 4080 / 3090 / 4060 / 3060)**: sobre el mismo motor nativo se siguen puliendo la residencia jerárquica y la planificación de streaming para baja VRAM, habilitando tanto bandas de precios populares multinivel para las API como la futura **red global de cómputo elástico con GPU ociosas** y el **Xihe Personal Desktop Edition de un clic**.

> **¿Por qué esta capacidad no se puede clonar fácilmente?**
> La verdadera ventaja defensiva nunca reside en un truco aislado: nace del acoplamiento estrecho de las seis capas de optimización transversal (E/S de almacenamiento × RAM del host × asignación determinista de VRAM × Low-Bit con remodelado de distribución × kernel nativo Roofline de Blackwell × enrutamiento bimodal por trayectoria) bajo **302,000+ líneas de código C++20/CUDA puro**, una densidad de pruebas **`1.04 : 1`** y **86 experimentos de falsificación en silicio real**, formando un bucle cerrado de ingeniería.

---

## 5. Verificación masiva, optimización comparativa capa por capa y puerta de calidad comercial de cuatro capas

Creemos firmemente que **una velocidad que no supera la inspección visual de un cliente comercial no tiene ningún valor comercial**. Detrás de cada salto de rendimiento hay un sistema de verificación de ingeniería extremadamente riguroso:

- **302,000+ líneas de código C++20 / CUDA de desarrollo propio**, de las cuales más de **154,000 líneas** son pruebas automatizadas y verificación de regresión (**relación pruebas/código de hasta `1.04 : 1`**).
- **Comparación numérica capa por capa + biblioteca de 86 refutaciones empíricas en hardware real**: cada sustitución de operador se valida capa por capa frente a tensores de referencia de alta precisión para comprobar el límite de error; el equipo ha refutado sistemáticamente en silicio real **86** propuestas aparentemente atractivas que dañaban la calidad o resultaban una optimización negativa, y las ha archivado de forma permanente para no llevar atajos de baja calidad a producción (incluida la delimitación en hardware real de la pared de potencia SM120 de `575 W` y las barreras de precisión de baja profundidad sin entrenamiento), avanzando en paralelo hacia la siguiente generación de **precalentamiento espectral de rejilla gruesa multiescala (paso único `4.61×`, cero VRAM adicional, 790 fotogramas con revisión ciega completa)** y la línea de destilación conjunta.
- **Puerta de calidad comercial de cuatro capas con veto absoluto**:
  1. **Inspección objetiva multidimensional**: intercepta automáticamente artefactos periódicos en frecuencia, saltos temporales, degradación del fotograma final, zonas ciegas de ruido y anomalías de sonoridad o clipping de audio;
  2. **Revisión ciega multimodal de audio y video**: el video original completo y la pista de audio nativa se introducen sincronizados, con comprobación auditiva ciega sin prompt + evaluación A/B aleatoria y sellada, para evitar distorsiones de seguimiento de prompt y desajustes sonido-imagen;
  3. **Recorte a píxel nativo e inspección visual a velocidad real**: comparación de fotogramas de acción clave a 1:1 o con ampliación múltiple, sin autoengañarse con miniaturas de baja tasa de fotogramas;
  4. **Seguridad de hardware a nivel de silicio y auditoría de doble puerta**: cero accesos fuera de límites de memoria, cero condiciones de carrera de datos, cero desbordamiento de registros, reproducción determinista byte a byte entre nodos + revisión de código adversarial independiente de doble puerta.

---

## 6. Licencias comerciales, red de GPU ociosas y contacto

- **Sitio web oficial (9hao Orange / OrangePro · 9号橙子)**: 👉 **[https://v.nat6.net](https://v.nat6.net)**
- **Email directo de negocio y alianzas**: 👉 **[yuxiang.han@gmail.com](mailto:yuxiang.han@gmail.com)**
- **Guía detallada de cooperación comercial**: 👉 **[Ver la Guía de licencias comerciales, integración de API y red global de GPU ociosas](../COMMERCIAL.md)**

Le invitamos a contactar con nosotros si su organización encaja en alguno de estos perfiles:
- **Agregadores comerciales de API / proveedores cloud de modelos**: integración a nivel de motor, conexión de cómputo de alta concurrencia y creación conjunta de productos API de video con IA de precios escalonados en varios niveles;
- **Plataformas de cómputo elástico / Serverless GPU**: incorporación de la base de inferencia nativa con arranque ultrarrápido + apagado elástico agresivo para elevar la utilización de GPU y el margen unitario;
- **Titulares globales de GPUs ociosas / centros de datos y estudios (cualquier tamaño de VRAM)**: solicitud de conexión a nuestra futura **red global de cómputo elástico (incluida la participación por niveles en el marco de servicios completo de MiniMax H3)** para monetizar capacidad ociosa;
- **Equipos de I+D empresariales y usuarios de acceso anticipado a la futura Xihe Personal Desktop Edition**: despliegue privado, consultoría para aprovechar con un clic hardware doméstico o de oficina 4060/4080/3060/3090/4090/5090.

> Escríbanos directamente a **[yuxiang.han@gmail.com](mailto:yuxiang.han@gmail.com)**, visite **[https://v.nat6.net](https://v.nat6.net)** o abra un **[GitHub Issue](https://github.com/ft54482/xihe-engine/issues/new/choose)** en este repositorio con su necesidad de colaboración e información de GPU/plataforma; nuestro equipo de ingeniería y negocio responderá lo antes posible.

---

<p align="center">
  <strong>Xihe (羲和) — Drive the Sun. Weave Light &amp; Time.</strong><br/>
  Powered by <a href="https://v.nat6.net">9hao Orange / OrangePro (9号橙子) · v.nat6.net</a> · Contact: <a href="mailto:yuxiang.han@gmail.com">yuxiang.han@gmail.com</a>
</p>
