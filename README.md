# Boundless für Minecraft Java

Boundless ist ein unabhängiger Windows-Launcher für Minecraft Java. Du kannst Modpacks installieren, getrennte Instanzen verwalten und direkt spielen.

**Umstieg von Grenzenlos oder Boundless 1.9.x**

Ab Version 1.10.0 liegen neue Spieldaten in `%APPDATA%\Boundless\Minecraft`. Deshalb kann deine Instanzliste beim ersten Öffnen leer sein. Deine bisherigen Welten, Mods und Instanzen bleiben am alten Ort. Über **Ordner → Bisherige .minecraft → Ordner verwenden** kannst du sie wieder nutzen. Bestätige den Wechsel nur, wenn du dort auch wieder speichern möchtest. Für andere Speicherorte wähle **Durchsuchen**.

## Erste Schritte

1. Lade das [aktuelle Windows-Paket](https://github.com/minecaftrust/rust/releases/latest) herunter, entpacke es und öffne **Boundless.exe**. Die Anleitung findest du in **Start.txt**.
2. Wähle **Konto prüfen** und bestätige deine eigene Anmeldung bei Microsoft. Teile den Code mit niemandem. Boundless prüft dein Minecraft-Java-Profil, ohne das Spiel zu installieren oder zu starten. Kauf und Abonnement werden dabei nicht unterschieden. Beim Umstieg ist eine neue Anmeldung nötig. Nur mit **Auf diesem PC angemeldet bleiben** speichert Boundless die Sitzung über das Schließen hinaus.
3. Wähle dein vorhandenes Profil oder ziehe eine Modpack-ZIP oder .mrpack-Datei auf **Instanzen**. Boundless erkennt die Minecraft-Version und den Modloader aus den Paketangaben. Über **Instanzen → Aus CurseForge** kannst du ein installiertes Profil übernehmen.
4. Klicke nach der Installation auf **Spielen**. Der offizielle Launcher kann geschlossen bleiben.

Du brauchst Windows 10 oder 11 (x64), .NET Framework 4.8, Internet und ein Microsoft-Konto mit Zugriff auf Minecraft Java Edition. NeoForge 1.21.1 verwendet Java 21. Minecraft und persönliche Spieldaten sind im Download nicht enthalten.

## Optionale Rust-Grafik

Beim Direktstart ist die Rust-Grafik standardmäßig aus. Für NeoForge 1.21.1 und Vanilla 26.2 kannst du sie je Instanz aktivieren. Beende die Instanz, wähle sie aus und öffne **Spieleinstellungen → Rust-Grafik → Beim Start laden**. Mit **Beim Start nicht laden** schaltest du sie wieder aus.

## Automatische Updates

Ab Version 1.6.0 kann der Launcher beim Öffnen die aktuelle stabile Version laden. Öffne ihn nach dem Download erneut oder wähle **Updates → Jetzt neu starten**. Falls der Abruf bei einer älteren Version abbricht, entpacke das aktuelle Windows-Paket in einen neuen Ordner und öffne **Boundless.exe**.

Die Automatik lässt sich unter **Updates** abschalten. Die App prüft die signierte Versionsdatei und die Prüfsumme der EXE. Die Windows-EXE hat kein Authenticode-Zertifikat.

Für den Direktstart verwendet Boundless [PortableMC 5.0.6](https://github.com/theorzr/portablemc/releases/tag/v5.0.6). Die Lizenz liegt dem Spielerpaket bei.
