Im Folgenden werden Mikrointeraktionen auf unterschiedlichen Endgeräten betrachtet. Es werden die unterschiedlichen Eigenschaften der Technologien aufgeführt und anschließend die 4 Bausteine der Mikrointeraktion für die jeweiligen Endgeräte verglichen.

## Typische Eigenschaften der Endgeräte
### Desktop (Maus und Tastatur): 
- Präziser Zeiger
- Hover vorhanden
- Tastaturfokus sichtbar
- Große Flexibilität bei Triggern und Feedback
- Sichtbarerer Tastaturfokus möglich

### Desktop mit Trackpadnutzung:
- Zusätzliche Gesten mit mehreren Fingern möglich

### Smartphone
- Interaktion über Touch
- kleinerer Bildschirm
- weniger präzise Auswahl von Elementen
- kein Hover möglich
- Tastatursteuerung eher weniger möglich
- mehr Arbeit mit Tönen + Haptik als Feedback
- Fokuszustände meist unsichtbar oder impliziert

### Tablet
- Interaktion über Touch
- Bildschirm ähnlich groß wie Desktop
- Curser/Auswahl nicht so präzise wie mit Maus, aber genauer als beim Smartphone
- kein Hover möglich per Touch, teilweise mit anderen Eingabegeräten (z.B. Stift)
- teilweise kompatibel mit Maus/Trackpad

### Große Bildschirme (externes Display)
- Bildschirm größer, höhere Informationsdichte
- höhere Auflösung
- größere Elemente
- größere Distanz zwischen Elementen
- meist gesteuert über Maus und Tastatur (oder Trackpad)

### Assistive Technologien (Screenreader, Tastatursteuerung, Gestiksteuerung, Sprachsteuerung etc.)
- Interaktion häufig über alternative Eingabemethoden (Tastatur, Sprache etc.)
- Navigation von oben/unten/hierarisch statt räumlicher/visueller Orientierung
- Fokus als zentrales Interaktionselement
- Visuelle Mikrointeraktionen häufig nicht wahrnehmbar
- Zustände und Feedback müssen explizit kommuniziert werden

# Mikrointeraktionen auf unterschiedlichen Technologien  
**Vergleich entlang der vier Bausteine von Mikrointeraktionen**

---

## 1. Trigger

| Technologie | Typische Trigger | Grenzen / Besonderheiten |
|------------|------------------|--------------------------|
| **Desktop (Normalfall)** | Hover, Klick, Doppelklick, Tastaturfokus, Tastatureingaben | Sehr präzise Interaktion, Hover als zentraler Mechanismus |
| **Smartphone (Touch)** | Tap, Long Press, Swipe, Scroll | Kein Hover, geringere Präzision |
| **Tablet** | Touch, Stift, optionale Tastatur | Hover nur mit bestimmten Eingabegeräten, wechselnde Trigger |
| **Größere Bildschirme** | Maus- und Tastaturtrigger wie Desktop | Große Distanzen zwischen Elementen |
| **Assistive Technologien** | Fokuswechsel, Sprachbefehle, lineare Navigation | Keine direkten Gesten oder Hover-Trigger |

## 2. Regeln

| Technologie | Möglichkeiten der Zustandslogik | Grenzen / Besonderheiten |
|------------|----------------------------------|--------------------------|
| **Desktop (Normalfall)** | Komplexe und parallele Zustände möglich (Hover, Fokus, Aktiv) | Implizite Regeln durch Konventionen |
| **Smartphone (Touch)** | Klare, stabile Zustände notwendig | Keine parallelen Hover-Zustände |
| **Tablet** | Adaptive Regeln je nach Eingabemethode | Kontextabhängige Inkonsistenzen möglich |
| **Größere Bildschirme** | Regeln identisch zum Desktop | Wirkung der Regeln verändert sich durch Distanz |
| **Assistive Technologien** | Lineare, explizite Zustandslogik | Implizite oder versteckte Regeln problematisch |

## 3. Feedback

| Technologie | Formen von Feedback | Grenzen / Besonderheiten |
|------------|--------------------|--------------------------|
| **Desktop (Normalfall)** | Farbe, Kontrast, Bewegung, Cursor, Fokusumrandung | Subtile Rückmeldungen oft ausreichend |
| **Smartphone (Touch)** | Animationen, visuelles Feedback, Haptik | Kleine Bildschirmfläche, kein Hover |
| **Tablet** | Visuelles Feedback, ggf. Stift- oder Tastaturfeedback | Feedback variiert je nach Modus |
| **Größere Bildschirme** | Visuelles Feedback wie Desktop | Kleine Änderungen schwerer wahrnehmbar |
| **Assistive Technologien** | Akustisches Feedback, Fokusänderungen | Visuelles Feedback oft wirkungslos |

## 4. Loops & Modi

| Technologie | Typische Loops und Modi | Grenzen / Besonderheiten |
|------------|-------------------------|--------------------------|
| **Desktop (Normalfall)** | Hover-Zustände, klar erkennbare Modi | Hover als temporärer Modus |
| **Smartphone (Touch)** | Implizite oder verborgene Modi | Keine hoverbasierten Zustände |
| **Tablet** | Wechsel zwischen Touch-, Stift- und Tastaturmodi | Modi nicht immer eindeutig erkennbar |
| **Größere Bildschirme** | Sichtbare Modi über große Flächen | Erhöhte Orientierungsanforderungen |
| **Assistive Technologien** | Lineare Zustände, explizite Modi | Parallele oder visuelle Modi ungeeignet |