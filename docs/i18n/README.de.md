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
  <a href="https://v.nat6.net"><img src="https://img.shields.io/badge/Official%20Site-v.nat6.net-FF6B00?style=for-the-badge" alt="Offizielle Website von 9hao Orange / OrangePro (9号橙子) v.nat6.net" /></a>
  <a href="mailto:yuxiang.han@gmail.com"><img src="https://img.shields.io/badge/Business%20%26%20GPU%20Network-yuxiang.han%40gmail.com-10B981?style=for-the-badge" alt="Business- und GPU-Netzwerk-Kontakt yuxiang.han@gmail.com" /></a>
  <a href="../BENCHMARKS.md"><img src="https://img.shields.io/badge/Cold%20Start-4.5%C3%97%20Faster%20(~20s)-2563EB?style=for-the-badge" alt="Kaltstart 4.5× schneller (~20 s)" /></a>
  <a href="../BENCHMARKS.md"><img src="https://img.shields.io/badge/Host%20RAM--95%25%20to%20-97%25-7C3AED?style=for-the-badge" alt="Host-Arbeitsspeicher um 95% bis 97% reduziert" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Engine-Pure%20C%2B%2B20%20%2F%20CUDA-00599C?style=flat-square&logo=cplusplus" alt="Reines C++20 / CUDA" />
  <img src="https://img.shields.io/badge/Runtime-Zero%20Python%20%7C%20Zero%20PyTorch%20%7C%20Zero%20JIT-111827?style=flat-square" alt="Kein Python, kein PyTorch, kein JIT" />
  <img src="https://img.shields.io/badge/Codebase-265K%2B%20LOC%20%7C%20Test%20Ratio%201.06%3A1-4F46E5?style=flat-square" alt="265K+ Codezeilen · Testquote 1.06:1" />
  <img src="https://img.shields.io/badge/Hardware-PRO%206000%20%7C%205090%20%E2%86%92%204090%2F4080%2F3090%2F4060%2F3060%20%2B%20Desktop-76B900?style=flat-square&logo=nvidia" alt="Hardware- und Desktop-Edition-Roadmap" />
</p>

---

