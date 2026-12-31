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

## BSL und Distant Horizons

Bei niedrigen FPS mit beiden Erweiterungen kannst du ab 1.12.0 die normale Sichtweite unabhängig von der Fernsicht testen. Notiere dir die bisherige Sichtweite. Wähle **Spieleinstellungen → Grafik → Voreinstellung wählen → BSL + Distant Horizons**. Dadurch sinkt die normale Sichtweite auf höchstens 8 Chunks. Kleinere Werte, das BSL-Profil und die Fernsicht von Distant Horizons bleiben erhalten. Die Rust-Grafik kann ausgeschaltet bleiben.

Ohne Live-Verbindung beende zuerst das Spiel, wähle die Voreinstellung, klicke auf **Speichern** und starte die Instanz erneut. Vergleiche die FPS mit F3 vor und nach der Änderung am gleichen Ort mit derselben Blickrichtung. Warte jeweils, bis die Welt geladen ist.

## Optionale Rust-Grafik

Beim Direktstart ist die Rust-Grafik standardmäßig aus. Für NeoForge 1.21.1 und Vanilla 26.2 kannst du sie je Instanz aktivieren. Beende die Instanz, wähle sie aus und öffne **Spieleinstellungen → Rust-Grafik → Beim Start laden**. Mit **Beim Start nicht laden** schaltest du sie wieder aus.

## Automatische Updates

Ab Version 1.6.0 kann der Launcher beim Öffnen die aktuelle stabile Version laden. Öffne ihn nach dem Download erneut oder wähle **Updates → Jetzt neu starten**. Falls der Abruf bei einer älteren Version abbricht, entpacke das aktuelle Windows-Paket in einen neuen Ordner und öffne **Boundless.exe**.

Die Automatik lässt sich unter **Updates** abschalten. Die App prüft die signierte Versionsdatei und die Prüfsumme der EXE. Die Windows-EXE hat kein Authenticode-Zertifikat.
