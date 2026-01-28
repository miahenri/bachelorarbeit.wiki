Im Folgenden werden Mikrointeraktionen auf unterschiedlichen Endgeräten betrachtet. Es werden die unterschiedlichen Eigenschaften der Technologien aufgeführt und anschließend die 4 Bausteine der Mikrointeraktion (nach Saffer, 2013) für die jeweiligen Endgeräte verglichen.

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

---
Laut dem Produkt Designer und Autor Dan Saffer besteht eine Mikrointeraktion immer aus vier verschiedenen Teilen. 

## 1. Trigger
Der Trigger löst die Mikrointeraktion aus. Das kann sowohl das Hovern über einem Element sein, als auch ein Klick oder das Scrollen der Seite. Man unterscheidet hierbei zwischen Benutzer- und Systemauslöser. Eine Mikrointeraktion kann auch mehrere Trigger haben (Safer, 2013, Seite 14 f.).

| Technologie | Typische Trigger | Grenzen / Besonderheiten |
|------------|------------------|--------------------------|
| **Desktop (Normalfall)** | Hover, Klick, Doppelklick, Tastaturfokus, Tastatureingaben | Sehr präzise Interaktion, Hover als zentraler Mechanismus |
| **Smartphone (Touch)** | Tap, Long Press, Swipe, Scroll | Kein Hover, geringere Präzision |
| **Tablet** | Touch, Stift, optionale Tastatur | Hover nur mit bestimmten Eingabegeräten, wechselnde Trigger |
| **Größere Bildschirme** | Maus- und Tastaturtrigger wie Desktop | Große Distanzen zwischen Elementen |
| **Assistive Technologien** | Fokuswechsel, Sprachbefehle, lineare Navigation | Keine direkten Gesten oder Hover-Trigger |

## 2. Regeln
Die Regeln bestimmen das Verhalten, welches der Trigger ausgelöst hat und beschreiben wie die Mikrointeraktion funktioniert. Die Regeln allein bleiben meist unsichtbar und werden erst durch Feedback für den Nutzer zugänglich (Gaffer, 2013, Seite 16 f.).

| Technologie | Möglichkeiten der Zustandslogik | Grenzen / Besonderheiten |
|------------|----------------------------------|--------------------------|
| **Desktop (Normalfall)** | Komplexe und parallele Zustände möglich (Hover, Fokus, Aktiv) | Implizite Regeln durch Konventionen |
| **Smartphone (Touch)** | Klare, stabile Zustände notwendig | Keine parallelen Hover-Zustände |
| **Tablet** | Adaptive Regeln je nach Eingabemethode | Kontextabhängige Inkonsistenzen möglich |
| **Größere Bildschirme** | Regeln identisch zum Desktop | Wirkung der Regeln verändert sich durch Distanz |
| **Assistive Technologien** | Lineare, explizite Zustandslogik | Implizite oder versteckte Regeln problematisch |

## 3. Feedback
Das Feedback gibt dem Nutzer eine Rückmeldung darüber, was die Mikrointeraktion bewirkt. Dies kann einen Zustandswechsel, Fehler oder Ähnliches beschreiben. Das Feedback kann in visueller, haptischer oder auditiver Form erzeugt werden. Dazu gehören auch Nachrichten auf dem Display sowie Animationen (Saffer, 2013, Seite 17 f.).

| Technologie | Formen von Feedback | Grenzen / Besonderheiten |
|------------|--------------------|--------------------------|
| **Desktop (Normalfall)** | Farbe, Kontrast, Bewegung, Cursor, Fokusumrandung | Subtile Rückmeldungen oft ausreichend |
| **Smartphone (Touch)** | Animationen, visuelles Feedback, Haptik, Töne | Kleine Bildschirmfläche, kein Hover |
| **Tablet** | Visuelles Feedback, ggf. Stift- oder Tastaturfeedback, Haptik und Töne möglich aber eher selten | Feedback variiert je nach Modus |
| **Größere Bildschirme** | Visuelles Feedback wie Desktop | Kleine Änderungen schwerer wahrnehmbar |
| **Assistive Technologien** | Akustisches Feedback, Fokusänderungen | Visuelles Feedback oft wirkungslos |

## 4. Loops & Modi
Die Loops und Modi beschreiben die Meta Regeln der Mikrointeraktion. Wie lange dauert die Interaktion? Wird sie manuell wieder ausgeschaltet oder entscheidet das System? Was passiert wenn sich Bedingungen ändern? (Safer, 2013, Seite 18 f.)

| Technologie | Typische Loops und Modi | Grenzen / Besonderheiten |
|------------|-------------------------|--------------------------|
| **Desktop (Normalfall)** | Hover-Zustände, klar erkennbare Modi | Hover als temporärer Modus |
| **Smartphone (Touch)** | Implizite oder verborgene Modi | Keine hoverbasierten Zustände |
| **Tablet** | Wechsel zwischen Touch-, Stift- und Tastaturmodi | Modi nicht immer eindeutig erkennbar |
| **Größere Bildschirme** | Sichtbare Modi über große Flächen | Erhöhte Orientierungsanforderungen |
| **Assistive Technologien** | Lineare Zustände, explizite Modi | Parallele oder visuelle Modi ungeeignet |

---
## Quellen
- Saffer, D. (2013). Microinteractions: designing with details. O'Reilly Media, Inc. Sebastopol.
https://books.google.de/books?hl=de&lr=&id=8KM9H-gSfSYC&oi=fnd&pg=PP1&dq=microinteractions+webdesign+accessibility&ots=6my_W-	ElJb&sig=SmvFtyYaqzbT7xXU5c3E5q66zIg&redir_esc=y#v=onepage&q&f=false 