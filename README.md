# Minecraft Boundless

Minecraft Boundless ist ein unabhängiger Windows-Launcher für Minecraft Java. Du kannst Modpacks installieren, getrennte Instanzen verwalten und direkt spielen.

**Umstieg von Grenzenlos oder Boundless 1.9.x**

Ab Version 1.10.0 liegen neue Spieldaten in `%APPDATA%\Boundless\Minecraft`. Deshalb kann deine Instanzliste beim ersten Öffnen leer sein. Deine bisherigen Welten, Mods und Instanzen bleiben am alten Ort. Über **Ordner → Bisherige .minecraft → Ordner verwenden** kannst du sie wieder nutzen. Bestätige den Wechsel nur, wenn du dort auch wieder speichern möchtest. Für andere Speicherorte wähle **Durchsuchen**.

## Erste Schritte

1. Lade das [aktuelle Windows-Paket](https://github.com/minecaftrust/rust/releases/latest) herunter, entpacke es und öffne **Boundless.exe**. Die Anleitung findest du in **Start.txt**.
2. Wähle **Konto prüfen** und bestätige deine eigene Anmeldung bei Microsoft. Teile den Code mit niemandem. Der Launcher prüft dein Minecraft-Java-Profil, ohne das Spiel zu installieren oder zu starten. Kauf und Abonnement werden dabei nicht unterschieden. Beim Umstieg von 1.9.x ist eine neue Anmeldung nötig. Nur mit **Auf diesem PC angemeldet bleiben** speichert der Launcher die Sitzung über das Schließen hinaus.
3. Wähle dein vorhandenes Profil oder ziehe eine Modpack-ZIP oder .mrpack-Datei auf **Instanzen**. Der Launcher erkennt die Minecraft-Version und den Modloader aus den Paketangaben. Über **Instanzen → Aus CurseForge** kannst du ein installiertes Profil übernehmen.
4. Klicke nach der Installation auf **Spielen**. Der offizielle Launcher kann geschlossen bleiben.

Du brauchst Windows 10 oder 11 (x64), .NET Framework 4.8, Internet und ein Microsoft-Konto mit Zugriff auf Minecraft Java Edition. NeoForge 1.21.1 verwendet Java 21. Minecraft und persönliche Spieldaten sind im Download nicht enthalten.

## RAM beim Direktstart

Unter **Startprofile** stellst du das RAM-Limit pro Instanz ein. Ab 1.11.0 zeigt eine Vorschau, mit wie viel Speicher Java bei der aktuellen Auslastung starten würde. Bei einem Limit von 8192 MB und genug freiem RAM startet Java zum Beispiel mit 4096 MB und kann den Spielspeicher bis auf 8192 MB vergrößern. Lass auch Platz für Windows, Grafik und andere Programme.

## Fehlende Pack-Dateien ergänzen

Neue Importe übernehmen mehr Konfigurationen, Quests, Skripte und Ressourcen. Client-Vorgaben haben Vorrang. Verwende nur vertrauenswürdige Modpacks. Mods und Skripte können beim Spielstart Code ausführen.

Für eine bestehende Instanz beendest du das Spiel und wählst **Instanzen → Pack ergänzen**. Öffne das ursprüngliche Archiv oder den Profilordner derselben Version. Minecraft Boundless vergleicht die Mod-Dateien und ergänzt fehlende unterstützte Pack-Inhalte. Vorhandene Einstellungen und Welten bleiben erhalten. Deaktivierte Mods bleiben aus. Bei abweichenden Mods kannst du das Pack als neue Instanz importieren.

## DirectX 12 über Mesa (experimentell)

OpenGL bleibt der Standard. Ab 1.13.0 kannst du für den Direktstart von Minecraft Java 1.20.5, 1.20.6 und 1.21.x mit Java 21 x64 und LWJGL 3.3.3 einen zweiten Grafikmodus testen. Mesa übersetzt die OpenGL-Aufrufe des Spiels in Direct3D 12. Die Rust-Grafik bleibt separat einstellbar.

1. Beende das Spiel, wähle deine installierte Instanz und öffne **Spieleinstellungen → Grafik → DirectX 12 testen**.
2. Bestätige den Download von [Mesa 26.3.3](https://github.com/pal1000/mesa-dist-win/releases/tag/26.3.3) (ca. 63 MB). Für die Offline-Einrichtung kannst du über **Aus Datei** das Originalarchiv **mesa3d-26.3.3-release-msvc.7z** wählen. Der Launcher prüft das Paket und testet die Grafikkarte mit einem Shader.
3. Nach erfolgreichem Test gilt der Modus ab dem nächsten Direktstart dieser Instanz. Prüfe mit F3, ob der Renderer D3D12 und deine Grafikkarte anzeigt. Über **OpenGL verwenden** wechselst du bei geschlossenem Spiel zurück.

Voraussetzung ist eine GPU mit aktuellem Treiber und mindestens OpenGL 4.5 über Direct3D 12. Der Test prüft die Grafikausgabe. Ob alle Mods und Shader zusammen funktionieren und wie viele FPS du erreichst, hängt vom jeweiligen System und Modpack ab. [Sodium](https://github.com/CaffeineMC/sodium) unterstützt OpenGL-Übersetzungsschichten offiziell nicht.

## BSL und Distant Horizons

Bei niedrigen FPS mit beiden Erweiterungen kannst du ab 1.12.0 die normale Sichtweite unabhängig von der Fernsicht testen. Notiere dir die bisherige Sichtweite. Wähle **Spieleinstellungen → Grafik → Voreinstellung wählen → BSL + Distant Horizons**. Dadurch sinkt die normale Sichtweite auf höchstens 8 Chunks. Kleinere Werte, das BSL-Profil und die Fernsicht von Distant Horizons bleiben erhalten. Die Rust-Grafik kann ausgeschaltet bleiben.

Ohne Live-Verbindung beende zuerst das Spiel, wähle die Voreinstellung, klicke auf **Speichern** und starte die Instanz erneut. Vergleiche die FPS mit F3 vor und nach der Änderung am gleichen Ort mit derselben Blickrichtung. Warte jeweils, bis die Welt geladen ist.

## Optionale Rust-Grafik

Beim Direktstart ist die Rust-Grafik standardmäßig aus. Für NeoForge 1.21.1 und Vanilla 26.2 kannst du sie je Instanz aktivieren. Beende die Instanz, wähle sie aus und öffne **Spieleinstellungen → Rust-Grafik → Beim Start laden**. Mit **Beim Start nicht laden** schaltest du sie wieder aus.

## Automatische Updates

Ab Version 1.6.0 kann der Launcher beim Öffnen die aktuelle stabile Version laden. Öffne ihn nach dem Download erneut oder wähle **Updates → Jetzt neu starten**. Falls der Abruf bei einer älteren Version abbricht, entpacke das aktuelle Windows-Paket in einen neuen Ordner und öffne **Boundless.exe**.

Die Automatik lässt sich unter **Updates** abschalten. Die App prüft die signierte Versionsdatei und die Prüfsumme der EXE. Die Windows-EXE hat kein Authenticode-Zertifikat.
