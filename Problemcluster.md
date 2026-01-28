Im Folgenden werden die unterschiedlichen Problemcluster aufgeführt, die zu den häufigsten Barrieren auf Webseiten führen (im Bezug auf Mikrointeraktionen). Zu jedem Problem werden die Aspekte Beobachtungen, Beispiele und Probleme betrachtet. Außerdem werden die Nutzergruppen aufgeführt, die vom jeweiligen Problem besonders betroffen sind.

## Rückmeldung nur über einen visuellen „Kanal“: Farbe, Kontrast 
**Beobachtungen:**
- Rückmeldung bei Hover nur über Farbe oder Kontrast deutlich
- Element bleibt ansonsten gleich, keine Veränderung in Textdicke, Größe, Unterstrichen etc.
- Rückmeldung teilweise über Verringerung des Kontrasts

**Beispiel:**
- Stripe: Navigationsleiste Items (Hover: Verringerung Kontrast)
- Stripe: Links bei Hover werden dunkler
- Google: Buttons ändern Farbe bei Hover
- Amazon: Button (Warenkorb) ändert bei Hover fast unmerklich Farbe

**Problem:**
- Nicht für alle erkennbar
- Bei Verringerung des Kontrasts wird Element weniger erkenntlich/verschwindet aus Sicht des Nutzers evtl.
- Rückmeldung ist dafür da, dem Nutzer zu verdeutlichen, dass mit dem Element interagiert werden kann
- Ohne Rückmeldung ist Nutzer möglicherweise nicht klar, dass es ein aktives, klickbares Element ist - Element somit nicht mehr zugängig

**Hauptsächlich problematisch für:**
- Visuell eingeschränkte Menschen (besonders Farbenblindheit)
- Kognitiv eingeschränkte Menschen


## Hover und Fokus visuell/funktionell nicht gleichwertig
**Beobachtungen:** 
- Bei Hover werden zusätzliche Informationen eingeblendet (Pop Up)
- Bei Fokus (Tastatursteuerung) Informationen nicht angezeigt, obwohl funktionell gleiche Ebene
- Bei Hover häufig Unterschiede in Textdicke, Kontrast, Unterstrichen
- Bei Tastatursteuerung meist nur Fokusumrandung

**Beispiel:**
- Stripe: Hover und Fokus von Buttons unterscheidet sich stark

**Problem:**
- Bei Tastatursteuerung fehlen Informationen
- Nicht gleichwertiger Zugang 
- Obwohl funktionell gleiche Ebene, wird unterschiedlich dargestellt -> Nutzer kann evtl. durch unterschiedliche Darstellungsarten nicht einschätzen, dass eigentlich die gleiche Funktionalität besteht

**Hauptsächlich problematisch für:** 
- Nutzer, die viel Tastatursteuerung nutzen 
- Motorisch eingeschränkte Menschen
- Altersbedingte motorische Einschränkungen


## Fokus suggeriert Interaktion, wo keine vorhanden ist
**Beobachtung:** 
- Elemente lassen sich mit Tastatursteuerung fokussieren, sind aber nicht klickbar
- Handelt sich häufig um divs/navs 
- Bei Klick passiert nichts

**Beispiele:** 
- Framer: Navigationsleiste Items haben Fokusumrandung, aber sind selbst nicht klickbar, Dropdown Menü über Tastatursteuerung nicht zugänglich
- (Seite): Buttons doppelt fokussierter

**Probleme:** 
- Dem Nutzer wird Interaktionsmöglichkeit suggeriert
- Verwirrung wenn keine Rückmeldung kommt/keine Interaktion ausgelöst wurde
- Bruch zwischen Erwartung und Funktionalität

**Hauptsächlich problematisch für:** 
- Kognitiv eingeschränkte Nutzer


## Bewegung als Teil (oder gesamte) Rückmeldung 
**Beobachtungen:** 
- Bei Zustandsänderung (z.B. Fehler) bewegt sich Element, um Rückmeldung zu senden
- Bewegung ist nicht optional, kann nicht ausgestellt werden
- Bewegung kommt ohne Vorwarnung 

**Beispiel:**
- Stripe: Anmeldung Fehler (Anmeldefeld wackelt horizontal)
- An/Ausschalter

