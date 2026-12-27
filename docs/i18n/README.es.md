<p align="center">
  <img src="../../assets/xihe-banner.png" alt="Xihe — Motor de inferencia audiovisual nativo C++20/CUDA en bare-metal | 9hao Orange / OrangePro" width="100%" />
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
  <a href="https://v.nat6.net"><img src="https://img.shields.io/badge/Official%20Site-v.nat6.net-FF6B00?style=for-the-badge" alt="Sitio oficial de 9hao Orange / OrangePro (9号橙子) v.nat6.net" /></a>
  <a href="mailto:yuxiang.han@gmail.com"><img src="https://img.shields.io/badge/Business%20%26%20GPU%20Network-yuxiang.han%40gmail.com-10B981?style=for-the-badge" alt="Contacto comercial y red de GPU yuxiang.han@gmail.com" /></a>
  <a href="../BENCHMARKS.md"><img src="https://img.shields.io/badge/Cold%20Start-4.5%C3%97%20Faster%20(~20s)-2563EB?style=for-the-badge" alt="Arranque en frío 4.5× más rápido (~20 s)" /></a>
  <a href="../BENCHMARKS.md"><img src="https://img.shields.io/badge/Host%20RAM--95%25%20to%20-97%25-7C3AED?style=for-the-badge" alt="Memoria host reducida entre 95% y 97%" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Engine-Pure%20C%2B%2B20%20%2F%20CUDA-00599C?style=flat-square&logo=cplusplus" alt="C++20 / CUDA puro" />
  <img src="https://img.shields.io/badge/Runtime-Zero%20Python%20%7C%20Zero%20PyTorch%20%7C%20Zero%20JIT-111827?style=flat-square" alt="Cero Python, cero PyTorch, cero JIT" />
  <img src="https://img.shields.io/badge/Codebase-265K%2B%20LOC%20%7C%20Test%20Ratio%201.06%3A1-4F46E5?style=flat-square" alt="265K+ líneas de código y ratio de pruebas 1.06:1" />
  <img src="https://img.shields.io/badge/Hardware-PRO%206000%20%7C%205090%20%E2%86%92%204090%2F4080%2F3090%2F4060%2F3060%20%2B%20Desktop-76B900?style=flat-square&logo=nvidia" alt="Hoja de ruta de hardware y edición de escritorio" />
</p>

---

