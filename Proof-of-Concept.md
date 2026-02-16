## Interaktive Beispiel-Komponenten für die Ergebnis-Website
### Herausforderung und Lösung
Die Ergebnis-Website soll Gestaltungsprinzipien zu barrierefreien Mikrointeraktionen nicht nur beschreiben, sondern anhand funktionsfähiger Beispiele erlebbar machen. Dafür müssen Mikrointeraktionen wie Buttons, Links, Dropdown-Menüs oder Cards direkt auf der Seite demonstriert werden – idealerweise in „Before/After“-Varianten. Die Herausforderung besteht darin, diese Beispiele so umzusetzen, dass sie (a) technisch zuverlässig funktionieren, (b) barrierefrei bedienbar sind (Tastatur, Fokus, Screenreader, Reduced Motion) und (c) visuell konsistent in ein gemeinsames UI-Design eingebettet werden. Der POC soll zeigen, ob sich dieses Ziel effizient mit Vanilla-HTML/CSS/JS oder besser mit einem Framework und/oder Komponentenbibliotheken realisieren lässt.

### Was wird benötigt?
- Definition eines einheitlichen visuellen Grundsystems  
  (Typografie, Farben, Abstände, Zustände für Hover, Fokus und Aktiv)
- Umsetzung eines kleinen Sets an Beispiel-Komponenten, z. B.:
  - Link oder Button mit Hover-, Fokus- und Active-Zuständen  
  - Dropdown- bzw. Aufklappmenü mit Tastatursteuerung und Fokusmanagement  
  - Card-Element mit Hover-Effekt und optionalen Zusatzinformationen  
  - Status- oder Feedback-Komponente (z. B. Inline-Hinweis oder Toast)
- Mechanismus zur Darstellung von „Before/After“-Beispielen  
  (z. B. Toggle, Tabs oder Vergleichsansicht)
- Umgang mit Bewegung:
  - reduzierte Animationen bei aktivierter Reduced-Motion-Präferenz  
    (`prefers-reduced-motion`)
  - Bewegung darf nicht der einzige Informationsträger sein

### Erfolgskriterien
- Beispiel-Mikrointeraktionen sind direkt auf der Website nutzbar und verhalten sich wie reale Interface-Elemente
- Alle Beispiele sind vollständig per Tastatur bedienbar, der Fokus ist jederzeit sichtbar und logisch nachvollziehbar
- Dropdowns und Overlays funktionieren korrekt (öffnen, schließen, Fokus bleibt steuerbar, Escape schließt)
- Die „Before/After“-Darstellung ist verständlich, klar getrennt und interaktiv umschaltbar
- Die Beispiele wirken visuell konsistent und sind in ein gemeinsames Layout eingebettet
- Bewegungen können reduziert werden, ohne dass Rückmeldung oder Verständlichkeit verloren gehen

### Fehlerkriterien
- Beispiele sind nur visuell dargestellt, aber nicht real bedienbar
- Hover-Effekte sind zentral, aber auf Touch-Geräten oder per Tastatur nicht gleichwertig erreichbar
- Der Fokus geht verloren, springt unlogisch oder wird durch Overlays oder Layoutwechsel verdeckt
- Interaktive Elemente sind nicht semantisch korrekt ausgezeichnet oder Zustände werden von Screenreadern nicht verständlich ausgegeben
- Bei reduzierter Bewegung verschwindet essentielle Rückmeldung
- Die Komponenten wirken gestalterisch uneinheitlich oder sind nicht konsistent erweiterbar

### Framework Bewertungen
| Framework    | Positiv                                                                 | Negativ                                                                                                  |
|--------------|-------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| Material UI  | Weit verbreitet, konsistentes Zustandsmodell, gute Accessibility-Basis   | Default-Animationen und Zustände, Fokus- und Hover-Logik fest integriert, Motion und Feedback nur bedingt steuerbar |
| Chakra UI    | Stark auf Accessibility fokussiert, Unterstützung für Tastatursteuerung, klar definierte Zustände | Design-Tokens und Styling stark abstrahiert, Rückmeldung überwiegend farb- und tokenbasiert, wenig Kontrolle über feine Nuancen |
| Carbon       | Reflektierter Umgang mit Zuständen, Accessibility gut dokumentiert       | Starke Design- und Interaktionsvorgaben, Komponenten als nahezu fertige Lösungen, schwierige Anpassung für kontrastierende Beispiele |



---