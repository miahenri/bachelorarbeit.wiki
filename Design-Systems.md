## Überblick
| Design System        | Umgang mit Bewegung | Zustände (Hover / Fokus / Active) | Feedback & Rückmeldung | Reduced Motion |
|---------------------|---------------------|-----------------------------------|------------------------|---------------|
| Material Design     | 4                   | 4                                 | 4                      | 1             |
| Carbon (IBM)        | 3                   | 4                                 | 4                      | 3             |
| Apple HIG           | 2                   | 2                                 | 4                      | 5             |

**Umgang mit Bewegung:** Material Design nutzt Bewegung intensiv und differenziert, während Carbon Bewegung gezielt einschränkt und Apple sie bewusst reduziert. 

**Zustände:** Material und Carbon definieren Zustände klar, Apple überlässt deren Ausgestaltung stärker der Plattform und dem System.

**Feedback:** Alle drei Systeme betonen die Bedeutung von Feedback, wobei Apple besonders auf multimodale Rückmeldung setzt.

**Reduced Motion:** Apple adressiert Reduced Motion am explizitesten und systemischsten, Carbon erwähnt es reflektiert, Material Design bleibt hier weitgehend unspezifisch.

## Material Design (Google)
https://m3.material.io/

Accessbility Guidelines: https://m3.material.io/foundations/overview/principles

### Wie werden Zustände (hover, focus, active) visuell kommuniziert?
- Ausgeschaltet: weniger Kontrast + andere Farbe
- Hover: Minimale Farbänderung
- Fokus: (Minimal andere Farbe) + Fokusumrandung
- Klick: Farbänderung, Formänderung (eckiger)

### Welche Rolle spielt Bewegung bei Rückmeldungen?
- Übergang von Hover zu Klick Ansicht 
- Bei Ladeindikator: Bestimmte Form dreht sich, wechselt die Form
- unterschiedliche Arten von Bewegungen (Expressive/Standard)

### Wie wird Tastaturnutzung behandelt?
- Fokusumrandung

### Gibt es Hinweise zu Reduced Motion?
Nicht gefunden

### Sind Hover- und Fokuszustände gleichwertig gedacht?
Status haben sehr ähnliche Beschreibung - Vermutlich gleichseitig
https://m3.material.io/foundations/interaction/states/applying-states#71c347c2-dd75-485b-892e-04d2900bd844

### Fazit
Material Design definiert Zustände und Bewegungen sehr klar und konsistent, setzt dabei jedoch stark auf subtile visuelle Veränderungen und Animationen, ohne Reduced-Motion-Aspekte explizit auszuarbeiten, wodurch potenzielle Barrieren insbesondere für bewegungssensible Nutzer entstehen können.

## Carbon (IBM)
https://carbondesignsystem.com/

Accessibility Guidelines: https://carbondesignsystem.com/guidelines/accessibility/overview/
Accessibility Checker: https://www.figma.com/community/plugin/732603254453395948/stark-contrast-accessibility-checker

Haben bei Elementen extra Accessibility Erklärung und Anleitungen -> auch im Bezug auf Mikrointeraktionen (Buttons, Links, etc.)

### Wie werden Zustände (hover, focus, active) visuell kommuniziert?
- Ausgeschaltet: weniger Kontrast + grau (sonst blau)
- Leichte Farbänderungen 
- Fokusumrandung (sehr wenig Abstand -> erkennbar für Menschen die weniger Kontrast sehen können???)
    - Teilweise auch andere Farbe der Fokusumrandung -> besser erkennbar
- Links werden bei Hover/Fokus unterstrichen, bei Fokus noch zusätzlich Fokusumrandung

### Welche Rolle spielt Bewegung bei Rückmeldungen?
- Nur Bewegung einführen, wenn es sinnvoll ist/Problem löst/Verstehen des Nutzers verbessert (Evaluation Checklist für Motion)
- Ease in/out -> nicht so schwierig für Bewegungssensible Menschen(?)
- Immer Alternativen für Bewegung bieten

Bei interaktiven Elementen keine Bewegung
Bei Ladevorgang Kreis mit Öffnung, der sich dreht

### Wie wird Tastaturnutzung behandelt?
- Fokusumrandung
- Steuerung mit tab
- Explizite Erklärung zu Tastatursteuerung und Tipps zur Entwicklung 

### Gibt es Hinweise zu Reduced Motion?
https://carbondesignsystem.com/elements/motion/overview/#carbon-in-motion
- Bewegung generell vorsichtig verwenden
- Reduced Motion wird erwähnt - sollte bedacht werden, wird aber nicht detailliert ausgeführt
    - „Consider simplified or reduced motion designs for mobile and tablet. Make sure there is always a way to communicate similar messages statically.“

### Sind Hover- und Fokuszustände gleichwertig gedacht?
Keine Erklärung vorhanden - vermutlich schon gleichwertig gedacht

### Fazit
Material Design definiert Zustände und Bewegungen sehr klar und konsistent, setzt dabei jedoch stark auf subtile visuelle Veränderungen und Animationen, ohne Reduced-Motion-Aspekte explizit auszuarbeiten, wodurch potenzielle Barrieren insbesondere für bewegungssensible Nutzer*innen entstehen können.

## Apples Human Interface Guidelines
https://developer.apple.com/design/human-interface-guidelines

Accessibility Guidelines: https://developer.apple.com/design/human-interface-guidelines/accessibility
Accessibility Framework: https://developer.apple.com/documentation/Accessibility

- Wird eher auf Apples eigene Elemente eingegangen (Verschiedene Eingaben/Auswahl-Möglichkeiten)
- Weniger auf Zustände

### Wie werden Zustände (hover, focus, active) visuell kommuniziert?
- Empfehlung: Mehrere Wege um Feedback zu kommunizieren -> erreicht mehr Leute
- Keine expliziten Vorgaben für Änderungen für Zustandsänderung (Hover, Klick)

### Welche Rolle spielt Bewegung bei Rückmeldungen?
- „Don’t add motion for the sake of adding motion.“
- Empfehlung: Mehrere Wege um Feedback zu kommunizieren
- Status Feedback wird empfohlen
- Ladevorgang: Ladekreis mit 8 Strichen (Dreh Optik) -> Alle Ladeindikatoren vergleichsweise wenig Bewegung

### Wie wird Tastaturnutzung behandelt?
- „Support Full Keyboard Access when possible.“
- Benutze so viele Standard Shortcuts wie möglich
- Tab Navigation

### Gibt es Hinweise zu Reduced Motion?
- „Make motion optional.“
- Biete Alternativen für Bewegung an (Haptik, Töne) 
- „People who are prone to these effects can turn on the Reduce Motion accessibility setting.“
- Reduced Motion Option gibt es, Apps und Programme sollten dies beachten und sich anpassen
- „A Dim Flashing Lights setting allows the system to calculate, mitigate, and inform people about flashing lights in a piece of media.“

### Sind Hover- und Fokuszustände gleichwertig gedacht?
- Keine Beschreibung von einzelnen Zuständen - unklar

### Fazit
Apples Human Interface Guidelines setzen einen hohen Fokus auf Nutzerpräferenzen und systemweite Accessibility-Einstellungen, behandeln Mikrointeraktionen jedoch auf einer abstrakteren Ebene und lassen konkrete Vorgaben zu Zuständen und Feedback bewusst offen.