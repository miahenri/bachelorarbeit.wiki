Im Folgenden werden die unterschiedlichen Problemcluster aufgeführt, die zu den häufigsten Barrieren auf Webseiten führen (im Bezug auf Mikrointeraktionen). Zu jedem Problem werden die Aspekte Beobachtungen, Beispiele und Probleme betrachtet. Außerdem werden die Nutzergruppen aufgeführt, die vom jeweiligen Problem besonders betroffen sind.

## Rückmeldung nur über einen visuellen „Kanal“: Farbe, Kontrast 
**Beobachtungen:**
- Rückmeldung bei Hover nur über Farbe oder Kontrast deutlich
- Element bleibt ansonsten gleich, keine Veränderung in Textdicke, Größe, Unterstrichen etc.
- Rückmeldung teilweise über Verringerung des Kontrasts

**Problem:**
- Nicht für alle erkennbar
- Bei Verringerung des Kontrasts wird Element weniger erkenntlich/verschwindet aus Sicht des Nutzers evtl.
- Rückmeldung ist dafür da, dem Nutzer zu verdeutlichen, dass mit dem Element interagiert werden kann
- Ohne Rückmeldung ist Nutzer möglicherweise nicht klar, dass es ein aktives, klickbares Element ist - Element somit nicht mehr zugängig

**Hauptsächlich problematisch für:**
- Visuell eingeschränkte Menschen (besonders Farbenblindheit)
- Kognitiv eingeschränkte Menschen

**Beispiel:**
- Stripe: Navigationsleiste Items (Hover: Verringerung Kontrast)
- Stripe: Links bei Hover werden dunkler
- Google: Buttons ändern Farbe bei Hover
- Amazon: Button (Warenkorb) ändert bei Hover fast unmerklich Farbe

**Design Systeme:**
- Material Design: Zustände werden besonders über subtile Farb- und Kontraständerungen kommuniziert
- Carbon (IBM): Farbänderungen werden ergänzt durch Unterstreichungen, Fokusrahmen und klare Zustandsunterschiede
- Apple HIG: Empfiehlt mehrere Wege zur Kommunikation von Feedback, lässt konkrete Ausgestaltung offen

**Endgeräte:**
- Tritt besonders stark auf bei Nutzung von Assistiven Technologien
- verliert Funktion bei Screenreadernutzung


## Hover und Fokus visuell/funktionell nicht gleichwertig
**Beobachtungen:** 
- Bei Hover werden zusätzliche Informationen eingeblendet (Pop Up)
- Bei Fokus (Tastatursteuerung) Informationen nicht angezeigt, obwohl funktionell gleiche Ebene
- Bei Hover häufig Unterschiede in Textdicke, Kontrast, Unterstrichen
- Bei Tastatursteuerung meist nur Fokusumrandung

**Problem:**
- Bei Tastatursteuerung fehlen Informationen
- Nicht gleichwertiger Zugang 
- Obwohl funktionell gleiche Ebene, wird unterschiedlich dargestellt -> Nutzer kann evtl. durch unterschiedliche Darstellungsarten nicht einschätzen, dass eigentlich die gleiche Funktionalität besteht

**Hauptsächlich problematisch für:** 
- Nutzer, die viel Tastatursteuerung nutzen 
- Motorisch eingeschränkte Menschen
- Altersbedingte motorische Einschränkungen

**Beispiel:**
- Stripe: Hover und Fokus von Buttons unterscheidet sich stark

**Design Systeme:**
- Material Design: Hover-, Fokus- und Aktivzustände werden ähnlich beschrieben, ohne Forderung nach funktionaler Gleichwertigkeit
- Carbon (IBM): Fokuszustände werden explizit dokumentiert und visuell hervorgehoben, Hover und Fokus sind näher aneinander angelehnt
- Apple HIG: Einzelne Zustände werden nicht detailliert beschrieben, Gleichwertigkeit bleibt implizit

**Endgeräte:**
- Tritt bei Nutzung von herkömmlichem Cursor (Desktop/Maus/Trackpad) und Tastatursteuerung besonders auf
- Wird meist erst deutlich, wenn Tastatursteuerung verwendet wird
- Screenreader nutzt meist auch Tastatursteuerung, hat aber keinen Hoverzustand und somit nicht problematisch
- Bei Smartphone- und Tabletnutzung mit Touch wird Problem nichtig, da es keinen Hover Zustand gibt und Tastaturnutzung meist inkompatibel 


## Fokus suggeriert Interaktion, wo keine vorhanden ist
**Beobachtung:** 
- Elemente lassen sich mit Tastatursteuerung fokussieren, sind aber nicht klickbar
- Handelt sich häufig um divs/navs 
- Bei Klick passiert nichts

**Probleme:** 
- Dem Nutzer wird Interaktionsmöglichkeit suggeriert
- Verwirrung wenn keine Rückmeldung kommt/keine Interaktion ausgelöst wurde
- Bruch zwischen Erwartung und Funktionalität

