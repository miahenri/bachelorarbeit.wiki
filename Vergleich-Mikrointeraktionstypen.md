Dieses Kapitel fasst beobachtete Gemeinsamkeiten und Unterschiede verschiedener Arten von Mikrointeraktionen zusammen. Der Fokus liegt auf der Gegenüberstellung von Maus- und Tastatursteuerung

## Links

### Gemeinsame Muster
- Links sind überwiegend farblich hervorgehoben (z. B. blau oder lila) _(Use of Color)_
- Beim Hover erfolgt häufig:
  - eine Unterstreichung  
  - oder eine Farbänderung (heller/dunkler) _(Use of Color)_
- In Navigationsleisten werden Hover-Zustände teilweise durch Größenänderungen oder Icon-Veränderungen ergänzt

### Tastatursteuerung
- Links erhalten bei Tastatursteuerung meist eine sichtbare Fokusumrandung
- Hover-spezifische Effekte wie Unterstreichungen oder Größenänderungen treten bei Tastaturfokus nicht immer auf
- Fokusdarstellung unterscheidet sich häufig deutlich vom Hover-Zustand

**Gemeinsamkeit:**  
Hover und Fokus werden unterschiedlich visualisiert, wobei der Fokus häufig stärker umrissen ist.

**Mögliche Barrieren:**
- Zustandsänderungen werden (teilweise) ausschließlich über Farbe kommuniziert (Use of Color)
- Unterschiedliche Darstellung von Hover und Fokus erschwert Wiedererkennung (Focus Visible, Focus Appearance, Consistent Identification)
- Link-Zweck ist bei rein visueller Hervorhebung nicht immer eindeutig (Link Purpose (In Context), Link Purpose (Link Only))

## Buttons

### Gemeinsame Muster
- Buttons reagieren bei Hover meist mit:
  - leichten Farbänderungen _(Use of Color)_
  - teilweise Schatten _(Non-Text Contrast)_
  - Cursorwechsel zu Pointer (Hand)
- Die visuelle Rückmeldung ist häufig subtil _(Non-Text Contrast)_

### Tastatursteuerung
- Bei Tastaturfokus erscheint nahezu immer eine Fokusumrandung
- Farb- oder Animationseffekte aus dem Hover-Zustand fehlen bei Tastatursteuerung teilweise
- Fokusumrandungen sind oft deutlicher als Hover-Effekte

**Gemeinsamkeit:**  
Buttons besitzen konsistent eine Fokusumrandung bei Tastatursteuerung.

**Mögliche Barrieren:**
- Geringe Unterscheidbarkeit zwischen Normal- und Hover-Zustand (Non-Text Contrast, Use of Color)
- Nicht eindeutige visuelle Rückmeldung zwischen Maus- und Tastatursteuerung (Focus Visible/Appearance)
- Fokusdarstellung dominiert gegenüber Hover-Rückmeldung (Focus Visible/Appearance)

## Dropdown-Menüs / Aufklappmenüs

### Gemeinsame Muster
- Dropdown-Menüs öffnen sich bei Hover oder Klick
- Die Öffnung ist häufig mit:
  - kurzen Animationen  
  - Pfeilbewegungen  
  - oder leichten Übergängen verbunden
- Hover-Zustände verändern oft Farbe oder Kontrast des Menüeintrags _(Use of Color)_

### Tastatursteuerung
- Die Öffnung erfolgt auch bei Tastatursteuerung
- Animationen treten dabei teilweise nicht auf
- Der Fokus wird durch eine Umrandung angezeigt

**Gemeinsamkeit:**  
Die funktionale Interaktion ist identisch, die visuelle Ausgestaltung unterscheidet sich.

**Mögliche Barrieren:**
- Zusätzliche Informationen oder Zustandsänderungen nur bei Hover sichtbar (Content on Hover or Focus, Animations from Interactions)
- Animationen fehlen bei Tastatursteuerung, visuelle Rückmeldung unterscheidet sich nicht (Content on Hover or Focus, Focus Appearance, On Focus, Animations from Interactions)
- Änderungen beim Focus können unerwartet auftreten (On Focus, Focus Visible, Focus Appearance)

## Cards / größere klickbare Elemente

### Gemeinsame Muster
- Cards reagieren bei Hover häufig mit:
  - Hintergrundänderung  
  - Schatten  
  - Verschiebung von Inhalten  
  - Einblendung zusätzlicher Informationen oder Icons _(Content on Hover or Focus)_
- Mehrere Effekte treten oft gleichzeitig auf

