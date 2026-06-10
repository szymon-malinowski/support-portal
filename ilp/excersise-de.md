# Individuelle Learning Phase: Routing-Grundlagen mit TanStack Router in React 19

## Dein Ziel

Du baust eine kleine React-19-SPA mit TanStack Router auf und richtest ein funktionierendes, code-basiertes Routing ein. Am Ende hast du:

- TanStack Router in ein React-Projekt eingebunden
- eine Root Route mit Layout erstellt
- mehrere einfache Routen definiert
- einen Route Tree aufgebaut
- den Unterschied zwischen code-based und file-based Routing an deinem Projekt nachvollzogen

## Das brauchst du

- Node.js und npm
- ein React-19-Projekt, z. B. mit Vite
- einen Editor
- einen Browser
- Internetzugang für Paketinstallation und Dokumentation
- optional: Git für Zwischensicherungen

## Zeitplanung

- 0–15 Min.: Projekt vorbereiten und TanStack Router installieren
- 15–35 Min.: Root Route und Router-Grundkonfiguration erstellen
- 35–60 Min.: Einfache Routen anlegen und im Browser testen
- 60–85 Min.: Route Tree erweitern und Layout mit Navigation verbessern
- 85–100 Min.: file-based vs. code-based Routing an deinem Projekt skizzieren
- 100–120 Min.: Erweiterungsaufgaben oder Aufräumen, Prüfen, Reflektieren

## Basis-Aufgaben

### Aufgabe 1:

Projektstart und Routing-Paket vorbereiten  
**Ziel:** Du schaffst eine saubere Ausgangsbasis für dein Routing-Beispiel.  

**Arbeitsauftrag:**  
Erstelle ein neues React-19-Projekt oder verwende ein leeres vorhandenes Projekt. Installiere TanStack Router und starte die Anwendung lokal. Lege eine kleine Beispiel-Idee für deine SPA fest, z. B. „Support-Portal“, „Kursübersicht“ oder „Mini-Dashboard“.  
Lege außerdem eine sinnvolle Grundstruktur im `src`-Ordner an, damit du Routen und Komponenten übersichtlich ablegen kannst.  

**Erwartetes Ergebnis / Soll-Zustand:**  
Dein React-Projekt läuft lokal fehlerfrei, TanStack Router ist installiert und du hast eine klare Projektstruktur für die nächsten Aufgaben.

### Aufgabe 2:

Root Route und Router einrichten  
**Ziel:** Du verstehst die Rolle von `createRootRoute` und `createRouter` und bindest den Router korrekt ein.  

**Arbeitsauftrag:**  
Erstelle eine Root Route mit einem gemeinsamen Layout. Dieses Layout soll mindestens enthalten:

- eine Überschrift für deine SPA
- eine einfache Navigation
- einen Bereich für den Seiteninhalt

Richte danach den Router mit `createRouter` ein und binde ihn in den Einstieg deiner React-Anwendung ein. Achte darauf, dass deine App nicht mehr nur eine einzelne Komponente rendert, sondern über den Router läuft.  

**Erwartetes Ergebnis / Soll-Zustand:**  
Deine Anwendung verwendet TanStack Router als zentrales Routing-System. Du hast eine Root Route und der gerenderte Inhalt wird innerhalb eines gemeinsamen Layouts angezeigt.

### Aufgabe 3:

Einfache Routen definieren  
**Ziel:** Du legst mehrere einfache Seiten an und verbindest sie über den Router.  

**Arbeitsauftrag:**  
Erstelle mindestens drei einfache Routen, zum Beispiel:

- `/` für Start
- `/ueber-uns` oder `/about`
- `/kontakt` oder `/support`

Lege für jede Route eine eigene React-Komponente an. Füge in jede Seite einen klar erkennbaren Inhalt ein, damit du beim Navigieren sofort siehst, welche Route aktiv ist. Verknüpfe die Seiten über deine Navigation.  

**Erwartetes Ergebnis / Soll-Zustand:**  
Du kannst zwischen mindestens drei Seiten navigieren, ohne dass die Anwendung neu geladen wird. Jede Route zeigt ihren eigenen Inhalt innerhalb des Root-Layouts.

### Aufgabe 4:

Einen Route Tree aufbauen  
**Ziel:** Du setzt die Grundidee eines Route Trees praktisch um.  

**Arbeitsauftrag:**  
Erweitere deine Anwendung um einen kleinen Unterbereich mit gemeinsamer Struktur, z. B. einen Bereich „Konto“, „Hilfe“ oder „Kurse“.  
Lege dafür eine übergeordnete Route und mindestens zwei untergeordnete Routen an, zum Beispiel:

- `/hilfe`
- `/hilfe/faq`
- `/hilfe/kontakt`

oder

- `/konto`
- `/konto/profil`
- `/konto/einstellungen`

