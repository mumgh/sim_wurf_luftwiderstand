# Schräger Wurf – Stroboskopaufnahme

Interaktive Physiksimulation (FOS 11 Technik) für iPad und Browser.

Einstellbar sind Abwurfgeschwindigkeit v₀, Abwurfwinkel α (−90° … 90°), Abwurfhöhe y₀,
Ortsfaktor g und Blitzabstand Δt. Die Diagramme sind nach horizontaler Bewegung
(gleichförmig) und vertikaler Bewegung (senkrechter Wurf) getrennt angeordnet.
Mit „Bahn merken“ bleiben bis zu acht Bahnen gestrichelt zum Vergleich stehen
(z. B. 30°, 45° und 60° bei gleichem v₀).

### Luftwiderstand

Über „Luftwiderstand (roter Ball) – Körper“ wird zusätzlich die Bewegung mit Luftwiderstand
(F = ½·c_w·ρ·A·v², c_w = 0,45) im selben Bild gezeigt: **gelber Ball ohne, roter Ball mit
Luftwiderstand**. Zur Auswahl stehen Körper von stark gebremst (Strandball, Tischtennisball)
bis kaum gebremst (Kugelstoßkugel). Die Bahn wird numerisch berechnet (Runge-Kutta, Schrittweite 2 ms).
Diagramme, Messwerttabelle und Ergebnisse zeigen beide Bewegungen. Die Luftdichte hängt vom
gewählten Himmelskörper ab (Mond: keine Luft → beide Bahnen gleich).

## Veröffentlichen mit GitHub Pages

1. Neues öffentliches Repository auf github.com anlegen, z. B. `schraeger-wurf`.
2. Alle Dateien dieses Ordners hochladen („Add file → Upload files“).
3. Settings → Pages → Source: „Deploy from a branch“, Branch `main`, Ordner `/ (root)` → Save.
4. Nach ca. 1 Minute ist die Seite erreichbar unter
   `https://<benutzername>.github.io/schraeger-wurf/`

Diesen Link teilt die Lehrkraft in Teams.

## Auf dem iPad offline nutzen

Link in Safari öffnen → Teilen → „Zum Home-Bildschirm“.
Danach startet die Simulation wie eine App und funktioniert auch ohne Internet.

## Änderungen veröffentlichen

Nach jeder Änderung an `index.html` in `sw.js` die Versionsnummer erhöhen
(`schraeger-wurf-v1` → `-v2`), sonst zeigen bereits installierte iPads weiter die alte Fassung.
Die neue Fassung erscheint beim übernächsten Öffnen mit Internetverbindung.
