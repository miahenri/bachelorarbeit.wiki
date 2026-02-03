## Redundante Rückmeldung statt einzelner visueller Signale
Mikrointeraktionen sollten Rückmeldungen nicht ausschließlich über einen einzelnen visuellen Kanal wie Farbe oder Kontrast vermitteln. Wird Feedback nur über subtile Farbänderungen oder Kontrastunterschiede kommuniziert, setzt dies eine uneingeschränkte visuelle Wahrnehmung voraus und schließt Nutzer*innen mit Sehbeeinträchtigungen, Farbenblindheit oder eingeschränkter Kontrastwahrnehmung teilweise oder vollständig aus.
Stattdessen sollten Rückmeldungen redundant gestaltet werden, indem mehrere gleichwertige visuelle Hinweise kombiniert werden. Dazu zählen beispielsweise die Ergänzung von Farbänderungen durch Formveränderungen, Icons, Unterstreichungen, klare Fokusindikatoren oder textuelle Hinweise. Auf diese Weise bleibt die Rückmeldung auch dann verständlich, wenn ein einzelner Wahrnehmungskanal nicht zuverlässig genutzt werden kann.

**Problemfeld:**
[Rückmeldung nur über einen visuellen Kanal (Farbe, Kontrast)](https://github.com/miahenri/bachelorarbeit/wiki/Problemcluster#rückmeldung-nur-über-einen-visuellen-kanal-farbe-kontrast)

**Endgeräte** <br>
Relevant für:
- Nutzung bei schlechten Lichtverhältnissen
- kleine Bildschirme und Touch-Geräte

**Nutzergruppen:**
Hauptsächlich relevant für Nutzer mit visuellen Einschränkungen

**Before/After Beispiele:** TBD

## Gleichwertige Interaktionszustände unabhängig von Eingabemethoden
Mikrointeraktionen sollten Hover- und Fokuszustände visuell und funktional gleichwertig gestalten. Wenn Rückmeldungen, Zusatzinformationen oder Zustandsänderungen ausschließlich an Hover-Zustände geknüpft sind, werden sie nur für Mausnutzende zugänglich. Tastatur- und assistive Nutzungskontexte erhalten dadurch eine eingeschränkte oder unvollständige Interaktionserfahrung.
Stattdessen sollten alle interaktiven Zustände so konzipiert sein, dass sie unabhängig von der Eingabemethode verständlich und nutzbar sind. Rückmeldungen, die beim Hover erscheinen, müssen ebenso beim Tastaturfokus verfügbar sein und vergleichbare Informationen vermitteln. Dadurch wird sichergestellt, dass Mikrointeraktionen nicht implizit eine bestimmte Eingabeform voraussetzen, sondern konsistent und inklusiv funktionieren.

**Problemfeld:**
[Hover und Fokus visuell/funktionell nicht gleichwertig](https://github.com/miahenri/bachelorarbeit/wiki/Problemcluster#hover-und-fokus-visuellfunktionell-nicht-gleichwertig)

**Endgeräte** <br>
Relevant für:
- Tastaturnavigation auf Desktop-Geräten
- Touch-Geräte ohne Hover-Zustand
- Nutzung assistiver Technologien

**Nutzergruppen:**
Hauptsächlich relevant für Nutzer mit motorischen Einschränkungen sowie Nutzer von Screenreadern und Tastatursteuerung

**Before/After Beispiele:** TBD

## Bewegung als unterstützendes nicht zentrales Feedback
Mikrointeraktionen sollten Bewegung nicht als alleinigen oder zentralen Informationsträger einsetzen. Wird Feedback primär oder ausschließlich über Animationen, Übergänge oder Bewegungen vermittelt, setzt dies voraus, dass Nutzer*innen diese Bewegung wahrnehmen, verarbeiten und tolerieren können. Für bewegungssensible Personen oder Nutzungskontexte mit reduzierter Bewegung führt dies dazu, dass Rückmeldungen abgeschwächt oder vollständig unverständlich werden.
Stattdessen sollte Bewegung nur eine unterstützende Rolle einnehmen und stets durch gleichwertige statische Rückmeldungen ergänzt werden. Zustandsänderungen müssen auch ohne Bewegung eindeutig erkennbar bleiben, etwa durch klare visuelle Markierungen, textuelle Hinweise oder strukturelle Veränderungen. Zusätzlich sollte die Gestaltung berücksichtigen, dass Bewegung reduziert oder deaktiviert werden kann, ohne dass die Funktionalität oder Verständlichkeit der Mikrointeraktion verloren geht.

**Problemfeld:**
[Bewegung als Teil (oder gesamte) Rückmeldung](https://github.com/miahenri/bachelorarbeit/wiki/Problemcluster#bewegung-als-teil-oder-gesamte-rückmeldung)

**Endgeräte** <br>
Relevant für:
- Smartphones und Touch-Geräte
- große Bildschirme mit verstärkter Bewegungswahrnehmung
- Nutzung mit aktivierten Reduced-Motion-Einstellungen

**Nutzergruppen:**
Hauptsächlich relevant für Nutzer mit vestibulären Einschränkungen sowie Nutzer mit kognitiven Beeinträchtigungen

**Before/After Beispiele:** TBD

## Persistente und wiederauffindbare Inhalte statt flüchtiger Zustände
Mikrointeraktionen sollten zentrale Informationen nicht ausschließlich temporär oder zustandsabhängig anzeigen. Werden Inhalte nur für kurze Zeit oder ausschließlich in bestimmten Interaktionszuständen wie Hover, Fokus oder während einer Animation eingeblendet, besteht die Gefahr, dass diese Informationen übersehen, nicht rechtzeitig erfasst oder nicht erneut aufgerufen werden können.
Stattdessen sollten relevante Inhalte entweder dauerhaft sichtbar sein oder jederzeit erneut zugänglich gemacht werden können. Wenn temporäre Einblendungen eingesetzt werden, müssen diese so gestaltet sein, dass Nutzer*innen ausreichend Zeit haben, sie wahrzunehmen, zu verstehen und bei Bedarf wieder aufzurufen. Auf diese Weise wird verhindert, dass wichtige Informationen an flüchtige Interaktionszustände gebunden sind.

**Problemfeld:** 
[Inhalte erscheinen nur temporär](https://github.com/miahenri/bachelorarbeit/wiki/Problemcluster#inhalte-erscheinen-nur-temporär)

**Endgeräte:** <br>
Relevant für:
- Desktop-Geräte mit Hover-basierten Zusatzinformationen
- Touch-Geräte ohne Hover-Zustand
- Nutzung assistiver Technologien

**Nutzergruppen:** 
Hauptsächlich relevant für Nutzer mit kognitiven Einschränkungen sowie Nutzer von Screenreadern und Tastaturnavigation

**Before/After Beispiele:** TBD

## Klar priorisierte Rückmeldungen statt gleichzeitiger Effekte
Mikrointeraktionen sollten Rückmeldungen klar priorisieren und nicht mehrere visuelle Effekte gleichzeitig einsetzen. Werden Farbänderungen, Bewegungen, Größenveränderungen, Schatten oder Inhaltseinblendungen parallel verwendet, kann dies zu einer Überlagerung von Signalen führen. Nutzer*innen müssen dann selbst interpretieren, welche Veränderung relevant ist, was die Verständlichkeit und Eindeutigkeit der Rückmeldung beeinträchtigt.
Stattdessen sollten Mikrointeraktionen so gestaltet sein, dass eine primäre Rückmeldung klar im Vordergrund steht und unterstützende Effekte gezielt und zurückhaltend eingesetzt werden. Eine klare Hierarchie innerhalb der Rückmeldung hilft dabei, die Bedeutung einer Interaktion schnell zu erfassen und reduziert die kognitive Belastung, insbesondere bei komplexeren Interfaces.

**Problemfeld:** 
[Mehrere Effekte gleichzeitig](https://github.com/miahenri/bachelorarbeit/wiki/Problemcluster#mehrere-effekte-gleichzeitig)

**Endgeräte:**
Relevant für:
- Desktop-Geräte mit komplexen Hover-Interaktionen
- kleine Bildschirme und Touch-Geräte
- große Displays mit hoher visueller Distanz

**Nutzergruppen:**
Hauptsächlich relevant für Nutzer mit kognitiven Einschränkungen sowie Nutzer mit visuellen Einschränkungen

**Before/After Beispiele:** TBD

## Vorhersehbare und räumlich stabile Zustandsänderungen
Mikrointeraktionen sollten keine unerwarteten Layout- oder Positionswechsel auslösen, die die räumliche Orientierung der Nutzer*innen beeinträchtigen. Wenn sich Inhalte durch eine Interaktion plötzlich verschieben, neu anordnen oder der sichtbare Bereich der Seite springt, wird der Zusammenhang zwischen Aktion und Reaktion geschwächt. Dies kann zu Verunsicherung führen und erschwert es, den aktuellen Interaktionskontext nachzuvollziehen.
Stattdessen sollten Zustandsänderungen räumlich stabil und nachvollziehbar gestaltet sein. Veränderungen im Layout müssen vorhersehbar sein und klar kommunizieren, was sich verändert hat und warum. Wenn Inhalte ein- oder ausgeblendet werden, sollte dies ohne abrupte Positionswechsel erfolgen oder so umgesetzt sein, dass der Fokus und die Orientierung der Nutzer*innen erhalten bleiben.

**Problemfeld:** [Unerwartete Layout oder Positionswechsel](https://github.com/miahenri/bachelorarbeit/wiki/Problemcluster#unerwartete-layout-oder-positionswechsel)

**Endgeräte:** <br>
Relevant für:
- Desktop-Geräte mit dynamischen Layouts
- große Bildschirme mit erhöhten Blickdistanzen
- Tastatur- und Screenreader-Nutzung

**Nutzergruppen:** Hauptsächlich relevant für Nutzer mit kognitiven Einschränkungen sowie Nutzer von Tastatursteuerung und Screenreadern

**Before/After Beispiele:** TBD