### Tastatursteuerung
- Bei Tastaturfokus ist meist nur eine Fokusumrandung sichtbar _(Non-Text Contrast)_
- Hover-spezifische Effekte wie Verschiebungen oder Einblendungen fehlen häufig
- Der visuelle Unterschied zwischen Hover und Fokus ist hier besonders ausgeprägt

**Gemeinsamkeit:**  
Hover-Zustände sind deutlich komplexer gestaltet als Fokuszustände.

**Mögliche Barrieren:**
- Inhalte sind nur bei Hover sichtbar (Content on Hover or Focus, Animations from Interactions)
- Komplexe visuelle Veränderungen können überfordern (Animations from Interactions, Focus Appearance, On Focus)
- Fokuszustand vermittelt weniger Information als Hover (Consistent Identification, Focus Appearance)

## Ladevorgänge / Systemfeedback

### Gemeinsame Muster
- Ladevorgänge werden visuell dargestellt, z. B. durch:
  - Ladebalken  
  - Seitenwechsel  
  - Statusänderungen innerhalb der Oberfläche
- Die Rückmeldung erfolgt überwiegend visuell

### Tastatursteuerung
- Der Ladevorgang unterscheidet sich nicht zwischen Maus- und Tastatursteuerung
- Das Feedback ist zustandsabhängig, nicht eingabegeräteabhängig

**Gemeinsamkeit:**  
Systemfeedback ist unabhängig von der Art der Interaktion.

**Mögliche Barrieren:**
- Keine Möglichkeit, zeitbasierte Abläufe zu beeinflussen (Timing Adjustable, Pause, Stop, Hide)
- Bewegungen können nicht angehalten oder reduziert werden (Seizures and Physical Reactions, Animations from Interactions)

## Icons
 
### Gemeinsame Muster
- Icons reagieren bei Hover häufig mit:
  - Farbänderung  
  - Größenänderung  
  - Einblendung von Beschreibungen (System on Hover or Focus)
  - Wechsel zwischen Outline- und gefülltem Zustand
- Icons fungieren häufig als eigenständige Interaktionselemente

### Tastatursteuerung
- Bei Tastaturfokus erscheint eine Fokusumrandung um das Icon
- Hover-spezifische Effekte wie Größenänderungen oder Tooltip-Einblendungen fehlen teilweise
- Der Funktionszustand (aktiv/inaktiv) bleibt visuell erkennbar

**Gemeinsamkeit:**  
Icons nutzen starke visuelle Zustandsänderungen, Fokus wird jedoch meist ausschließlich über Umrandungen dargestellt.

**Mögliche Barrieren:**
- Bedeutungen werden primär visuell vermittelt (Use of Color, Focus Visible, Non-Text Contrast)
- Zusatzinformationen nur bei Hover verfügbar (Content on Hover or Focus)
- Fokuszustand vermittelt weniger Kontext als Hover (Consistent Identification, Focus Visible, Focus Appearance)

## Formulare & Validierung
### Gemeinsame Muster
- Formularfelder reagieren bei Hover häufig mit:
  - Cursorwechsel zu Text-Balken
- Bei Klick erfolgt häufig:
  - Fokusumrandung (teilweise mit Farbunterschied)
  - Schatten

### Tastatursteuerung
- Die Tastatursteuerung unterscheiden sich in den meisten Fällen nicht von der Steuerung mit Cursor

**Gemeinsamkeit:**  
Formularfelder reagieren auf Klick mit deutlichen visuellen Veränderungen.

**Mögliche Barrieren:**
- Visuelles Feedback dominiert (Non-Text Contrast)
- Fehler- oder Zustandsänderungen können unerwartet auftreten (On Input, Input Assistance, Focus Appearance)

## Scroll-basierte Interaktionen
### Gemeinsame Muster
- Automatischer Auslöser für Start der Animation
- häufig ohne Pause Option

### Tastatursteuerung 
- Die Scroll-basierten Interaktionen unterscheiden sich nicht zwischen Maus- und Tastatursteuerung

**Gemeinsamkeit:**  
Scroll-basierte Interaktionen werden durch automatisierte Auslöser gestartet und beendet. Bei Tastatursteuerung verändert sich dies nicht.

**Mögliche Barrieren:**
- Bewegung ohne explizite Nutzeraktion (Pause, Stop, Hide, Animations from Interactions, Motion Actuation)
- Keine Möglichkeit, Animationen anzuhalten oder zu reduzieren (Pause, Stop, Hide, Seizures and Physical Reactions)
- Potenziell belastende visuelle Reize (Seizures and Physical Reactions, Animations from Interactions)