> **Xihe (羲和)** ist eine von **[9hao Orange / OrangePro (9号橙子)](https://v.nat6.net)** von Grund auf selbst entwickelte **native multimodale Audio-Video-Diffusions-Inferenz-Engine in reinem C++20 / CUDA**.
>
> **Dieses Repository ist eine öffentliche Präsentationsseite für technische Leistungsfähigkeit und geschäftlichen Wert (der Kernquellcode der Engine wird nicht veröffentlicht).** Wir möchten **elastischen GPU-Plattformen, kommerziellen KI-API-Anbietern, unternehmensinternen Technikteams und Kreativstudios** weltweit klar zeigen, wie ein generationeller Durchbruch im System-Engineering das **Unit-Economics-Modell, die Geschäftsform und die neue Profitabilitätskurve** der KI-Videoinferenz grundlegend neu definiert.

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
| **5 s 768P / 2K Hochauflösung (Vollpräzision)** | Auf 32 GB häufig OOM | Alle Auflösungen innerhalb `≤ 26.8 GB` | **`~86 s` (768P)** · **`~155 s` (2K)** | Verlässliche kommerzielle SLA-Lieferung |
| **Gemessene Rechenleistung des nativen Sparse-Attention-Operators** | `~233 TF/s` (BF16) | **`~600 TOP/s`** | **`~609 TOP/s`** | **Kein Register-Spill · kein PTX-JIT zur Laufzeit** |

---

## 4. Designphilosophie und Durchbrüche aus ersten Prinzipien (Architekturüberblick)

> Zum Schutz des Kern-IP und der Wettbewerbsvorteile unserer Geschäftspartner veröffentlicht dieses Repository nur übergeordnete Designprinzipien und Systemmethodik — ohne konkreten Operator-Quellcode, Quantisierungsrezepte, Scheduling-Schwellenwerte oder Details der Gewichtsverteilung offenzulegen.

1. **Vollständig frameworkfreier Bare-Metal-Ausführungsstack**
   - Python-Interpreter, generische Tensor-Frameworks und Dynamic-Graph-Overhead entfallen. In reinem C++20 / CUDA entsteht ein einziger nativer Prozess von der multimodalen Kodierung über gemeinsame Diffusion und 3D-Kausaldekodierung bis zum Audio-Video-Muxing. Alle Kernoperatoren werden auf nativen Maschinencode der Zielarchitektur vorkompiliert, was Kaltstart-JIT-Schwankungen und unkontrollierbare VRAM-Fragmentierung beseitigt.
2. **Verteilungs-Neudesign für Low-Bit-Hardware-Tensor-Cores und Präzisionsisolierung sensibler Pfade**
   - Ausgehend von den ersten Prinzipien von Aktivierungsverteilung und dynamischem Zahlenbereich werden hochredundante Rechenblöcke hardwarefreundlich in Low-Bit rekonstruiert, während hochsensible Teilsysteme, die Hörfidelität und Detailtreue bestimmen, streng hochpräzise isoliert und geschützt werden. So beherrscht die Engine multimodale Langsequenz-Inferenz der 33B-Klasse stabil in 32 GB VRAM, ohne Bild- oder Klangqualität gegen schöne Zahlen zu opfern.
3. **Struktur-bewusste räumlich-zeitliche Sparsity und Lifecycle-Orchestrierung des VRAM über Stufen hinweg**
   - Die langen Videosequenzen eigene räumlich-zeitliche Lokalkorrelation wird mit nativem On-Chip-Speicher und Datenfluss-Orchestrierung kombiniert, um den Speicherzugriffsdruck der Attention auf ein Minimum zu drücken. Je nach VRAM-Klasse schaltet die Engine automatisch zwischen zwei Modi um — „vollständige VRAM-Residenz“ und „stufenweises Zero-Copy-Pipelining“ —, um sowohl den Durchsatz der 96-GB-Flagship-Karte auszureizen als auch 32 GB und künftige Hardware mit weniger VRAM sicher zu tragen.
4. **Trajektorien-bewusstes bimodales elastisches Routing pro Anfrage**
   - Ohne erzwungenes Retraining, das die ursprüngliche Verteilung zerstört, trennt eine einzige Engine mit denselben Gewichten den Vollpräzisions- und den Beschleunigungs-Pfad pro Anfrage mit null Umschaltaufwand. Hochwertige VIP-Aufträge bleiben stets auf der exakten Baseline fixiert, während hochparalleler Normalverkehr zusätzliche ~30% Durchsatzreserve freisetzt.
5. **Direktes Laden und Speicheroptimierung für Cloud-Speicher und elastisches Computing**
   - Die Einzelthread-Pagefault-Blockade und physische Speicherverweildauer herkömmlicher Memory-Mappings auf Cloud-Netzwerkdateisystemen werden umgangen. Durch parallele Direktladung mit kontrollierbarer Bandbreite und sofortige Freigabe des Host-Speichers nach dem Hochladen der Gewichte auf die GPU werden die beiden Serverless-Krankheiten „langsamer Kaltstart“ und „überlaufender Host-Speicher“ zugleich gelöst.

---

## 5. Umfangreiche Verifikation, schichtweise Vergleichsoptimierung und vierteilige kommerzielle Qualitätsschleuse

Wir sind überzeugt: **Geschwindigkeit, die der Sichtprüfung eines Geschäftskunden nicht standhält, hat keinen geschäftlichen Wert.** Hinter jedem Leistungssprung steht ein extrem strenges Engineering-Verifikationssystem:

- **265,000+ Zeilen selbst entwickelter C++20-/CUDA-Code**, davon mehr als **137,000 Zeilen** automatisierte Tests und Regressionsprüfungen (**Test-zu-Quellcode-Verhältnis bis zu `1.06 : 1`**).
- **Schichtweise numerische Vergleiche + Bibliothek mit 70+ empirischen Falsifikationen auf realem Silizium**: Jeder Operatoraustausch wird schichtweise gegen hochpräzise Referenztensoren geprüft und die Fehlergrenze verifiziert. Insgesamt mehr als **70** scheinbar attraktive Ansätze, die die Bildqualität schädigten oder negative Optimierungen waren, wurden auf realem Silizium systematisch falsifiziert und dauerhaft dokumentiert, damit keine minderwertigen Abkürzungen in die Produktion gelangen.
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

> Schreiben Sie uns direkt an **[yuxiang.han@gmail.com](mailto:yuxiang.han@gmail.com)**, besuchen Sie **[https://v.nat6.net](https://v.nat6.net)** oder öffnen Sie ein **[GitHub Issue](../../issues)** in diesem Repository mit Ihrem Kooperationsbedarf und Ihren GPU-/Plattformangaben — unser Engineering- und Business-Team meldet sich umgehend.

---

<p align="center">
  <strong>Xihe (羲和) — Drive the Sun. Weave Light &amp; Time.</strong><br/>
  Powered by <a href="https://v.nat6.net">9hao Orange / OrangePro (9号橙子) · v.nat6.net</a> · Contact: <a href="mailto:yuxiang.han@gmail.com">yuxiang.han@gmail.com</a>
</p>
