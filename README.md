# Minecraft Boundless

Mit Minecraft Boundless 1.22.0 installierst du Modpacks und startest Minecraft Java direkt. Der offizielle Launcher kann geschlossen bleiben. Du benötigst Windows 10 oder 11 (x64), .NET Framework 4.8, Internet und zum Spielen ein Microsoft-Konto mit Zugriff auf Minecraft Java Edition.

## Eigener Spielordner

Minecraft Boundless speichert seine Daten unter **%APPDATA%\Boundless**. Der Unterordner **Minecraft** enthält die Spieldaten. Eine leere Instanzliste beim Umstieg ist normal. Die bisherigen Welten, Mods und Profile bleiben an ihrem alten Ort.

Unter **Ordner → Bisherige .minecraft → Ordner verwenden** kannst du deine frühere Installation auswählen. Ab dann liest und speichert Minecraft Boundless Spieldaten dort. Über **Standardordner → Ordner verwenden** wechselst du zurück. Dateien werden beim Wechsel weder kopiert noch gelöscht.

## Konto prüfen und spielen

1. Entpacke das Windows-Paket aus dem [aktuellen Release](https://github.com/minecaftrust/rust/releases/latest) und öffne **Boundless.exe**.
2. Über **Startmenü → Konto prüfen** kannst du unabhängig von einer Instanz dein Minecraft-Java-Profil bei Microsoft prüfen. Die Prüfung startet weder das Spiel noch eine Installation und unterscheidet Kauf und Abonnement nicht. Bestätige nur deine eigene Anmeldung und teile den Code mit niemandem.
3. Beim Umstieg von 1.9.x ist eine neue Anmeldung nötig. Ohne Häkchen endet die Anmeldung beim Schließen von Minecraft Boundless. Nur mit **Auf diesem PC angemeldet bleiben** speichert Minecraft Boundless die Sitzung für weitere Starts mit dem Windows-Benutzerschutz. Du kannst sie mit **Konto trennen** entfernen.
4. Ziehe eine ZIP- oder .mrpack-Datei auf **Instanzen** oder wähle sie über **Neue Instanz** aus. Minecraft Boundless erkennt die Spielversion und den Modloader und startet die Installation. Fehlende Spieldateien, Java und Bibliotheken lädt es bei Bedarf herunter. Erst mit **Spielen** startet Minecraft.

## Modpacks erneut importieren

Eine ZIP- oder .mrpack-Datei kann erneut importiert werden, auch wenn ein alter Instanzordner fehlt. Der Launcher vergibt bei Namenskonflikten automatisch den nächsten freien Zusatz wie (2) oder (3). Vorhandene Einträge bleiben erhalten. Passende Mod-, Ressourcen- und Shaderarchive aus dem gewählten Spielordner und seinen verfügbaren Instanzen werden bei identischer Größe und SHA-512-Prüfsumme wiederverwendet.

Seit 1.22.0 lädt der Launcher bis zu sechs Dateien gleichzeitig und wiederholt unterbrochene Downloads automatisch. Scheitert ein Import trotzdem, bleiben fertige Dateien bis zu 14 Tage unter **%APPDATA%\Boundless\Downloads** gespeichert. Mit **Erneut versuchen** lädt der Launcher nur die fehlenden Dateien. Nach einem erfolgreichen Import wird der Zwischenspeicher geleert.

## Java 21 für Installation, Spielstart und Grafik

Unter **Ordner → Java-Laufzeit** siehst du die erkannte Version und den Pfad. Boundless sucht in den eigenen Laufzeiten, in bekannten Launcher- und Java-Ordnern, den Windows-Installationsdaten und unter anderem in JAVA_HOME und PATH. Für Java-21-Instanzen verwendet Boundless dieselbe geprüfte x64-Laufzeit für Installation, Direktstart und Grafiktest. Eine ältere Java-Version im Suchpfad blockiert die Suche nach Version 21 nicht.

Mit **Java 21 wählen** kannst du bei Bedarf im bin-Ordner einer vollständigen lokalen Java-21-Installation java.exe oder javaw.exe auswählen. **Automatisch suchen** entfernt die manuelle Auswahl. Spiele für andere Java-Versionen behalten ihre jeweilige Laufzeit. Java 8, 17 oder 25 allein erfüllt die Anforderung für die Java-21-Grafiktests nicht.

## Grafik speichern und wiederherstellen

Auf der Startseite stehen die aktive Instanz und der Grafikmodus zusammen. Von dort erreichst du die Grafikeinstellungen, Instanzen, Mods und Welten direkt.

1. Starte die gewünschte Instanz einmal, beende Minecraft und öffne **Spieleinstellungen → Grafik**. Bei unterstützten Direktstart-Instanzen findest du unter **Grafikmodus wechseln** die verfügbaren Grafik-APIs. Nach erfolgreicher Prüfung bleibt die Auswahl für diese Instanz gespeichert.
2. **Alles speichern** oder **Strg+S** speichert Monitor, Vollbildauswahl, Profil, FPS-Limit, Mod- und Shaderauswahl, ZGC und die Spielwerte des Grafikreiters zusammen. Ein neuer GPU-Test entfällt. Wenn du ein anderes Leistungsprofil wählst, prüfe die Vorschau und bestätige mit **Übernehmen**. Manuell geänderte Regler haben Vorrang. Beim Verlassen der Seite kannst du offene Änderungen speichern oder verwerfen.
3. **Vor jedem Direktstart wiederherstellen** ist zunächst ausgeschaltet. Schaltest du es ein und speicherst, merkt sich Boundless den aktuellen Stand. Bei späteren Direktstarts werden abweichende Grafikwerte der Instanz ersetzt. Das schließt unterstützte Einstellungen der ausgewählten Mods und von BSL ein. Nicht mehr verfügbare Bildschirmmodi und fehlende Mods werden übersprungen.
4. **Jetzt wiederherstellen** lädt die gespeicherten Werte, solange das Spiel geschlossen ist. Um die Vorgaben zu aktualisieren, speichere erneut. Um die automatische Wiederherstellung zu beenden, schalte sie aus und speichere. **GPU zurücksetzen** deaktiviert sie ebenfalls.

Diese Funktion gilt für den Grafikreiter bei Instanzen mit Grafikmodus-Auswahl. Ton, Steuerung, OptiFine und die zusätzlichen Rust-Effekte werden separat verwaltet.

## Persönliche Grafikprofile

Die Auswahl unter **Spieleinstellungen → Grafik → Mein Profil** wird pro Windows-Benutzer und Instanz lokal gespeichert. Jeder Spieler kann Monitor, Profil, FPS-Limit, Mod-Einstellungen, BSL-Schatten und ZGC selbst wählen. Bei DirectX 12 und Vulkan öffnet **Grafikmodus wechseln → Profilvorschau** den Profiltest. Erst **Übernehmen** speichert. Minecraft selbst liest die Spiel- und Mod-Einstellungen der jeweiligen Instanz. Wer einen Spielordner mit anderen teilt, teilt diese Dateien. Für voneinander unabhängige Spielwerte verwende getrennte Instanzen.

- **Automatisch** nutzt den Grafiktest. **Details**, **Ausgewogen** und **Leistung** wählen die Stufe direkt. Du kannst im Rahmen der ursprünglichen Werte wieder zu mehr Details wechseln.
- **Ruckler reduzieren** begrenzt die Simulationsdistanz auf höchstens sechs Chunks. Bei aktivierten Mod-Einstellungen begrenzt es außerdem die Fernsicht und die Zahl der Distant-Horizons-Threads auf ein bis drei, abhängig vom Prozessor. Die Fernsicht kann langsamer nachladen. Ausgehend von „Unverändert“ schlägt das Profil ein Monitorlimit von höchstens 60 FPS vor. Passe es bei Bedarf an. Monitorlimits senken nur höhere Bildraten, feste Werte setzen das Limit direkt.
- **Nur FPS und Java** überspringt den Grafiktest und lässt Grafikdetails, Auflösung und Mods unverändert.
- **Java 21 · ZGC** ist eine optionale Speicherbereinigung für den Direktstart mit mindestens 4096 MB RAM-Limit. Sie kann Speicherpausen verringern, aber auch zusätzliche Rechenleistung benötigen. Boundless prüft die gewählte Laufzeit und startet bei erkannten Konflikten mit dem Standardverfahren. Bei Problemen deaktiviere die Option über **Nur FPS und Java** und bestätige die Vorschau.

## DirectX 12 und Vulkan mit unveränderter Grafik

**Treiber automatisch abstimmen** ist für diese beiden Modi standardmäßig aktiv. Die Abstimmung läuft beim Direktstart ohne Rückfrage. Sie ändert keine Spiel- oder Moddateien. Auflösung, Sichtweite, FPS-Limit und Shader bleiben bestehen. So kannst du auch mit 3840 × 2160, BSL High und 32 Chunks spielen. Die tatsächlich erreichbare Bildrate hängt von Szene, Modpack und Hardware ab.

Unter **Spieleinstellungen → Grafik → Mein Profil** speichert **Meine Spielwerte** nur deine eigenen Änderungen. Bei einer neuen Grafikauswahl unter DirectX 12 oder Vulkan ist dieses Profil voreingestellt. Bereits gespeicherte Spielwerte und Profile bleiben erhalten. Eine zuvor eingeschaltete Wiederherstellung beim Start kann weiterhin Änderungen im Spiel überschreiben.

### Was der Treibertest macht

- Beim ersten Direktstart testet der Launcher die gespeicherte Zielauflösung und eine von der Sichtweite abhängige Anzahl an Zeichenaufträgen. Die Testszene verwendet Gelände, Texturen, Schatten, transparente Flächen und eine echte Bildausgabe in einem verdeckten Fenster. Sie lädt keine Welt. Ein Durchlauf misst 63 Bildintervalle nach dem Aufwärmen. Der gesamte Vergleich hat ein Zeitbudget von 20 Sekunden.
- DirectX 12 vergleicht den Standard mit zwei und drei gepufferten Bildern. Eine längere Warteschlange kann Eingaben verzögern. Vulkan vergleicht die automatische Wahl von Zink mit Deskriptorpuffern und verzögerter Bindung.
- Die Alternative muss in der Wiederholung auf derselben GPU identische Farb- und Tiefenproben liefern. Die Zeitgrenze für 95 % der Testbilder muss um mindestens 10 % sinken. Der Median darf höchstens 3 % und die mittlere Zeit höchstens 2 % steigen. Bei unklaren Ergebnissen bleibt der Treiberstandard aktiv. Die Auswahl betrifft nur den gestarteten Prozess.
- Das Ergebnis gilt lokal für höchstens 14 Tage pro Windows-Benutzer, Instanz und Grafikmodus. Eine andere erkannte GPU, Auflösung, Monitorfrequenz oder Sichtweite löst eine erneute Messung aus. Ein fehlgeschlagener Test blockiert den Spielstart nicht. Mit **GPU optimieren** kannst du den Test sofort wiederholen, etwa nach einem Treiberwechsel.
- Du kannst die Treiberautomatik jederzeit pro Grafikmodus ausschalten. Dann enden auch die lokalen Weltmessungen. Sie arbeitet unabhängig von der optionalen Rust-Grafik.

### Hinweis bei zu niedriger Bildrate

Seit 1.22.0 bewertet Boundless DirectX 12 und Vulkan anhand der letzten Weltmessung. Liegt der Durchschnitt unter 25 FPS oder dauern mehr als die Hälfte der Bilder länger als 50 ms, schlägt der Launcher nach dem Spiel einen anderen Modus vor. Das ist der schnellere gemessene Modus oder OpenGL. Der Vorschlag steht auch unter **Spieleinstellungen → Grafik**. Erst deine Bestätigung ändert die Auswahl.

### Bildzeiten in der Welt

Spiele unter NeoForge 1.21.1 mit aktiver Treiberautomatik mindestens 30 Sekunden ohne Menü und beende das Spiel normal. Vergleiche dieselbe Strecke mit demselben Shader und bereits geladenen Chunks. Startseite und Grafikbereich zeigen die letzte gültige Messung pro Instanz und Grafikmodus. Bei einem zu kurzen Lauf bleibt die vorige Zusammenfassung stehen.

Die Anzeige enthält Durchschnitts-FPS, die Zeitgrenze für 95 % der Bilder und die Zahl der Bilder über 50 ms. Auflösung und eingestellte Sichtweite erscheinen, wenn sie während der Messung eindeutig erfasst wurden. Die gemeldete Java-Speicherbereinigungszeit kann parallele Arbeit enthalten und erlaubt keinen direkten Rückschluss auf die Ursache eines Rucklers. Die Messung ignoriert Menüs, Fokusverlust, die ersten fünf Sekunden nach einer Pause und Unterbrechungen über zwei Sekunden. Sie benötigt mindestens zehn aktive Messsekunden. Alle Zahlen bleiben lokal.

## Optionale Profile für geringere Grafiklast

Wähle die folgenden Profile nur, wenn du zugunsten der Leistung Details reduzieren möchtest. Du findest die Vorschau unter **Grafikmodus wechseln → Profilvorschau**, bei OpenGL unter **GPU optimieren**. Prüfe die angezeigten Änderungen und bestätige mit **Übernehmen**.

- **FPS-Priorität** begrenzt die Sichtweite auf 6 und die Simulation auf 5 Chunks. Die optionalen Mod-Einstellungen reduzieren die Hintergrundarbeit von Sodium und Distant Horizons, die Fernsicht und die Darstellung entfernter Gleise und Züge. **BSL-Effekte reduzieren** deaktiviert bei BSL 10.1.1 unter anderem Echtzeitschatten, Reflexionen und volumetrische Wolken.
- **DX12 entlasten** begrenzt Sichtweite und Simulation auf 6 Chunks. Unter anderem lassen sich bei BSL 10.1.1 die Echtzeitschatten abschalten. Die automatische Treiberabstimmung funktioniert unabhängig davon.
- Mit **GPU zurücksetzen** kannst du die gespeicherten Grafikvorgaben zurücknehmen. Spätere Änderungen werden soweit möglich beibehalten.

## Profilvorschau und Bildschirmwahl

Der Test verwendet die Pixelauflösung des gewählten Monitors oder den passenden Minecraft-Vollbildmodus. Im Fenster zählt die gespeicherte Fenstergröße. Fehlt diese, dient der Monitor als Richtwert. Sehr große Testbilder werden auf höchstens 8192 × 4320 und 16,8 Millionen Pixel begrenzt. Die Zielgröße fließt trotzdem in die Bewertung ein. Die Monitorauswahl gilt für den Test und verschiebt das Spielfenster nicht.

Im Vollbild kannst du eine niedrigere Auflösung für Minecraft ausprobieren, wenn der Bildschirm einen passenden Modus mit gleicher Bildfrequenz und gleichem Seitenverhältnis unterstützt. Beispielsweise sinkt die Pixelzahl von 3840 × 2160 auf 2560 × 1440 um rund 56 %. Die Windows-Einstellungen bleiben unverändert. **Grafik vergleichen** misst nur. Zum Speichern wählst du **Alles speichern**.

Je nach Messung und bekannter Auflösung schlägt Boundless eines von vier Profilen vor. Es kann Sichtweite, Kreaturendarstellung, Partikel, Wolken und Biome-Übergänge anpassen. Bei aktivem Original-BSL 10.1.1 mit Iris können zusätzlich Schattenweite und Schattenauflösung sinken. Andere Shaderdateien, VSync, die Startoption der Rust-Grafik sowie die Grafik-API bleiben unverändert.

Bei aktivem Distant Horizons und Immersive Railroading berücksichtigt der Vorschlag die Fernsicht, die Gleissichtweite und die Entfernung für Zugdetails. Nur vorhandene, eindeutig erkannte Grafikeinstellungen werden angepasst. Bei niedrigen FPS mit Sodium und DirectX 12 probiere **OpenGL verwenden**. Vergleiche die Leistung in derselben Welt am selben Ort mit identischer Blickrichtung und nach dem Laden der Chunks.

Mit **GPU zurücksetzen** unter Grafik nimmst du die Optimierung für diese Instanz zurück und setzt die persönlichen Grafikvorgaben einschließlich ZGC zurück. Zwischenzeitlich selbst geänderte Werte werden übersprungen. Du kannst jederzeit erneut messen. Die ursprüngliche Sicherung gilt auch nach mehreren Optimierungen.

## Grafik vergleichen und Vulkan oder DirectX 12 testen

Öffne **Spieleinstellungen → Grafik → Grafikmodus wechseln → Grafik vergleichen**. Der Launcher zeichnet eine Testlandschaft mit Texturen, Schatten und laufenden Geometrieänderungen in der angezeigten Testauflösung. Nach dem Aufwärmen zeigt er pro Modus die Grafikkarte, den Median und das 90. Perzentil aus elf Durchläufen. Für die Rangfolge zählt der Median zuzüglich eines Viertels des Abstands zum 90. Perzentil. Dieser Zuschlag ist auf 25 % des Medians begrenzt. Unter 10 % Unterschied der beiden besten Ergebnisse meldet Boundless keinen klaren Vorsprung. Je kürzer die Zeit, desto schneller war der isolierte Test. Das Ergebnis ist keine Messung der Bildrate im Spiel. Der Vergleich lässt die Auswahl unverändert.

Für den Direktstart von Minecraft Java 1.20.5, 1.20.6 und 1.21.x mit Java 21 x64 und LWJGL 3.3.3 gibt es unter **Spieleinstellungen → Grafik → Grafikmodus wechseln** zwei experimentelle Optionen. **Vulkan testen** nutzt Mesa Zink zur Übersetzung der OpenGL-Aufrufe nach Vulkan. **DirectX 12 testen** verwendet Mesa mit Direct3D 12. OpenGL bleibt Standard. Die Rust-Grafik bleibt unabhängig davon einstellbar. Der offizielle Launcher bleibt unverändert.

Beende das Spiel vor dem Wechsel. Der Launcher prüft die Grafikkarte mit einem einfachen Shader und speichert die Auswahl bei Erfolg pro Instanz für den nächsten Direktstart. Über **OpenGL verwenden** wechselst du zurück. Falls Minecraft einen Fehler beim Beenden meldet oder der Grafiktest beim Start fehlschlägt, setzt der Launcher die Auswahl für den nächsten Start auf OpenGL zurück.

Falls noch kein passendes Paket vorhanden ist, lädt der Launcher nach deiner Zustimmung [Mesa 26.3.3 für Windows x64](https://github.com/pal1000/mesa-dist-win/releases/tag/26.3.3) von pal1000 (ca. 63 MB). Für die Offline-Einrichtung wähle über **Aus Datei** das unveränderte Archiv **mesa3d-26.3.3-release-msvc.7z**. Anschließend startet der Vergleich. Der Launcher prüft es mit SHA-256 und verwendet nur die benötigten x64-Dateien im eigenen Renderer-Ordner.

Die Messung erfordert unter Windows einen passenden Hardwaretreiber mit OpenGL 3.3 für natives OpenGL oder OpenGL 4.5 über Mesa. Die Kompatibilität mit Shadern und Mods hängt von der jeweiligen Installation ab. [Sodium](https://github.com/CaffeineMC/sodium#hardware-compatibility) unterstützt OpenGL-Übersetzungsschichten offiziell nicht. Vergleiche die Bildrate in deiner Welt und prüfe mit F3, ob der Renderer zink Vulkan oder D3D12 und deine Grafikkarte anzeigt.

## BSL und Distant Horizons

Für einen FPS-Vergleich mit beiden Erweiterungen wähle **Spieleinstellungen → Grafik → Voreinstellung wählen → BSL + Distant Horizons**. Die Option senkt die normale Sichtweite auf höchstens 8 Chunks. Kleinere Werte, dein BSL-Profil und die Fernsicht von Distant Horizons bleiben erhalten. Die Rust-Grafik kann ausgeschaltet bleiben.

Notiere vorher die ursprüngliche Sichtweite. Ohne Live-Verbindung beende das Spiel, klicke nach der Auswahl auf **Speichern** und starte die Instanz erneut. Vergleiche die FPS mit F3 am selben Ort mit gleicher Blickrichtung und identischem Shaderprofil, sobald die Welt geladen ist.

## Optionale Rust-Grafik

Die Grafikerweiterung ist beim Direktstart standardmäßig aus. Wähle eine Instanz mit NeoForge 1.21.1 oder Vanilla 26.2. Bei geschlossenem Spiel kannst du unter **Spieleinstellungen → Rust-Grafik** zwischen **Beim Start laden** und **Beim Start nicht laden** wechseln. Jede Instanz behält ihre eigene Auswahl. Externe Mods und Shader werden getrennt verwaltet.

## Modpacks und CurseForge

Verwende nur vertrauenswürdige Pakete. Mods und Skripte können beim Spielstart Code ausführen. Geeignet sind etwa Modrinth- und CurseForge-Exporte sowie Prism Launcher/MultiMC-Pakete. Auch ZIPs mit einzelnen Mods funktionieren bei eindeutigen Versionsangaben. Fehlen Angaben oder widersprechen sie sich, verwende einen vollständigen Export mit Versionsdaten.

Bei einem **CurseForge-Freigabelink** installierst du das Profil zuerst in CurseForge. Wähle in Minecraft Boundless **Instanzen → Aus CurseForge → Übernehmen**. Bei einem anderen Speicherort hilft **Profilordner auswählen**. Minecraft Boundless kopiert Mods, Konfigurationen, Ressourcen und Shader in eine eigene Instanz. Das Originalprofil und dessen Welten bleiben unverändert.

Für CurseForge-ZIPs mit Dateiliste sucht Minecraft Boundless zuerst lokal vorhandene Dateien anhand der Projekt- und Datei-IDs. Für fehlende Einträge benötigt der Abruf über die CurseForge-API einen eigenen Schlüssel in der Umgebungsvariable **CURSEFORGE_API_KEY** und eine Downloadfreigabe. Modrinth-Dateien lädt Minecraft Boundless von cdn.modrinth.com.

## Fehlende Pack-Dateien ergänzen

Seit 1.11.0 übernimmt Minecraft Boundless zusätzliche Konfigurationen, Skripte, Questdaten sowie Ressourcen-, Daten- und Shaderpakete. Bei gleichnamigen Dateien haben Client-Vorgaben Vorrang vor den allgemeinen Vorgaben. Die Mods entscheiden, welche Dateien sie auswerten. Nur unterstützte Client-Inhalte werden kopiert. Ausgeschlossen bleiben unter anderem Kontodateien, Spielstände, Server-Overrides und Programmdateien wie EXE und DLL.

Beende das Spiel. Wähle **Instanzen → Pack ergänzen** und öffne das ursprüngliche Archiv oder den Profilordner aus derselben Pack-Version. Minecraft Boundless prüft die Mod-Dateien und ergänzt fehlende Begleitdateien. Ein erneuter Download kann nötig sein. Bereits vorhandene Dateien und deine Einstellungen bleiben erhalten. Deaktivierte Mods bleiben aus. Bei geänderten Mods kannst du das Pack als neue Instanz importieren. **Prüfen** kontrolliert weiterhin die Installation von Minecraft, Java und Modloader.

## RAM beim Direktstart

Unter **Startprofile** legst du die Obergrenze für den Java-Spielespeicher fest. Ein leeres Feld verwendet 4096 MB. Minecraft Boundless berechnet den Startwert aus dem freien Speicher und dem RAM-Limit. Bei 8192 MB und genügend freiem RAM startet die Instanz beispielsweise mit 4096 MB. Java vergrößert den Speicher bei Bedarf. Der Prozess insgesamt kann mehr RAM als dieses Limit benötigen.

Die Vorschau bezieht sich auf den aktuellen Speicherstand. Beim Start ermittelt Minecraft Boundless den Wert erneut. Eine explizite gültige Vorgabe für den Startspeicher im bisherigen Profil hat Vorrang. Widersprüchliche Java-Speicherwerte aus der Umgebung werden nur für den gestarteten Prozess entfernt.

## Instanzen verwalten

Name, RAM-Limit (anfangs 4096 MB) und Fenstergröße änderst du unter **Startprofile**. Für eine Instanz ohne Modpack öffne **Versionen**, aktualisiere die Liste und wähle **Neue Instanz**. Die Verfügbarkeit von Vanilla, NeoForge, Forge, Fabric und Quilt hängt von der jeweiligen Minecraft-Version ab. Bei einem abgebrochenen Download kannst du eine angelegte Instanz über **Installieren** fertigstellen.

Jede Instanz hat eigene Welten, Mods und Einstellungen. Minecraft, Konten und Welten sind im Download nicht enthalten.

## Instanzen löschen und wiederherstellen

1. Beende das Spiel. Wähle **Instanzen → Instanz löschen** und prüfe den Namen und den Ordner. **In den Papierkorb** verschiebt den ganzen Ordner einschließlich Welten, Mods, Einstellungen und lokaler Sicherungen.
2. Unter **Instanzen → Papierkorb → Wiederherstellen** holst du die Instanz zurück. Verwende dasselbe Windows-Konto und denselben Minecraft-Ordner. Ein bereits belegter Zielordner bleibt unangetastet.
3. Erst **Endgültig löschen** gibt Speicherplatz frei. Gib den genauen Namen ein und bestätige mit **Dauerhaft löschen**. Dabei gehen alle Dateien dieser Instanz unwiderruflich verloren.

Der Papierkorb wird nie automatisch geleert. Nur von Minecraft Boundless verwaltete Instanzen haben eine Löschfunktion. Bei Instanzen aus 1.7.0 muss der offizielle Launcher für die Änderung geschlossen sein.

## Automatische Updates

Ab Version 1.6.0 prüft Minecraft Boundless beim Öffnen die neueste stabile Veröffentlichung und lädt neue Versionen im Hintergrund. Nach dem Download öffnest du die App erneut oder wählst **Updates → Jetzt neu starten**. Bei einem vorübergehenden Netzwerkfehler versucht Minecraft Boundless den Abruf einmal erneut. Die eigene Grafikmod wird nur bei aktiviertem Grafikstart aktualisiert.

Die Automatik lässt sich unter **Updates** abschalten. Die App prüft die signierte Versionsdatei und die Prüfsumme der EXE. Die Windows-EXE hat kein Authenticode-Zertifikat.

Für den Direktstart verwendet Minecraft Boundless [PortableMC 5.0.6](https://github.com/theorzr/portablemc/releases/tag/v5.0.6). Die Lizenz liegt dem Spielerpaket bei.
