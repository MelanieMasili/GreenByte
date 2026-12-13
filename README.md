<p align="center">
  <img src="frontend/src/assets/greenbyte-logo.png"
       alt="GreenByte Logo"
       width="300">
</p>

<h1 align="center">GreenByte</h1>

<p align="center">
  Digitale Umweltwirkungen verständlich visualisieren.
</p>

<p align="center">
  Softwareentwicklung | User Experience | Nachhaltigkeit
</p>


![Vue](https://img.shields.io/badge/Vue.js-3-42b883)
![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F)
![Database](https://img.shields.io/badge/Database-H2-blue)
![Tests](https://img.shields.io/badge/Tests-13%2F13-success)


# 🌱 GreenByte – Digitale Technologien und ihre Umweltwirkungen

## Projektbeschreibung

GreenByte ist eine im Rahmen des Bachelorstudiengangs Softwareentwicklung an der IU Internationalen Hochschule entwickelte Webanwendung zur Berechnung und 
Visualisierung geschätzter Umweltwirkungen digitaler Technologien.

Ziel des Projekts ist es, abstrakte Umweltkennzahlen verständlich und durch eine intuitive Benutzeroberfläche zugänglich zu machen. 
GreenByte verbindet dabei Softwareentwicklung, nutzerzentrierte Gestaltung und Nachhaltigkeit.

## Funktionen

- Auswahl aus fünf Geräte- und Nutzungskategorien:
  - Laptop
  - Desktop-PC
  - Spielekonsole
  - Streaming
  - Smartphone
- Angabe der täglichen Nutzungsdauer
- Berechnung des geschätzten Energieverbrauchs, der CO₂e-Emissionen und des Wasserverbrauchs
- Numerische und grafische Ergebnisdarstellung
- Validierung der Nutzereingaben
- Automatische Initialisierung der Datenbank

## Verwendete Technologien

| Bereich | Technologie |
|---|---|
| Frontend | Vue 3, JavaScript, Vite |
| Backend | Java 21, Spring Boot |
| Schnittstelle | REST-API, HTTP, JSON |
| Datenbank | H2, Spring Data JPA |
| Build-Management | Maven, npm |
| Testing | Vitest, JUnit |
| UX-Konzeption | Figma |
| Versionsverwaltung | Git, GitHub |

## Softwarearchitektur

GreenByte wurde als Single Page Application (SPA) mit einer getrennten Frontend- und Backend-Architektur entwickelt.

Das Vue-Frontend übernimmt die Benutzerinteraktion und Visualisierung. Über eine REST-Schnittstelle werden die Eingaben an das Spring-Boot-Backend übermittelt. 
Dort werden die hinterlegten Referenzwerte aus der H2-Datenbank abgerufen und die Umweltkennzahlen berechnet.

## Installation und Ausführung

### Voraussetzungen

- Java Development Kit (JDK) 21
- Node.js und npm
- Git

### Repository klonen

```bash
git clone https://github.com/MelanieMasili/GreenByte.git
cd GreenByte
```

### Backend starten

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

Das Backend ist unter http://localhost:8080 erreichbar.

Die H2-Datenbank wird beim erstmaligen Start automatisch initialisiert.

### Frontend starten

In einem zweiten Terminal:

```bash
cd frontend
npm install
npm run dev
```

Die Anwendung ist anschließend unter http://localhost:5173 erreichbar.

## Qualitätssicherung

Die zentralen Funktionen der Anwendung wurden durch automatisierte Frontend- und Backend-Tests überprüft.

| Testbereich | Framework | Bestandene Tests |
|---|---|---:|
| Frontend | Vitest | 8/8 |
| Backend | JUnit | 5/5 |
| Gesamt | | 13/13 |

### Frontend-Tests ausführen

```bash
cd frontend
npx vitest run
```

### Backend-Tests ausführen

```powershell
cd backend
.\mvnw.cmd test
```

**Hinweis:** Vor der Ausführung der Backend-Tests muss die laufende Spring-Boot-Anwendung beendet werden, um Zugriffskonflikte mit der dateibasierten H2-Datenbank zu vermeiden.

## Berechnungsgrundlagen

Die Berechnungen basieren auf veröffentlichten Referenzwerten und vereinfachten Modellannahmen.

| Kennzahl | Berechnung |
|---|---|
| Energie (kWh) | Leistung (W) × Nutzungsdauer (h) / 1.000 |
| CO₂e (kg) | Energie (kWh) × 0,406 |
| Wasser (Liter) | Energie (kWh) × 0,41 |

### Datengrundlage

- [Notebookcheck](https://www.notebookcheck.com/) – Referenzmessungen für Laptop und Desktop-PC
- [Microsoft Gaming Sustainability Lab](https://learn.microsoft.com/de-de/xbox/sustainability/lab-platform-baselines) – Energieverbrauch von Spielekonsolen
- [International Energy Agency (IEA)](https://www.iea.org/commentaries/the-carbon-footprint-of-streaming-video-fact-checking-the-headlines) – Energiebedarf von Streaming
- [Cordella et al. (2021)](https://doi.org/10.1111/jiec.13119) – Energiebedarf und Umweltwirkungen von Smartphones
- [Kögler et al. (2024)](https://doi.org/10.1002/sd.2995) – Nachhaltige Smartphone-Nutzung
- [Umweltbundesamt](https://www.umweltbundesamt.de/) – Emissionsfaktor des deutschen Strommixes
- [EnBW](https://www.enbw.com/nachhaltigkeit/nachhaltigkeitsberichterstattung/) – Wasserverbrauchsintensität

## Grenzen der Anwendung

GreenByte stellt einen funktionsfähigen Prototyp dar. Die berechneten Ergebnisse sind Schätzungen und keine individuellen Messwerte oder vollständigen Lebenszyklusanalysen.

Die verwendeten Kategorien besitzen teilweise unterschiedliche Systemgrenzen. 
Der Wasserverbrauchsfaktor basiert auf einer unternehmensbezogenen Kennzahl und stellt keinen deutschlandweiten Durchschnitt dar.

Eine empirische Usability-Evaluation wurde im Rahmen dieses Projekts nicht durchgeführt.

## Ausblick

- Erweiterung und Vereinheitlichung der Datengrundlage
- Durchführung empirischer Usability-Tests
- Verbesserung der Barrierefreiheit
- Integration weiterer Geräte und Nutzungsszenarien
- Weiterentwicklung der grafischen Visualisierungen, insbesondere des Baumes

## Projektinformationen

**Autorin:** Melanie Masili  
**Hochschule:** IU Internationale Hochschule  
**Studiengang:** Bachelor of Science – Softwareentwicklung  
**Modul:** Projekt: Software Development  
**Aufgabenstellung:** Entwicklung einer Webanwendung  
**Projektjahr:** 2026

---

🌱 *GreenByte – Digitale Umweltwirkungen verständlich visualisieren.*