**Problem:** 
- Bewegung kann bei beeinträchtigten Menschen zu Unwohlsein (Übelkeit, Schwindel etc.) führen
- Wenn Bewegung ohne Vorwarnung erscheint, kann sich Nutzer nicht vorbereiten oder Bewegung ausschalten
- Ohne Möglichkeit Bewegung auszuschalten wird Nutzung der Webanwendung unangenehm/unmöglich für Eingeschränkte

**Hauptsächlich problematisch für:**
- Vestibulär eingeschränkte Menschen
- Neurologische Einschränkungen (Migräne, Epilepsie)


## Inhalte erscheinen nur temporär 
**Beobachtungen:** 
- Inhalte erscheinen nur bei Hover/Fokus oder auf anderem automatischen Auslöser
- Verschwinden nach bestimmter Zeit/Auslöser wieder (Hover Ende/Klick)
- Inhalte teilweise nicht wieder einsehbar

**Beispiel:**
- Spotify: Navigationsleiste Erklärungen

**Problem:** 
- Inhalte teilweise an eine Interaktionsform gebunden (Hover/Tastatursteuerung)
- Information nicht persistent
- Wenn Info in passendem Moment von Nutzer verarbeitet, dann weg

**Hauptsächlich problematisch für:**
- Kognitiv eingeschränkte Nutzer
- Menschen, die viel Tastatursteuerung nutzen (bei Ungleichheit von Hover und Fokus)


## Mehrere Effekte gleichzeitig 
**Beobachtungen:**
- Bei Zustandänderung passiert viel gleichzeitig
- Hintergrund verändert sich
- Größe des Elements
- Kontraste/Schatten
- Eventuell noch zusätzliche Informationen/Elemente

**Beispiel:**
- Stripe: Cards Vorschau (Hintergrund + Größe + Zusätzlicher Link)
- Awwwards: Suchleiste Dropdown Menu öffnet sich (Großes Feld erscheint + Nicht alle Nivigationselemente mehr sichbar + Sucheingabe vergrößert sich + eigentlicher Inhalt wird dunkler) + passiert alles relativ schnell

**Probleme:** 
- Blickfang nicht eindeutig 
- Durch viel Bewegung und Veränderung wird beim Nutzer eine Überforderung ausgelöst
- Nutzer war nicht auf viel Bewegung vorbereitet, mögliches Unwohlsein (s.o.)

**Hauptsächlich problematisch für:**
- Kognitiv eingeschränkte Nutzer
- Vestibulär eingeschränkte Nutzer


## Unerwartete Layout oder Positionswechsel
**Beobachtungen:** 
- Bei Zustandsänderung ändert sich Layout, Postition oder Größe einzelner Elemente
- Elemente verschwinden teilweise komplett/sind nicht mehr sichtbar oder klickbar
- Zeitlich meist schneller Übergang

**Beispiele:**
- Awwwards: Suchleiste Dropdown Menu öffnet sich (Großes Feld erscheint + Nicht alle Nivigationselemente mehr sichbar + Sucheingabe vergrößert sich + eigentlicher Inhalt wird dunkler) + passiert alles relativ schnell

**Probleme:**
- Zeitlich schneller Übergang lässt dem Nutzer eventuell nicht genug Zeit sich zu orientieren, was wo hin rutscht
- Navigation nicht mehr gleich wie vorher, Nutzer hatte sich daran gewöhnt
- Nutzer findet sich nicht mehr zurecht

**Hauptsächlich problematisch für:**
- Kognitiv eingeschränkte Nutzer
- Vestibulär eingeschränkte Nutzer


## Fehlende Adaptivität (Reduced Motion etc.)
**Beobachtungen:**
- Webseiten häufig nicht individuell anpassbar
- Keine Reduced Motion Funktion
- Erklärungen zur Barrierefreiheit vorhanden, Einstellungen fehlen

**Beispiele:**
- ServicePortal Berlin: Erklärung zu Barrierefreiheit sagt, dass Seite nur teilweise barrierefrei ist

**Probleme:** 
- Menschen haben keine alternativen Möglichkeiten um auf Informationen zuzugreifen
- Sind auf Hilfsmöglichkeiten angewiesen
- Unerwartete Bewegungen oder Änderungen können weiterhin auftreten

**Hauptsächlich problematisch für:**
- Alle betroffen