> **Xihe (羲和)** es un **motor de inferencia de difusión multimodal nativo de audio y video, en C++20 / CUDA puro**, desarrollado desde cero por **[9hao Orange / OrangePro (9号橙子)](https://v.nat6.net)**.
>
> **Este repositorio es una vitrina pública de capacidades técnicas y valor comercial (el código fuente del núcleo no se publica).** Nuestro objetivo es mostrar a **plataformas de GPU elástica, proveedores de API de IA, equipos de ingeniería empresariales y estudios creativos** de todo el mundo cómo un avance generacional en ingeniería de sistemas de bajo nivel redefine por completo el **modelo de economía unitaria, el modelo de negocio y la nueva curva de rentabilidad** de la inferencia de video con IA.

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
| **Salida 5 s 768P / 2K de alta resolución (precisión completa)** | OOM frecuente en 32 GB | Todas las resoluciones dentro de `≤ 26.8 GB` | **`~86 s` (768P)** · **`~155 s` (2K)** | Entrega comercial fiable de alta fidelidad |
| **Rendimiento medido del operador nativo de atención dispersa** | `~233 TF/s` (BF16 convencional) | **`~600 TOP/s`** | **`~609 TOP/s`** | **Cero desbordamiento de registros · cero PTX JIT en tiempo de ejecución** |

---

## 4. Filosofía de diseño y avances desde los primeros principios (resumen de arquitectura)

> Para proteger la propiedad intelectual central y la ventaja competitiva de nuestros socios comerciales, este repositorio solo publica ideas de diseño de alto nivel y metodología de sistemas, sin revelar código fuente de operadores concretos, recetas de cuantización, umbrales de programación ni detalles de distribución de pesos.

1. **Pila de ejecución bare-metal totalmente libre de frameworks**
   - Se descartan el intérprete de Python, los frameworks tensoriales genéricos y la sobrecarga de grafos dinámicos; se construye en C++20 / CUDA puro un bucle nativo de un solo proceso que abarca desde la codificación multimodal y la difusión conjunta hasta la decodificación causal 3D y el empaquetado de audio y video. Todos los operadores centrales se precompilan a código máquina nativo de la arquitectura objetivo, eliminando las fluctuaciones de JIT en arranque en frío y la fragmentación incontrolable de VRAM.
2. **Rediseño de distribuciones para Tensor Cores de bajo bit y aislamiento de precisión en rutas sensibles**
   - Partiendo de los primeros principios de la distribución de activaciones y el rango dinámico numérico, los bloques de cálculo altamente redundantes se reconstruyen en bajo bit de forma amigable para el hardware, mientras que los subsistemas altamente sensibles que determinan la fidelidad auditiva y la restauración de detalles reciben un aislamiento estricto de alta precisión. Así se maneja con estabilidad inferencia multimodal de secuencias largas de nivel 33B dentro de 32 GB de VRAM, sin sacrificar calidad visual ni sonora a cambio de cifras atractivas.
3. **Cómputo disperso espacio-temporal consciente de la estructura y orquestación del ciclo de vida de la VRAM entre etapas**
   - Se explota la correlación local espacio-temporal propia de las secuencias de video largas y se combina con memoria en chip nativa y orquestación de flujos de datos para reducir al máximo la presión de acceso a memoria de la atención. Además, según el nivel de VRAM se alterna automáticamente entre dos modos —«residencia total en VRAM» y «flujo zero-copy por etapas»—, aprovechando al máximo el rendimiento de la GPU insignia de 96 GB y protegiendo la expansión a hardware de 32 GB o menos.
4. **Enrutamiento elástico bimodal por solicitud consciente de la trayectoria**
   - Sin reentrenamiento forzado que rompa la distribución original, un único motor y los mismos pesos permiten separar con coste de conmutación cero el canal de precisión completa y el canal acelerado a nivel de solicitud. Los pedidos VIP de alto valor quedan siempre fijados a la línea base exacta, mientras que el tráfico habitual de alta concurrencia libera un **~30%** adicional de capacidad de procesamiento.
5. **Carga directa y adelgazamiento de memoria para almacenamiento en la nube y cómputo elástico**
   - Se evitan el bloqueo de fallos de página monohilo y la retención de memoria física del mapeo de memoria tradicional en sistemas de archivos de red en la nube. Mediante carga directa paralela con ancho de banda controlable y liberación inmediata de la memoria del host tras subir los pesos a la GPU, se resuelven a la vez los dos males endémicos de Serverless: «arranque en frío lento» y «memoria del host desbordada».

---

## 5. Verificación masiva, optimización comparativa capa por capa y puerta de calidad comercial de cuatro capas

Creemos firmemente que **una velocidad que no supera la inspección visual de un cliente comercial no tiene ningún valor comercial**. Detrás de cada salto de rendimiento hay un sistema de verificación de ingeniería extremadamente riguroso:

- **265,000+ líneas de código C++20 / CUDA de desarrollo propio**, de las cuales más de **137,000 líneas** son pruebas automatizadas y verificación de regresión (**relación pruebas/código de hasta `1.06 : 1`**).
- **Comparación numérica capa por capa + biblioteca de más de 70 refutaciones empíricas en hardware real**: cada sustitución de operador se valida capa por capa frente a tensores de referencia de alta precisión para comprobar el límite de error; el equipo ha refutado sistemáticamente en silicio real más de **70** propuestas aparentemente atractivas que dañaban la calidad o resultaban una optimización negativa, y las ha archivado de forma permanente para no llevar atajos de baja calidad a producción.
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

> Escríbanos directamente a **[yuxiang.han@gmail.com](mailto:yuxiang.han@gmail.com)**, visite **[https://v.nat6.net](https://v.nat6.net)** o abra un **[GitHub Issue](../../issues)** en este repositorio con su necesidad de colaboración e información de GPU/plataforma; nuestro equipo de ingeniería y negocio responderá lo antes posible.

---

<p align="center">
  <strong>Xihe (羲和) — Drive the Sun. Weave Light &amp; Time.</strong><br/>
  Powered by <a href="https://v.nat6.net">9hao Orange / OrangePro (9号橙子) · v.nat6.net</a> · Contact: <a href="mailto:yuxiang.han@gmail.com">yuxiang.han@gmail.com</a>
</p>