Achte darauf, dass du die Parent-Child-Beziehung in deiner Router-Konfiguration sauber abbildest. Stelle den Bereich so dar, dass du den Aufbau des Route Trees in deinem Code klar erkennen kannst.  

**Erwartetes Ergebnis / Soll-Zustand:**  
Dein Routing enthält nicht nur einzelne Seiten, sondern auch einen logisch aufgebauten Route Tree mit einer übergeordneten Route und mindestens zwei Child-Routen.

### Aufgabe 5:

Routing-Konzept sichtbar machen  
**Ziel:** Du festigst dein Verständnis für code-based und file-based Routing anhand deines eigenen Projekts.  

**Arbeitsauftrag:**  
Nutze dein aktuelles, code-basiertes Routing als Ausgangspunkt und erstelle zusätzlich eine kurze Skizze in einer Datei wie `README.md` oder `routing-notizen.md`:

- Welche Routen hast du aktuell im Code definiert?
- Wie würde eine mögliche file-based Ordnerstruktur für dieselben Routen aussehen?
- Welche Teile deiner aktuellen Konfiguration gehören zur Root Route?
- Wo erkennst du den Route Tree in deinem Projekt?

Halte deine Skizze knapp, aber konkret an deinem aktuellen Code festgemacht.  

**Erwartetes Ergebnis / Soll-Zustand:**  
Du hast eine nachvollziehbare, projektbezogene Übersicht, wie dein code-basiertes Routing aufgebaut ist und wie dieselbe Struktur file-basiert aussehen könnte.

## Erweiterungsaufgaben

### Erweiterungsaufgabe 1: Aktive Navigation hervorheben

**Ziel:** Du machst die Navigation benutzerfreundlicher.  

**Arbeitsauftrag:**  
Erweitere deine Navigation so, dass der aktuell aktive Menüpunkt deutlich erkennbar ist. Nutze dafür die Möglichkeiten von TanStack Router oder eine passende Logik in deinen Navigations-Links.  

**Erwartetes Ergebnis / Soll-Zustand:**  
Beim Wechsel zwischen den Routen ist immer sichtbar, welche Seite gerade aktiv ist.

### Erweiterungsaufgabe 2: Zusätzliche Layout-Route für einen Teilbereich

**Ziel:** Du vertiefst den Umgang mit gemeinsamen Layouts innerhalb eines Route Trees.  

**Arbeitsauftrag:**  
Baue für deinen Unterbereich aus Aufgabe 4 ein eigenes Teil-Layout, z. B. mit einer Bereichsüberschrift, Unter-Navigation oder einem Infobereich. Dieses Layout soll nur innerhalb dieses Bereichs erscheinen, nicht global in der ganzen App.  

**Erwartetes Ergebnis / Soll-Zustand:**  
Ein Teil deiner Anwendung besitzt ein eigenes verschachteltes Layout, das nur für die zugehörigen Child-Routen verwendet wird.

### Erweiterungsaufgabe 3: Fehlerhafte Route abfangen

**Ziel:** Du verbesserst die Nutzerführung bei ungültigen URLs.  

**Arbeitsauftrag:**  
Ergänze eine einfache „Nicht gefunden“-Seite oder eine vergleichbare Fallback-Lösung für Pfade, die in deinem Projekt nicht existieren. Teste anschließend bewusst eine falsche URL im Browser.  

**Erwartetes Ergebnis / Soll-Zustand:**  
Bei einer ungültigen Route landet die Anwendung nicht in einem unklaren Zustand, sondern zeigt eine erkennbare Rückmeldung an.

## Wichtige Hinweise

- Arbeite in den Basis-Aufgaben bewusst mit code-based Routing.
- Teste nach jeder Aufgabe direkt im Browser, ob Navigation und Anzeige wie erwartet funktionieren.
- Halte deine Routen-Namen und Pfade konsistent.
- Wenn du Fehler bekommst, prüfe zuerst:
  - ob der Router korrekt eingebunden ist
  - ob Parent-Child-Beziehungen richtig gesetzt sind
  - ob dein Layout einen Bereich für untergeordnete Inhalte enthält
- Nutze kurze Zwischenstände, z. B. per Git-Commit oder durch Kopien funktionierender Dateien.
- Wenn du schneller fertig bist, bearbeite die Erweiterungsaufgaben in der angegebenen Reihenfolge.

## Reflexionsfragen

- Wofür brauchst du Routing in einer Single Page Application?
- Welche Aufgabe übernimmt `createRootRoute` in deinem Projekt?
- Welche Aufgabe übernimmt `createRouter`?
- Wo siehst du den Route Tree in deiner Anwendung konkret?
- Was war beim Aufbau der Parent-Child-Routen am wichtigsten?
- Wann wäre code-based Routing für dich sinnvoll?
- Wann könnte file-based Routing für dich praktischer sein?

---