**Hauptsächlich problematisch für:** 
- Kognitiv eingeschränkte Nutzer

**Beispiele:** 
- Framer: Navigationsleiste Items haben Fokusumrandung, aber sind selbst nicht klickbar, Dropdown Menü über Tastatursteuerung nicht zugänglich
- (Seite): Buttons doppelt fokussiert

**Design Systeme:**
- Material Design: Definiert Fokuszustände nur für interaktive Elemente
- Carbon (IBM): Impliziert durch Accessibility Richtlinien, dass nur aktive Elemente fokussiert werden können
- Apple HIG: Kein Bezug

**Endgeräte:**
- Nur bei Tastaturnutzung auffällig
- Für Screenreader meist nervig aber nicht kritisch, dauert wegen zusätzlichem Fokus länger
- Bei Touch nicht problematisch, da meist inkompatibel mit Tastatursteuerung


## Bewegung als Teil (oder gesamte) Rückmeldung 
**Beobachtungen:** 
- Bei Zustandsänderung (z.B. Fehler) bewegt sich Element, um Rückmeldung zu senden
- Bewegung ist nicht optional, kann nicht ausgestellt werden
- Bewegung kommt ohne Vorwarnung 

**Problem:** 
- Bewegung kann bei beeinträchtigten Menschen zu Unwohlsein (Übelkeit, Schwindel etc.) führen
- Wenn Bewegung ohne Vorwarnung erscheint, kann sich Nutzer nicht vorbereiten oder Bewegung ausschalten
- Ohne Möglichkeit Bewegung auszuschalten wird Nutzung der Webanwendung unangenehm/unmöglich für Eingeschränkte

**Hauptsächlich problematisch für:**
- Vestibulär eingeschränkte Menschen
- Neurologische Einschränkungen (Migräne, Epilepsie)

**Beispiel:**
- Stripe: Anmeldung Fehler (Anmeldefeld wackelt horizontal)
- An/Ausschalter

**Design Systeme:**
- Material Design: Bewegung als zentrales Gestaltungsmittel (Transitions, Ladeindikatoren, expressive Motion)
- Carbon (IBM): Bewegung nur wenn es sinnvoll ist/Problem löst/Verstehen des Nutzers verbessert (Evaluation Checklist für Motion), interaktive Elemente meist ohne Bewegung
- Apple HIG: Empfiehlt explizit mehrere Wege um Feedback zu kommunizieren

**Endgeräte:**
- Tritt bei Smartphone besonders häufig auf, weil kein Hover Zustand vorhanden ist
- Bei größeren Bildschirmen, größere Bewegungen, Problem wird deutlicher wahrgenommen als auf dem Desktop
- Bei assistiven Technologien verliert Bewegung als Feedback häufig seine Funktion (Screenreader, Tastaturfokus)


## Inhalte erscheinen nur temporär 
**Beobachtungen:** 
- Inhalte erscheinen nur bei Hover/Fokus oder auf anderem automatischen Auslöser
- Verschwinden nach bestimmter Zeit/Auslöser wieder (Hover Ende/Klick)
- Inhalte teilweise nicht wieder einsehbar

**Problem:** 
- Inhalte teilweise an eine Interaktionsform gebunden (Hover/Tastatursteuerung)
- Information nicht persistent
- Wenn Info in passendem Moment von Nutzer verarbeitet, dann weg

**Hauptsächlich problematisch für:**
- Kognitiv eingeschränkte Nutzer
- Menschen, die viel Tastatursteuerung nutzen (bei Ungleichheit von Hover und Fokus)

**Beispiel:**
- Spotify: Navigationsleiste Erklärungen

**Design Systeme:**
- Material Design: Temporare Inhalte nicht explizit thematisiert
- Carbon (IBM): In den IBM Accessibility Requirements vorgegeben (Timing Adjustable 2.2.1, Content on Hover or Focus 1.4.13)
- Apple HIG: Zeitlich begrenzte Elemente/Informationen sollen minimiert werden, am besten manueller Schalter

**Endgeräte:**
- Tritt beim Desktop besonders häufig auf, weil Hover- sowie Fokuszustände verfügbar sind, Zusatzinformationen häufig an Hover gekoppelt
- Auf Smartphone wird Problem deutlicher weil Hover als Auslöser wegfällt, deswegen durch andere Gesten ersetzt, die zu einem schwierigeren Wiederfinden, der Informationen führt
- Bei assistiven Technologien verliert Funktion ihre Wirkung komplett, da Screenreader Zeit zum Vorlesen braucht und Infos über DOM zugänglich sein müssen


## Mehrere Effekte gleichzeitig 
**Beobachtungen:**
- Bei Zustandänderung passiert viel gleichzeitig
- Hintergrund verändert sich
- Größe des Elements
- Kontraste/Schatten
- Eventuell noch zusätzliche Informationen/Elemente

