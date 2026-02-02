Eine Anforderung (Requirement) ist nach **IEEE 610.12-1990** definiert als: <br>
(1) Eine Bedingung oder Fähigkeit, die von einer Person zur **Lösung eines Problems oder zur Erreichung eines Ziels benötigt** wird. <br>
(2) Eine Bedingung oder Fähigkeit, die eine Software erfüllen oder besitzen muss, um einen **Vertrag**, eine **Norm** oder ein anderes, **formell bestimmtes Dokument** zu erfüllen. <br>
(3) Eine **dokumentierte Darstellung einer Bedingung oder Fähigkeit** wie in (1) oder (2).

**Anforderungen werden häufig unterschieden in:**
- Funktionale Anforderungen
- Organisationale Anforderungen
- Qualitative (nicht-funktionale) Anforderungen

## Funktionale Anforderungen
- Das System muss/sollte fähig sein/die Möglichkeit bieten, Musik abzuspielen.
- Das System muss typische Mikrobarrieren und ihre möglichen Barrieren aufzeigen können.
- Das System muss die erarbeiteten Gestaltungsprinzipien anzeigen.
- Das System muss fähig sein, gute (barrierefreie) Beispiele für die Gestaltungsprinzipien anzuzeigen.
- Das System muss fähig sein, schlechte Beispiele anzuzeigen.
- Das System muss fähig sein, Erklärungen und Ausführungen zu den einzelnen Gestaltungsprinzipien zu bieten (Verschiedene Endgeräte, Problematik, Design Systeme).
- Das System muss die Möglichkeit bieten, Animationen zu stoppen.
- Das System muss die Möglichkeit bieten, mit guten und schlechten Beispiel-Mikrointeraktionen zu interagieren, um zu verdeutlichen wo Probleme liegen und wie diese gelöst werden können.
- Das System sollte die Möglichkeit bieten, sich dem Nutzer anzupassen (Schriftgröße, Reduced Motion etc.).
- Das System sollte die Möglichkeit bieten, Bewegungen zu reduzieren (Reduced Motion Option).
- Das System sollte die Möglichkeit bieten, die Nutzergruppen mit unterschiedlichen Einschränkungen anzuzeigen.
- Das System sollte die Möglichkeit bieten, Quellen/Literatur einzusehen.
- Das System sollte dem Nutzer zu verstehen geben, dass die Beispiele zwar funktional aussehen, jedoch keine wirklichen Funktionen haben.

## Nicht-Funktionale Anforderungen
- **Das System sollte sich per Tastatur steuern lassen können.** <br>
Das System muss vollständig per Tastatur bedienbar sein. Alle interaktiven Funktionen müssen ohne Maus ausschließlich über die Tastatur erreichbar, ausführbar und logisch fokussierbar sein.
- **Das System muss den Tastaturfokus visuell deutlich hervorheben. ** <br>
Der Fokusindikator muss sich visuell vom Hintergrund abheben (z. B. Kontrast ≥ 3:1), mindestens 2px breit sein und bei jedem fokussierbaren Element klar sichtbar sein.
- **Das System sollte interaktive Bedienelemente mit einer Mindestgröße von 24×24 CSS-Pixeln darstellen. ** <br>
Alle Buttons und klickbaren Elemente müssen im Browser mindestens 24×24 px groß sein (gemessen mit DevTools)
- **Das System sollte kompatibel für die Nutzung eines Screenreaders sein.** <br>
Das System muss vollständig per Tastatur bedienbar sein. Alle interaktiven Funktionen müssen ohne Maus ausschließlich über die Tastatur erreichbar, ausführbar und logisch fokussierbar sein.
- **Das System muss fokussierte Elemente sichtbar darstellen und darf sie nicht durch andere Inhalte verdecken.** <br>
Fokussierte Elemente dürfen nicht durch andere Inhalte, Overlays oder Animationen verdeckt werden und müssen jederzeit eindeutig identifizierbar sein.
- **Das System sollte für alle interaktiven Elemente semantisch korrekte HTML-Tags verwenden (z. B. `<button>` statt `<div>`).** <br>
100 % aller interaktiven Bedienelemente im Code verwenden semantisch richtige HTML-Rollen – überprüfbar durch WCAG-Validator (z. B. WAVE oder axe DevTools).
- **Das System sollte Warnungen vor intensiven Bewegungs- oder blitzartigen Sequenzen anzeigen und die Möglichkeit bieten, diese auszuschalten.** <br>
Bewegungsbasierte Rückmeldungen dürfen nicht die einzige Informationsquelle darstellen.

## Quellen 
- IEEE. (1990). IEEE Standard Glossary of Software Engineering Terminology. Institute of Electrical and Electronics Engineers. https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=159342
- Rupp, C. (2014). Requirements-Engineering und -Management: Aus der Praxis von klassisch bis agil (1. Aufl.). Hanser.