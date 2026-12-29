<p align="center">
  <img src="../../assets/xihe-banner.jpg" alt="Xihe — Bare-Metal-Inferenz-Engine für Audio und Video in reinem C++20/CUDA | 9hao Orange / OrangePro" width="100%" />
</p>

<p align="center">
  <a href="../../README.md">简体中文</a> ·
  <a href="./README.en.md">English</a> ·
  <a href="./README.zh-TW.md">繁體中文</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a> ·
  <a href="./README.es.md">Español</a> ·
  <strong>Deutsch</strong> ·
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

> **Xihe (羲和)** — benannt nach dem solaren Wagenlenker aus dem *Shan Hai Jing* (*Klassiker der Berge und Meere*), der Licht und Zeit regiert (*Drive the Sun. Weave Light & Time.*) — ist eine von **[9hao Orange / OrangePro (9号橙子)](https://v.nat6.net)** mit strenger schichtweiser Parität von Grund auf neu geschriebene **bare-metal C++20 / CUDA native multimodale Audio-Video-Inferenz-Engine**.
>
> **Was Xihe sofort von jedem Framework-Wrapper unterscheidet**:
> - **302,000+ Zeilen selbst entwickelter C++20 / CUDA** — darunter **154,000+ Zeilen automatisierte Tests sowie schichtweise Paritätsprüfungen** (Test-zu-Quellcode-Verhältnis `1.04 : 1`, **86 real auf Silizium falsifizierte Ansätze** archiviert) — mit **null Python, null PyTorch, null Open-Source-ML-Frameworks und null Laufzeit-JIT**;
> - **Neuester `v1.9.18`-Durchbruch bei 2K-Superauflösung (bereits vollständig in Produktion)**: Die native 2K-Pixel-Superauflösungs-Pipeline erreicht durch implizite Tensor-Core-Beschleunigung **`5.47×` Beschleunigung (`~60.85 s → 9.5–11.3 s`, `~50 s` Ersparnis pro 2K-Auftrag)**; eine einzelne 32-GB-RTX-5090 schließt einen kompletten 5s-2K-End-to-End-Render in nur **`~93 s`** ab (`64.04 dB / 100% ≤ 1 LSB`, null 2K-Gitterartefakte, Spitzen-VRAM nur `23.75 GB` mit `6 GB` Reserve);
> - **Systemweite Durchbrüche**: **4.5× schnellerer elastischer Kaltstart (`~90 s → ~20 s`)**, **Host-RAM um `95%–97%` reduziert (bis auf `~1.2 GB`)** und **drastisch gesenkte Hardware-Hürden** (15s 768p Audio-Video-Generierung auf einer einzelnen 32-GB-Consumer-GPU, mit Ausbau zu RTX 4090 / 4080 / 3090 / 4060 / 3060) — was **aggressives elastisches Abschalten** und **mehrstufige API-Profitabilität** ermöglicht;
> - **Marktausrichtung (To B tiefe Kommerzialisierung + C-End-/Entwickler-API)**: primär für **To-B-Engine-Lizenzierung, Integration in elastische Plattformen und maßgeschneiderte Unternehmensanpassungen** ausgelegt, während **Entwickler und Endnutzer** über **[9hao Orange (v.nat6.net)](https://v.nat6.net)** hochwertige APIs sowie das künftige Ein-Klick-Desktop-Ökosystem erhalten (*öffentliche Leistungsschau — der Kernquellcode ist proprietär und wird hier nicht veröffentlicht*).

---

## 🎬 Synchronisierte 3-Wege-Videovergleiche (Einzelne RTX 5090)

> Alle Beispiele liefen End-to-End auf **derselben NVIDIA RTX 5090 (32 GB, `sm_120`)** mit identischen offiziellen Referenzen, `1344×768`, `seed=42` und Prompts. Links: MiniMax H3 Official (2K) · Mitte: TELA CLI · Rechts: **Xihe Native C++20 / CUDA Engine**.
>
> 🔊 **[Interaktiver 3-Wege-Audio-Blindvergleich & Xihe-Max auf v.nat6.net](https://v.nat6.net/?lang=en#showcase)** · 📥 **[1080p-MP4s mit Originalton (`v1.9.16-showcase`)](https://github.com/ft54482/xihe-engine/releases/tag/v1.9.16-showcase)**

### Fall 01 · Game-UI Loadout & Run (`15.1s · Ref2VA · 1344×768`)

<p align="center">
  <a href="https://v.nat6.net/?lang=en#showcase"><img src="../../assets/demos/case01_game_ui_3way.webp" alt="Case 01 Official vs TELA vs Xihe" width="100%" /></a>
</p>

- **Xihe `337.2s`** vs. TELA `505.6s` (**`1.50×` schneller / `-33 %`, 168.4 s gespart**), scharfes `CONFIRM CONFIG` & Partikel-Dissolve, `-14.7 LUFS` sauberer Ton · [▶ 1080p MP4 mit Audio](https://github.com/ft54482/xihe-engine/releases/download/v1.9.16-showcase/case01_game_ui_3way_official_tela_xihe.mp4)

<details>
<summary>🔍 4-Wege-Keyframe-Vergleich öffnen (Official / TELA / Xihe-Max / Xihe)</summary>
<p align="center"><img src="../../assets/demos/case01_game_ui_4way_keyframes.jpg" alt="Case 01 4-Way Keyframes" width="100%" /></p>
</details>

### Fall 02 · Underground Trap Detective MV (`10.1s · Ref2VA · 1344×768`)

<p align="center">
  <a href="https://v.nat6.net/?lang=en#showcase"><img src="../../assets/demos/case02_trap_mv_3way.webp" alt="Case 02 Official vs TELA vs Xihe" width="100%" /></a>
</p>

- **Xihe `212.8s`** vs. TELA `332.4s` (**`1.56×` schneller / `-36 %`**), fehlerfreie `BROTHERS`-Typografie, Broadcast-Audio **`-1.0 dBTP` ohne Clipping** · [▶ 1080p MP4 mit Audio](https://github.com/ft54482/xihe-engine/releases/download/v1.9.16-showcase/case02_trap_mv_3way_official_tela_xihe.mp4)

<details>
<summary>🔍 4-Wege-Keyframe-Vergleich öffnen (Official / TELA / Xihe-Max / Xihe)</summary>
<p align="center"><img src="../../assets/demos/case02_trap_mv_4way_keyframes.jpg" alt="Case 02 4-Way Keyframes" width="100%" /></p>
</details>

### Fall 03 · Bühnentausch zweier Magier (`6.6s · I2VA · 1344×768`)

<p align="center">
  <a href="https://v.nat6.net/?lang=en#showcase"><img src="../../assets/demos/case03_magicians_3way.webp" alt="Case 03 Official vs TELA vs Xihe" width="100%" /></a>
</p>

- **Xihe `110.4s`** vs. TELA `178.4s` (**`1.62×` schneller / `-38 %`**), durchgehende Zauberstäbe im Rauch & Sieger im Blindtest · [▶ 1080p MP4 mit Audio](https://github.com/ft54482/xihe-engine/releases/download/v1.9.16-showcase/case03_magicians_3way_official_tela_xihe.mp4)

<details>
<summary>🔍 4-Wege-Keyframe-Vergleich öffnen (Official / TELA / Xihe-Max / Xihe)</summary>
<p align="center"><img src="../../assets/demos/case03_magicians_4way_keyframes.jpg" alt="Case 03 4-Way Keyframes" width="100%" /></p>
</details>

---

## 📊 Verifizierte Benchmark-Grafiken (RTX 5090 & Systemmetriken)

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

## Grundlegender Unterschied: Xihes Bare-Metal-Neuaufbau der gesamten Engine vs. marktübliche Optimierungs-Stacks

Die meisten AI-Video-Optimierungslösungen am Markt bleiben **Oberflächen-Patches auf Python + PyTorch / Open-Source-Node-Frameworks** — seien es Standard-Quantisierungsskripte, Fast-Sampling-LoRAs oder Nachbearbeitungs- und Effekt-Overlays. Da sie das zugrunde liegende Ausführungssubstrat nicht anfassen, leiden sie weiterhin unter **langsamen Kaltstarts, massiver Host-RAM-Aufblähung, Abhängigkeit von Enterprise-GPUs und Qualitätsverlust durch Kompression**.

**Xihe geht einen grundlegend anderen Systemweg: Der gesamte Stack wird von Storage-I/O und Speicherarenen bis zu nativen GPU-Kernel-Bibliotheken neu geschrieben und schichtweise gegen hochpräzise Referenzen verifiziert:**

| Dimension | Marktübliche Oberflächen-Optimierungen (Quant-Skripte / Fast-LoRAs / Framework-Wrapper) | Xihes Bare-Metal-Neuaufbau der gesamten Engine |
|---|---|---|
| **Architektur-Tiefe** | Oberflächen-Plugins auf Python / PyTorch / Open-Source-Graph-Frameworks (Standard-Kompression, LoRA-Beschleunigungen, Effekt-Overlays) | **302,000+ Zeilen selbst entwickelter C++20/CUDA** (mit vollständig neu geschriebener nativer GPU-Kernel-Bibliothek und Superauflösungs-Pipeline), Python und Drittanbieter-ML-Frameworks vollständig eliminiert |
| **Elastischer Start und Leerlaufkosten** | 90s–180s+ Kaltstarts plus Laufzeit-JIT-Kompilierungsstaus; Plattformen wagen in Schwachlastzeiten kein Abschalten | **`~20 s` Kaltstart (`4.5×` schneller) + null JIT + koordinierter Mehr-GPU-Page-Cache-Kaltstart**, sofortige Bereitschaft im Sekundentakt und **aggressives elastisches Abschalten** |
| **Hardware- und Host-RAM-Untergrenze** | Gebunden an High-RAM-Enterprise-Server (`25–32 GB` Host-RAM/GPU) und knappe Datacenter-Karten mit 80–96 GB | **Host-RAM um `95%–97%` reduziert (`~1.2 GB`)**; eine einzelne 32-GB-GPU stabil für 15s Audio-Video-Generierung und `~93 s` 2K-Hochauflösung, mit Ausbau zu **4090/4080/3090/4060/3060** |
| **Treue und Konsistenz** | LoRA-Abkürzungen und grobe Kompression verzerren die nativen Modellverteilungen (Wachs-Effekt, gebrochene Bewegung, A/V-Drift) | **Schichtweise numerische Parität + 86 echte Silizium-Falsifikationen + 4-stufige Qualitätsschleuse mit Vetorecht** + verlustfreie Mehrformat-Medienkompatibilität (C2PA/MPF/WebP), 100% knotenübergreifende Determinismus |
| **To-B-Geschäftsmodell-Decke** | Identische Kostenkurven erzwingen Preiskämpfe mit dünnen Margen | Ermöglicht **To-B-Kommerzialisierung**, **mehrstufige API-Preismatrizen** und ein **globales elastisches Angebotsnetzwerk für Leerlauf-GPUs** |

---

## 1. Warum die Inferenz-Engine die Profitabilitätsobergrenze des KI-Videogeschäfts bestimmt

Viele KI-Video-API-Plattformen und interne Generierungs-Pipelines stehen seit zwei Jahren vor demselben Rentabilitätsdilemma — **„starke Modelle, aber die Rechenkosten gehen nicht auf“**:

1. **Langsame Kaltstarts erzwingen „Leerlauf-GPUs“**: Traditionelle Python-/PyTorch-/Knotengraph-Inferenz-Stacks benötigen 90–180+ Sekunden zum Hochfahren und leiden unter JIT-Kompilierungsausschlägen zur Laufzeit. Plattformen wagen nicht, GPUs in lastarmen Zeiten abzuschalten, nur um die Latenz zu schützen.
2. **Aufgeblähter Host-Speicher treibt die Serverkosten**: Konventionelles Laden großer Modelle belegt 25–32+ GB residentes Host-RAM pro GPU und erzwingt teure Enterprise-Server mit hoher Speicherausstattung.
3. **Die 80–96-GB-VRAM-Mauer sperrt das Produktpreisband auf eine einzige teure Stufe**: Langformige, hochauflösende Audio-Video-Generierung war bislang an seltene, teure Datacenter-GPUs gebunden; API-Anbieter konnten keine mehrstufigen Preismodelle für preissensible Kunden aufbauen.
4. **Die „Geschwindigkeit gegen Qualität“-Falle**: Aggressive Abkürzungen oder naive Destillation blähen Geschwindigkeitswerte auf Kosten von unscharfen Texturen, gebrochener Bewegung und driftendem Audio auf — bezahlter Traffic wandert ab.

**Xihe beseitigt alle vier strukturellen Engpässe und verwandelt KI-Videoinferenz von einem kapitalintensiven, permanent laufenden Kostenblock in eine hochmargige, elastische und nach Hardware-Stufen skalierbare Business-Engine.**

---

## 2. Kommerzielle Durchbrüche und neue Geschäftsmodell-Innovation

```mermaid
flowchart LR
    subgraph OLD["Traditionelles Python-/PyTorch-Inferenz-Geschäftsmodell"]
        O1["Kaltstart 90s~180s+<br/>JIT-Kompilierungsausschläge"] --> O2["Kein Herunterfahren · Dauerleerlauf<br/>Laufende Rechenkosten in Schwachlastzeiten"]
        O3["Hoher Speicherbedarf + 80~96GB Top-GPUs<br/>Sehr hohe Hürde bei Kauf/Miete"] --> O4["Einzige teure API-Stufe<br/>Preissensible Kunden unerreichbar"]
    end

    subgraph XIHE["Neues Geschäftsmodell mit der nativen Xihe-Engine"]
        X1["~20s ultraschneller Kaltstart (4.5×)<br/>Kein JIT · Sekundenschnelle Auftragsannahme"] --> X2["Aggressives elastisches Abschalten<br/>In Schwachlastzeiten schnell auf null Kosten"]
        X3["Host-Speicher -95%~-97% (~1.2GB)<br/>15s Audio-Video auf einer 32GB-GPU<br/>Roadmap: 4090/3090/4080/4060"] --> X4["Mehrstufige API-Preismatrix<br/>VIP-Flagship-Präzision + hochskalierbare Massenstufen"]
    end

    O2 -.->|"Leerlaufkosten pro Recheneinheit drastisch gesenkt"| X2
    O4 -.->|"Preis- und Erlöspotenziale über alle Stufen geöffnet"| X4
```

### 1. Ultraschneller Kaltstart und elastische Skalierung
- **4.5× schnellerer elastischer Kaltstart**: Die Aufwärmzeit des vollständigen multimodalen Modells über verteilten Cloud-Speicher sinkt von **~90 s auf ~20 s**; ohne Laufzeitkompilierung und Framework-Initialisierungsschwankungen ist das System nach dem Aufwachen sofort mit voller Geschwindigkeit aufnahmefähig.
- **Wie gemacht für elastische Compute- und Serverless-GPU-Plattformen**: Für Unternehmen, die elastische Rechenressourcen als Inferenzbasis nutzen, macht Xihe „kapazitätsgesteuertes Hochskalieren und sekundenschnelles GPU-Nachlegen unter hoher Last“ zum echten Produktionsstandard und senkt die Leerlaufkosten für Warmreserven drastisch.

### 2. Aggressives elastisches Abschalten: profitabel selbst bei geringer Auftragslage
- **Leerlaufkosten nahe null drücken**: Gerade weil der Kaltstart schnell und die Rückkehr stabil ist, lassen sich **elastische Abschaltstrategien deutlich aggressiver als in traditionellen Architekturen gestalten**. Bei geringer Auftragsdichte, in nächtlichen Schwachlastfenstern oder am Wochenend-Longtail kann sicher entleert und vollständig abgeschaltet werden; trifft ein neuer Auftrag ein, startet das System in Sekunden.
- **Interne Teams und kleine bis mittlere Studios stärken**: Interne Geschäftslinien sowie kleine Teams aus Werbung, Film, TV und E-Commerce müssen keine teuren dauerhaft laufenden GPU-Knoten 7×24 Stunden betreiben, sondern erreichen wirklich **„Sekundenschnell starten bei Bedarf, abschalten ohne Kosten im Leerlauf“**.

### 3. Drastisch sinkende Hardware-Hürden und mehrstufiger Rollout: neue API-Preismodelle und Erlösquellen
- **Die Abhängigkeit vom „Großspeicher-Server“ brechen**: Der residente Host-Speicher pro GPU sinkt von **25–32 GB auf ~1.0–1.2 GB (Rückgang um 95%–97%)**; ohne hochspeicherbestückte Hosts lassen sich viele GPUs dicht packen, was die System-BOM und die Mietkosten von Cloud-Hosts deutlich senkt.
- **Vollständige Deployment-Matrix mit weiter sinkenden VRAM-Anforderungen**:
  - **Heute stabil in Produktion**: **RTX PRO 6000 (96 GB)** als durchgängig im VRAM residenter Flagship-Knoten + **RTX 5090 (32 GB)** als elastischer Hauptknoten, der 15 Sekunden hochauflösende Audio-Video-Generierung auf einer einzigen GPU stabil ausführt.
  - **Künftige Roadmap**: Wir werden weitere spezialisierte Deployment-Varianten für Hardware mit geringerem VRAM von **RTX 4090 (24 GB)** bis zu **RTX 3090 / RTX 4080 / RTX 4060 / RTX 3060** vorstellen.
- **Neue API-Produkte und Erlösmodelle freischalten**: API-Anbieter sind nicht länger an eine einzige teure Kostenlinie gebunden, sondern können entlang **Hardware-Stufe × Qualitäts-/Geschwindigkeits-Lane** dreidimensionale Preisprodukte schaffen:
  - **Flagship-Lane mit hohem Ticket**: Kompromisslose Vollpräzisions-Inferenz mit vollen Schritten für führende Geschäftskunden, die null Toleranz bei Bildqualität, Details und Konsistenz haben;
  - **Hochparallele elastische Beschleunigungs-Lane**: Auftragsbezogenes dynamisches Routing auf derselben GPU und mit denselben Gewichten — null VRAM-Aufschlag, **~30% weniger Zeit**, höhere Stückmarge im Regelbetrieb;
  - **Kostengünstige VRAM-Lane für den Massenmarkt**: Für die große preissensible Longtail-Nachfrage und häufiges Iterieren öffnet eine extrem niedrige Hardware-Hürde neue Wachstumsmärkte und Cashflows.

### 4. Globales elastisches Compute-Netzwerk mit Leerlauf-GPUs & Roadmap für die künftige „Xihe Personal Desktop Edition“
- **Offener Aufruf für weltweit ungenutzte GPUs (jede VRAM-Größe)**: Wenn Sie ungenutzte GPU-Ressourcen haben — ob überschüssige Datacenter-Knoten, Studio-Workstations oder eine einzelne Consumer-Karte mit wenig VRAM —, **können Sie sich für den Anschluss an unser künftiges globales elastisches Compute-Netzwerk bewerben, um Leerlaufkapazität zu monetarisieren**.
  - Auch **GPUs mit wenig VRAM lassen sich in den übergreifenden Service-Rahmen von MiniMax H3 integrieren** und gemeinsam Generierungsdienste liefern. Zwar bilden sie bei **Preisstufe und Generierungsgeschwindigkeit** eine klare Stufe gegenüber den Top-Flagship-GPUs, doch sie **maximieren die Nutzung der weltweit vorhandenen Leerlauf-GPU-Ressourcen** und schaffen ein neues Ökosystem für geteilte Rechenleistung und Mehrwert für alle.
- **Nächstes strategisches Consumer-Produkt · Xihe Personal Desktop Edition**:
  - Eine **Desktop-Inferenzanwendung mit Ein-Klick-Installation und null Umgebungskonfiguration** für Einzelkreative, Power-User und kleine Teams;
  - Sie macht private Heim- und Personalserver (z. B. gängige **RTX 4060 / RTX 4080 / RTX 3060 / RTX 3090 / RTX 4090 / RTX 5090**) mühelos nutzbar — lokal und privat für effizientes Arbeiten oder im Leerlauf per Klick als Teil des globalen elastischen Compute-Netzwerks. Damit schließt sich der durchgängige Kreislauf **elastische B2B-Plattform → globales Leerlauf-GPU-Netzwerk → Ein-Klick-Desktop-Deployment für Endkunden**.

---

## 3. Auf realer Hardware verifizierte Kernleistungsdaten

> Alle Zahlen wurden Ende-zu-Ende auf realem NVIDIA-Blackwell-Produktionssilizium unter bytegenauer Determinismusprüfung über Knoten hinweg und einer vierteiligen kommerziellen Audio-Video-Qualitätsschleuse gemessen — ohne Labor-Pruning oder synthetische Extrapolation. Die vollständige Methodik finden Sie im [Benchmark- und Verifikationsbericht](../BENCHMARKS.md).

| Geschäftliche / technische Kennzahl | Traditionelle Baseline / PyTorch-Stack | Xihe · 32-GB-Consumer-GPU (RTX 5090) | Xihe · 96-GB-Workstation-GPU (RTX PRO 6000) | Netto-Wert des Durchbruchs |
|---|---:|---:|---:|---|
| **Kaltstart über verteilten Cloud-Speicher** | `~90 s` | **`~20 s`** | Ladebeschleunigung Einzelkarte **`2.05×`** | **`4.5×` schnelles Aufwachen**, ermöglicht aggressives elastisches Abschalten |
| **Residenter physischer Host-Speicher (`VmRSS`)** | `25–32 GB` | **`~1.2 GB`** (**`−95.2%`**) | **`~0.97 GB`** (**`−97.0%`**) | Ende der Abhängigkeit von Großspeicher-Servern |
| **15 s 768P Multi-Referenz-Audio-Video-Generierung (Vollpräzision)** | `~1,962 s` (frühe dichte Version) / `~670 s` (PyTorch) | **32 GB Single-GPU stabil ohne OOM** (`460 s` Kern-Generierung) | **`493.7 s`** Ende-zu-Ende gesamt (`8 min 13 s`) | **`4.26×`** gegenüber früher Baseline · **`1.36×`** gegenüber PyTorch |
| **5 s 480P Audio-Video-Generierung (Flagship-Vollpräzisions-Lane)** | `~48 s` (früh) | **`37–41 s`** (volle Schritte, kein Überspringen) | **`31.4 s`** (alle Stufen im VRAM resident) | **100% deterministische Reproduktion** über Rechenzentren hinweg |
| **5 s 480P Audio-Video-Generierung (hochparallele elastische Beschleunigungs-Lane)** | `~39–42 s` (volle Schritte) | **`~28 s`** (**`27%–31%` schneller**) | Auftragsbezogene Echtzeit-Isolation (VIP stets Vollpräzision) | **Kein zusätzliches VRAM · keine zusätzlichen Gewichte** |
| **5 s 2K-Pixel-Superauflösungs-Stufe (neuer `v1.9.18`-Durchbruch)** | `~60.85 s` (traditionelle explizite Expansion) | **`9.5–11.3 s`** (5s-2K-Gesamtjob **`~93 s`**, Spitze **`23.75 GB`**) | Rollierende Roadmap-Aktualisierung | **`5.47×` SR-Beschleunigung** (`~50 s` Ersparnis pro Job · `64.04 dB` ohne Gitterartefakte) |
| **5 s 768P / 2K Hochauflösung (Vollpräzision)** | Auf 32 GB häufig OOM | Alle Auflösungen innerhalb `≤ 26.8 GB` | **`~86 s` (768P)** · **`~155 s` (2K)** | Verlässliche kommerzielle SLA-Lieferung |
| **Gemessene Rechenleistung nativer Blackwell-SM120-Operatoren** | `~233 TF/s` (BF16) | Linearschicht **`739.5 TOP/s` (`88.2%`)** · Sparse Attention **`533.8 TOP/s` (bei vollem `575 W` TDP)** | **`~609 TOP/s`** | **Kein Register-Spill · kein PTX-JIT zur Laufzeit · nahe am physikalischen Siliziumlimit** |

---

## 4. Tiefgehende Architektur und sechs Durchbrüche aus ersten Prinzipien (Trade-Secret-sicher)

> **Für Systemarchitekten und Infrastruktur-Verantwortliche**: Zum Schutz des Kern-IP und der Wettbewerbsvorteile unserer Geschäftspartner beschreibt dieser Abschnitt ausschließlich die **physikalische Bottleneck-Analyse, mathematischen First-Principles und Systemarchitektur-Ideen**, die den Generationensprung von Xihe tragen — ohne interne CUDA-Kernels, Quantisierungsrezepte, Scheduling-Parameter oder Binärlayouts offenzulegen.

```mermaid
flowchart TB
    subgraph CORE["Xihe Native Engine · Sechs First-Principles-Säulen (302K+ LOC reines C++20/CUDA)"]
        P1["1. Bare-Metal Deterministische Arena<br/>Kein Framework · Kein PTX JIT · Keine Fragmentierung"]
        P2["2. Outlier-Reshaping Low-Bit + Präzisions-Redlines<br/>Orthogonales Balancing · Schutz sensibler Pfade · Entkoppeltes Sideband"]
        P3["3. Roofline-getriebene räumlich-zeitliche Sparsity<br/>On-Chip-Pipeline · Kein Register-Spill · ~600 TOP/s"]
        P4["4. Trajektorienbewusste Dual-Mode-Engine<br/>Einzelne Gewichte ohne VRAM-Aufschlag · VIP-Isolation pro Anfrage"]
        P5["5. Speicherbewusster direkter Kaltstart<br/>Parallele Direktladung + sofortige Host-RAM-Rückgewinnung"]
        P6["6. Entkoppelte Multi-Tier-VRAM-Hierarchie<br/>96GB resident → 32GB pipelined → 24/16/12GB Roadmap"]
    end

    subgraph BIZ["Drei kumulierte kommerzielle Flywheels"]
        B1["4.5× schnellerer Kaltstart (~20s) + aggressives elastisches Abschalten<br/>Nahezu null Leerlauf-GPU-Kosten"]
        B2["Host-RAM −95% bis −97% (~1.2GB)<br/>Eliminiert teure High-RAM-Server"]
        B3["Mehrstufige API-Preise + globales Leerlauf-GPU-Netzwerk<br/>VIP-Flagship · Elastisches Volumen mit hoher Marge · Ein-Klick-Desktop"]
    end

    P1 & P5 --> B1
    P1 & P5 & P6 --> B2
    P2 & P3 & P4 & P6 --> B3
```

### 1. Deterministische Bare-Metal-Ausführung: Graph-Bubbles, JIT-Kaltstartzucken und Fragmentierungs-OOM in einem Schritt beseitigen
- **Der versteckte Branchenschmerz**: In einer multimodalen Pipeline der 33B-Klasse (multimodale Kodierung → gemeinsamer Diffusions-Backbone → 3D-kausale Videodekodierung → Audiodekodierung → Upscaling) leiden typische Python/PyTorch-Dynamic-Graph-Runtimes unter drei schwer zu behebenden Effizienzsteuern: Host-Launch-Bubbles durch feingranulare Operationen, Allokator-Fragmentierung durch heterogene Stage-Footprints („4–6 GB frei, aber trotzdem OOM“) sowie unvorhersehbare Laufzeit-JIT-Kompilierstopps auf frisch gestarteten Serverless-Knoten.
- **Lösung aus ersten Prinzipien**: Xihe verlässt Python und externe Deep-Learning-Frameworks ab der ersten Codezeile vollständig und baut mit reinem C++20 / CUDA eine Single-Process-Bare-Metal-Ausführungsschleife:
  - **Statisch begrenzte deterministische VRAM-Leases (Deterministic Arena Admission)**: Bevor eine Anfrage tatsächlich in die Berechnung eintritt, wird der VRAM-Spitzenbedarf der gesamten Kette anhand von Zielauflösung und Framelänge statisch bilanziert und mit Partitionswiederverwendung geplant, was Fragmentierungs-OOM auf Datenstrukturebene ausrottet;
  - **Kein Laufzeit-PTX-JIT und kein lokaler Stack-Overflow**: Alle Kernoperatoren werden für die Ziel-GPU-Mikroarchitektur zu nativem Maschinencode vorkompiliert, was JIT-Störspitzen beim elastischen Hochfahren und unkontrollierbares Register-Spill ausschließt.
- **Belegtes Ergebnis**: Auf einer 32-GB-Consumer-GPU bleibt der VRAM-Spitzenwert stabil bei **`≤ 26.8 GB`** und deckt die 15-Sekunden-Audio-Video-Generierung in voller Auflösung ab; 96-GB-Workstation-Karten schalten automatisch auf vollständige 5-Stage-Residenz und senken den PCIe-Verkehr Host↔GPU pro Anfrage auf einige hundert KB.

### 2. Aktivierungs-Verteilungs-Reshaping und „heterogene Präzisions-Redlines“: Physik und Mathematik gegen den Low-Bit-Fluch
- **Der versteckte Branchenschmerz**: Grobe Low-Bit-Quantisierung scheitert bei multimodalen Diffusionsmodellen leicht — plastisch glatte Oberflächen, einbrechende Hochfrequenzdetails und hörbares Clipping oder metallische Verzerrungen in der nativen Audiospur. Beim Fine-Tuning für Low-Step-Beschleunigung wiederum werden Low-Step-Adapter oft statisch in den Low-Bit-Backbone gemerged, wobei Bilddetails aus unerklärlichen Gründen massiv verloren gehen.
- **Physikalische und mathematische Ursachen**:
  1. In hochdimensionalen gemeinsamen Vision-Text-Audio-Netzen existieren ausgeprägte **schwereschwänzige Ausreißer-Aktivierungskanäle (Heavy-Tailed Outlier Kurtosis)**; direkte Quantisierung lässt wenige extreme Amplituden das gesamte Quantisierungsraster aufspannen und entzieht allen übrigen Kanälen effektive Bits;
  2. **Die Fehlerverstärkungsfaktoren zwischen Modalitäten unterscheiden sich um Größenordnungen**: kontinuierliche Audiowellenformen reagieren bei der Zeitbereichsdekodierung äußerst empfindlich auf Quantisierungs-Grundrauschen und dürfen nicht denselben Präzisionsstandard wie hochredundante visuelle Linearschichten erhalten;
  3. **Die Signal-Rausch-Falle beim Low-Step-Fine-Tuning**: Liegt die effektive Gewichtsnorm des Fine-Tuning-Deltas deutlich unter der statischen Low-Bit-Quantisierungsschrittweite, lässt Offline-Static-Fusion die gelernte Update-Richtung systematisch im Quantisierungsrauschen versinken.
- **Lösung aus ersten Prinzipien**: Vor dem Eintritt in die Low-Bit-Tensor-Core-Berechnung **formen mathematische orthogonale Transformationen die Aktivierungsenergieverteilung um**, glätten extreme Kanal-Ausreißer und maximieren die effektive Informationentropie. Gleichzeitig werden auf der gesamten Kette unüberwindbare **heterogene Präzisionsschutz-Redlines** errichtet (hochsensible Teilsysteme wie die akustische Rekonstruktion bleiben strikt hochpräzise isoliert), und die Low-Step-Roadmap hält **hochgenaue Low-Rank-Sidebands getrennt vom Low-Bit-Backbone und parallel betrieben**, um Quantisierungsrauschen an der Wurzel zu blockieren.

### 3. Vom Blackwell-Roofline rückwärts entworfene räumlich-zeitliche Sparsity-Kernels: gegen die „Papier-FLOPs-Illusion“
- **Der versteckte Branchenschmerz**: 15-Sekunden-Hochauflösungs-Audio-Video-Sequenzen erreichen Zehntausende bis Hunderttausende Tokens, bei denen quadratische dichte Attention den Durchsatz blockiert. Viele akademische oder Open-Source-Sparsity-Verfahren reduzieren jedoch nur theoretische FLOPs und laufen auf echter GPU durch unregelmäßige Speicherzugriffe, zusätzliche CTA-Synchronisationsbarrieren und lokales Register-Spill sogar *langsamer*.
- **Physikalische Ursache**: Die reale Leistungsgrenze modernen Siliziums wird gemeinsam durch **On-Chip-SRAM-Bandbreite, Register-File-Residenz und die Überlappung von asynchronen Speicherzugriffen mit Tensor-Core-Berechnung** bestimmt — nicht durch die theoretische Zahl an Multiplizier-Akkumulier-Operationen.
- **Lösung aus ersten Prinzipien**: Rückwärts aus dem physikalischen Limit des **NVIDIA Blackwell Roofline** heraus gearbeitet, nutzt der native CUDA-Sparsity-Attention-Kernel von Xihe die 3D-räumlich-zeitliche Lokalität von Video für hardware-aligned Block-Sparsity, überlappt Quantisierungstransformation, Block-Statistik-Wiederverwendung und asynchrones Prefetching in einer einzigen On-Chip-Pipeline und fordert von jedem Produktionskernel strikt **null lokales Register-Stack-Spill (`0 local spill`)**.
- **Belegtes Ergebnis**: Der native Sparsity-Attention-Kernel erreicht auf echtem Silizium stabil **`~600 TOP/s`** effektiven Durchsatz (**`>2.5×`** gegenüber Standard-BF16) und treibt die Kern-Generierungszeit 15-Sekunden-Multi-Referenz-Lasten gegenüber der frühen Baseline um **`4.26×`** voran.

### 4. Trajektorienbewusste Dual-Mode-Elastic-Engine pro Anfrage: „VIP mit hohem Ticket“ und „hohes Volumen mit hoher Marge“ auf einer GPU und einem Gewichtssatz
- **Der versteckte Branchenschmerz**: API-Plattformen stecken im Zwiespalt. Reine Hochpräzisions-Vollschritte lassen die Marge im Regelverkehr zu dünn; pauschale aggressive Schritt-Auslassungen scheitern häufig bei komplexen Handbewegungen, feiner physikalischer Interaktion oder anspruchsvollen VIP-Kunden. Zwei Modellreihen oder getrennte Flotten verdoppeln VRAM und Speicher und fragmentieren das Scheduling.
- **Physikalische Ursache**: Die Krümmung von Diffusions-Denoising-ODE-/Flow-Matching-Trajektorien ist über die Zeitschritte nicht gleichmäßig: Frühe semantische Festlegung und hochfrequente Bewegungswechsel tragen steile Krümmung, die nicht blind übersprungen werden darf, während mittlere und späte Abschnitte eine stark vorhersagbare dynamische Kontinuität zeigen.
- **Lösung aus ersten Prinzipien**: Unter **einem Prozess, einer einzigen residenten Gewichtskopie, null zusätzlichem VRAM und null zusätzlichem Speicher** baut Xihe ein **strikt pro Anfrage hart isoliertes Dual-Mode-Scheduling**: Die VIP-Flagship-Lane bleibt bedingungslos auf 100% exakten Vollschritt-Pfad fixiert (bytegenau 0 Drift auch bei verschränktem Verkehr), während hochparalleler Standardverkehr dynamisch trajektorienbewusste adaptive Wiederverwendung mit automatischem Guardrail-Fallback in komplexen Szenen nutzt.
- **Belegtes Ergebnis**: **`27%–31%`** schneller bei elastischen Standardlasten ohne Retraining und ohne zusätzliches VRAM oder Storage — dieselbe GPU bedient damit gleichzeitig kommerzielle Aufträge zweier Preistiers.

### 5. Speichertopologie-adaptiver direkter Kaltstart + sofortige Host-RAM-Rückgewinnung nach dem Upload: die „letzte Meile“ zum aggressiven elastischen Abschalten in Serverless
- **Der versteckte Branchenschmerz**: Mehrere Dutzend GB große Modelle auf elastischen Cloud-Knoten über klassische OS-Memory-mapped-E/A zu laden, löst Single-Thread-Pagefault-Staus mit 90-Sekunden-plus-Kaltstarts aus und hält zudem die gesamte Modelldatei dauerhaft im physischen Host-RAM (25–32 GB Aufblähung pro GPU). Damit ist „On-Demand-Start, Leerlauf-Abschaltung“ wirtschaftlich nicht tragfähig.
- **Physikalische Ursache**: Verteilte Cloud-Netzwerkdateisysteme und lokale Container-Block-Devices zeigen entgegengesetzte Parallelitätsprofile: Erstere benötigen kontrolliert parallele große sequenzielle Direktlesevorgänge zur Sättigung der aggregierten Bandbreite, Letztere drosseln unter naiv massiv-parallelen Direktströmen. Zudem haben die nach dem GPU-Upload im Host verbliebenen physischen Page-Cache-Seiten keinerlei Nutzen für die anschließende reine GPU-Inferenz.
- **Lösung aus ersten Prinzipien**: Der eigenentwickelte **speichertopologie-adaptive parallele Direkt-Gewichtslader** und die **sofortige Host-Speicherrückgewinnung nach dem Upload** wählen je nach zugrunde liegendem Medium und Single-/Multi-GPU-Topologie automatisch die optimale Direkt- oder Hot-Cache-Kooperationsstrategie, halten ein streng niedriges begrenztes Host-Pufferlimit ein und geben physischen Host-RAM zurück, sobald die Gewichte im VRAM gelandet sind.
- **Belegtes Ergebnis**: Der vollständige Kaltstart über verteilten Cloud-Speicher fällt von **`~90 s` auf `~20 s` (`4.5×` schneller)**, Container-Block-Speicher mit einer Karte wird **`2.05×`** schneller, und der residente Host-RAM sinkt von **`25–32 GB` auf `~1.0–1.2 GB` (`−95%` bis `−97%`)** — kommerzielle Plattformen können aggressives elastisches Abschalten wirklich wagen und zahlen nicht mehr für High-RAM-Hosts und Leerlauf-GPUs.

### 6. Entkoppelte Multi-Tier-VRAM-Hierarchie: Fundament für „Low-VRAM-Consumer-Karten + globales Leerlauf-GPU-Netzwerk + Xihe Personal Desktop Edition“
- **Der versteckte Branchenschmerz**: Die meisten Hochleistungs-Inferenzoptimierungen hardcodieren statische Residenzlogik für 80-GB-Datacenter-Karten und werden auf 24 GB / 16 GB / 12 GB Consumer-GPUs schlicht unbrauchbar — der enorme globale Bestand an vorhandenen GPUs kann die kommerzielle Videoinferenz-Versorgung nicht speisen.
- **Lösung aus ersten Prinzipien**: Xihe entkoppelt bereits auf oberster Abstraktionsebene **Berechnungs-Pipeline, Gewichts-Residenzstrategie, anfragebezogene Aktivierungs-Scratchflächen und stufenübergreifende Streaming-Transfers** zu einer hardwareabhängig dynamisch orchestrierbaren VRAM-Hierarchie-Engine:
  - **96-GB-Workstation-Karte**: vollständige VRAM-Residenz aller Stufen, extrem latenzarmer Flagship-Durchsatz;
  - **32-GB-Consumer-Hauptkarte (RTX 5090)**: stufenweises Zero-Copy + asynchrones Streaming mit Doppelpuffer, stabile 15-Sekunden-Audio-Video-Generierung in voller Auflösung;
  - **Stufenweise Ausbau-Roadmap (RTX 4090 → 4080 / 3090 / 4060 / 3060)**: Auf derselben nativen Engine werden Low-VRAM-Hierarchie-Residenz und Streaming-Scheduling kontinuierlich geschärft — für mehrstufige Volkspreis-Bänder der API-Plattformen und direkt als Fundament für das künftige **globale elastische Leerlauf-GPU-Netzwerk** sowie die **Ein-Klick-Xihe-Personal-Desktop-Edition**.

> **Warum lässt sich dieser technologische Vorsprung nicht einfach kopieren?**
> Echte Verteidigungsfähigkeit ruht nie auf einem isolierten Open-Source-Trick — sie entsteht aus der engen Kopplung aller sechs Cross-Stack-Optimierungsschichten (Storage-I/O × Host-RAM × deterministische VRAM-Zuteilung × Outlier-Reshaping-Low-Bit × nativer Blackwell-Roofline-Kernel × trajektorienbasiertes Dual-Mode-Routing) unter **302,000+ Zeilen reinem C++20/CUDA-Code**, einer **`1.04 : 1` Testdichte** und **86 auf echtem Silizium formal falsifizierten Experimenten** als geschlossenem Engineering-Kreislauf.

---

## 5. Umfangreiche Verifikation, schichtweise Vergleichsoptimierung und vierteilige kommerzielle Qualitätsschleuse

Wir sind überzeugt: **Geschwindigkeit, die der Sichtprüfung eines Geschäftskunden nicht standhält, hat keinen geschäftlichen Wert.** Hinter jedem Leistungssprung steht ein extrem strenges Engineering-Verifikationssystem:

- **302,000+ Zeilen selbst entwickelter C++20-/CUDA-Code**, davon mehr als **154,000 Zeilen** automatisierte Tests und Regressionsprüfungen (**Test-zu-Quellcode-Verhältnis bis zu `1.04 : 1`**).
- **Schichtweise numerische Vergleiche + Bibliothek mit 86 empirischen Falsifikationen auf realem Silizium**: Jeder Operatoraustausch wird schichtweise gegen hochpräzise Referenztensoren geprüft und die Fehlergrenze verifiziert. Insgesamt **86** scheinbar attraktive Ansätze, die die Bildqualität schädigten oder negative Optimierungen waren, wurden auf realem Silizium systematisch falsifiziert und dauerhaft dokumentiert, damit keine minderwertigen Abkürzungen in die Produktion gelangen (einschließlich der Vermessung der SM120-`575 W`-Leistungswand und der trainingsfreien Low-Bit-Präzisionsgrenzen). Parallel treiben wir die nächste Generation **spektraler mehrskaliger Grobgitter-Warmup (Einzelschritt `4.61×`, null VRAM-Zusatz, 790 Frames vollständig blindgeprüft)** sowie gemeinsame Destillations-Frontlinien voran.
- **Vierteilige kommerzielle Qualitätsschleuse mit Veto-Recht**:
  1. **Mehrdimensionale objektive Signalprüfung**: blockiert automatisch periodische Frequenzartefakte, Zeitsprünge, Abschwächung des letzten Frames, Rauschblindflächen sowie Lautheits-/Clipping-Anomalien im Audio;
  2. **Multimodale Audio-Video-Blindprüfung**: vollständiges Originalvideo und native Audiospur werden synchron eingegeben, mit promptfreier Blindabhöre + versiegelter randomisierter A/B-Bewertung, um Prompt-Treue-Verzerrungen und Ton-Bild-Versatz strikt zu verhindern;
  3. **Native-Pixel-Ausschnitt und Sichtprüfung in Originalgeschwindigkeit**: Schlüsselbewegungsframes werden 1:1 bzw. mehrfach vergrößert verglichen — keine Beruhigung mit niedrigfrequenten Thumbnails;
  4. **Silizium-Hardwaresicherheit und Dual-Gate-Audit**: null Speicherzugriffsverletzungen, null Datenwettlaufsituationen, null Register-Spill, bytegenaue deterministische Reproduktion über Knoten hinweg + unabhängige adversariale Code-Reviews mit doppelter Freigabeschleuse.

---

## 6. Kommerzielle Lizenzierung, Leerlauf-GPU-Netzwerk und Kontakt

- **Offizielle Website (9hao Orange / OrangePro · 9号橙子)**: 👉 **[https://v.nat6.net](https://v.nat6.net)**
- **Direkte Business- und Partnerschafts-E-Mail**: 👉 **[yuxiang.han@gmail.com](mailto:yuxiang.han@gmail.com)**
- **Detaillierter kommerzieller Partnerschaftsguide**: 👉 **[Lizenz-, API-Integrations- und globalen Leerlauf-GPU-Netzwerk-Guide ansehen](../COMMERCIAL.md)**

Wir freuen uns über globale Anfragen zu folgenden Partnerschaften:
- **Kommerzielle KI-API-Aggregatoren / Modell-Cloud-Anbieter**: Integration auf Engine-Ebene, Anbindung hochparalleler Rechenkapazität und gemeinsame Entwicklung mehrstufiger KI-Video-API-Produkte;
- **Elastische Computing- / Serverless-GPU-Plattformen**: Einführung der nativen Inferenzbasis mit ultraschnellem Kaltstart + aggressivem elastischem Abschalten für höhere GPU-Auslastung und höhere Stückmarge;
- **Weltweite Halter ungenutzter GPUs / Rechenzentren und Studios (jede VRAM-Größe)**: Bewerbung für den Anschluss an unser künftiges **globales elastisches Compute-Netzwerk (einschließlich abgestufter Teilnahme am Service-Rahmen von MiniMax H3)** zur Monetarisierung von Leerlaufkapazität;
- **Enterprise-Teams und Early-Access-Nutzer der künftigen Xihe Personal Desktop Edition**: Private Deployment sowie Beratung zur Ein-Klick-Nutzung von Heim-/Büro-Hardware 4060/4080/3060/3090/4090/5090.

> Schreiben Sie uns direkt an **[yuxiang.han@gmail.com](mailto:yuxiang.han@gmail.com)**, besuchen Sie **[https://v.nat6.net](https://v.nat6.net)** oder öffnen Sie ein **[GitHub Issue](https://github.com/ft54482/xihe-engine/issues/new/choose)** in diesem Repository mit Ihrem Kooperationsbedarf und Ihren GPU-/Plattformangaben — unser Engineering- und Business-Team meldet sich umgehend.

---

<p align="center">
  <strong>Xihe (羲和) — Drive the Sun. Weave Light &amp; Time.</strong><br/>
  Powered by <a href="https://v.nat6.net">9hao Orange / OrangePro (9号橙子) · v.nat6.net</a> · Contact: <a href="mailto:yuxiang.han@gmail.com">yuxiang.han@gmail.com</a>
</p>