**Probleme:** 
- Blickfang nicht eindeutig 
- Durch viel Bewegung und Veränderung wird beim Nutzer eine Überforderung ausgelöst
- Nutzer war nicht auf viel Bewegung vorbereitet, mögliches Unwohlsein (s.o.)

**Hauptsächlich problematisch für:**
- Kognitiv eingeschränkte Nutzer
- Vestibulär eingeschränkte Nutzer

**Beispiel:**
- Stripe: Cards Vorschau (Hintergrund + Größe + Zusätzlicher Link)
- Awwwards: Suchleiste Dropdown Menu öffnet sich (Großes Feld erscheint + Nicht alle Nivigationselemente mehr sichbar + Sucheingabe vergrößert sich + eigentlicher Inhalt wird dunkler) + passiert alles relativ schnell

**Design Systeme:**
- Material Design: Nicht aufgeführt
- Carbon (IBM): Sehr indirekt, nicht explizit erwähnt. IBMs Accessibility Guidelines berufen sich stark auf WCAG 2.2, Problem hier aber auch nur indirekt adressiert (Pause, Stop, Hide)
- Apple HIG: Keep actions simple and intuitive. Vor Überforderung durch zu viel Bewegung wird explizit gewarnt, dabei wird sich allerdings nur auf Bewegung bezogen, nicht auf zu viele Effekte generell

**Endgeräte:**
- Bei Desktop häufig problematisch weil Rückmeldungen "üppiger" gestaltet werden können
- Auf Smartphone noch deutlicher wahrgenommen, weil Animationen etc. auf kleiner Fläche deutlicher wahrgenommen
- Bei assistiven Technologien kein Problem, da Effekte häufig nicht wahrgenommen werden können


## Unerwartete Layout oder Positionswechsel
**Beobachtungen:** 
- Bei Zustandsänderung ändert sich Layout, Postition oder Größe einzelner Elemente
- Elemente verschwinden teilweise komplett/sind nicht mehr sichtbar oder klickbar
- Zeitlich meist schneller Übergang

**Probleme:**
- Zeitlich schneller Übergang lässt dem Nutzer eventuell nicht genug Zeit sich zu orientieren, was wo hin rutscht
- Navigation nicht mehr gleich wie vorher, Nutzer hatte sich daran gewöhnt
- Nutzer findet sich nicht mehr zurecht

**Hauptsächlich problematisch für:**
- Kognitiv eingeschränkte Nutzer
- Vestibulär eingeschränkte Nutzer

**Beispiele:**
- Awwwards: Suchleiste Dropdown Menu öffnet sich (Großes Feld erscheint + Nicht alle Nivigationselemente mehr sichbar + Sucheingabe vergrößert sich + eigentlicher Inhalt wird dunkler) + passiert alles relativ schnell

**Design Systeme:**
- Material Design: Keine expliziten Erwähnungen gefunden
- Carbon (IBM): Nur sehr indirekt erwähnt: Pattern repetition where appropriate is essential to reduce cognitive load, lässt drauf schließen, dass man Layout nicht plötzlich verändern sollte, bei Übergängen mit Layoutwechsel aufpassen, dass gleiche Elemente deutlich werden
- Apple HIG: TBD

**Endgeräte:**
- Besonders problematisch bei Desktopnutzern, weil mehrere Triggermöglichnkeiten und Spielraum (Bildschirmplatz) für Layoutänderungen vorhanden
- Größere Bildschirme verstärken Problem
- Bei assistiven Technologien Probleme durch Layoutänderung und Fokusreihenfolge


## Fehlende Adaptivität (Reduced Motion etc.)
**Beobachtungen:**
- Webseiten häufig nicht individuell anpassbar
- Keine Reduced Motion Funktion
- Erklärungen zur Barrierefreiheit vorhanden, Einstellungen fehlen

**Probleme:** 
- Menschen haben keine alternativen Möglichkeiten um auf Informationen zuzugreifen
- Sind auf Hilfsmöglichkeiten angewiesen
- Unerwartete Bewegungen oder Änderungen können weiterhin auftreten

**Hauptsächlich problematisch für:**
- Alle betroffen

**Beispiele:**
- ServicePortal Berlin: Erklärung zu Barrierefreiheit sagt, dass Seite nur teilweise barrierefrei ist

**Design Systeme:**
- Material Design: Keine expliziten Hinweise auf Reduced Motion oder adaptive Bewegungsreduktion
- Carbon (IBM): Reduced Motion wird erwähnt und empfohlen, jedoch nicht systematisch oder verbindlich ausgearbeitet
- Apple HIG: Reduced Motion ist an systemweite Einstellungen gekoppelt, Apps sollen sich explizit anpassen (Let people cancel motion.)

**Endgeräte:**
- Auf Smartphone besonders häufig zu sehen, Nutzer wenig Kontrolle über Interface Einstellungen
- Bei assistiven Technologien (besonders Screenreader) wird das Problem irrelevant, da Bewegung nicht wahrgenommen wird