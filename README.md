# ES2 Improved · 1.0.0

**[Installer für Windows x64 herunterladen](https://raw.githubusercontent.com/Dreepa/es2improved/main/ES2-Improved-Setup.exe)**

Inoffizielles Modpaket für ENDLESS Space 2 auf Steam. Getestete Spielversion 1.5.75.0, Build 22158367. Die Mehrspielerprüfung wurde mit simulierten Teilnehmern getestet. Die erste gemeinsame Live-Partie steht noch aus.

## Einmal installieren

1. ES2 schließen und laufende Steam-Updates abschließen. Du brauchst eine unveränderte Spiel-DLL und die ursprüngliche Flotten-XML. Das Setup erkennt abweichende Dateien und vorhandene Modloader.
2. Den Installer ausführen und die Installation bestätigen. Er findet die Steam-Bibliothek automatisch und lädt [BepInEx 5.4.23.6](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6) direkt vom Herausgeber. Die Prüfsumme des Downloads ist im Setup hinterlegt.
3. Das Spiel anschließend wie gewohnt in Steam starten. Im Spiel muss kein Workshop-Mod aktiviert werden.

Der Installer hat keine Windows-Herausgebersignatur. Seine SHA-256-Prüfsumme steht in [SHA256SUMS](SHA256SUMS). Das Modpaket hat eine eigene Signatur, die der Updater bei jedem Start prüft.

## Gemeinsam spielen

Alle Teilnehmer einschließlich Host installieren das Paket einmal. Der Host prüft die Spielregeln beim Bereitmelden und vor Ablauf des Countdowns. Fehlt bei jemandem die Version, kurz warten und erneut versuchen. Bei abweichenden Versionen ES2 schließen und neu starten. Für eine Gruppe mit unmodifizierten Spielern ist diese Ausgabe nicht vorgesehen.

- **INSTANT** öffnet Meldungen sofort. Unter **Options → Notifications** lässt sich der Schalter individuell ändern.
- **Schnelle Sonden** verkürzen die Expedition zu einer unerforschten Fundstelle auf 50 ms bei normalem Spieltempo. Der Sondenverbrauch bleibt gleich.
- **Waffenstillstand** erfordert bei regulären Angeboten die Zustimmung aller menschlichen Mitglieder der beteiligten Allianzen. Das gilt auch für die Vertragspartner. Der Host stimmt bei eigener Beteiligung im Dialog ab. Andere Stimmberechtigte erhalten einen Code im Spielchat und antworten privat an den Host oder öffentlich im globalen Chat, etwa mit `!ja A1B2C3` oder `!nein A1B2C3`. Auch `!yes` und `!no` funktionieren. Die erste gültige Stimme zählt. Ein Nein oder fehlende Zustimmung nach 90 Sekunden verhindert den Abschluss. Erzwungene Waffenstillstände wegen Kriegsmüdigkeit folgen den ursprünglichen Regeln.

## Updates und Rückbau

Bei jedem Start prüft der Updater dieses Repository auf ein neueres, passendes Modpaket. Bei Ausfall des Downloads bleibt die geprüfte lokale Version verfügbar. Wenn Steam die relevanten Spieldateien geändert hat und noch kein kompatibles Paket vorliegt, bleiben die Änderungen deaktiviert. Zur Kontrolle im Spielordner `ES2Improved/startup.log` und `ES2Improved/updates.log` ansehen. Der Eintrag `Active` bestätigt das Laden des Pakets. Der Updater aktualisiert die Spielmodule. Neue Versionen des Installers oder von BepInEx können einen manuellen Wechsel erfordern.

Zum Entfernen das Spiel schließen und dasselbe Setup erneut ausführen. Die Spiel-DLL und die XML-Datei der Flottenaktionen bleiben bei der Installation unverändert.

## English

Close the game, download the Windows installer above, confirm once and launch via Steam. Every player needs the same gameplay rules. Signed module updates are checked at launch. This build adds optional instant notifications, fast anomaly probes and unanimous human approval for regular alliance truces. Reply to the host in a whisper or global chat using `!yes CODE` or `!no CODE` within 90 seconds. Forced truces keep the original rules. Run the same setup again to uninstall. Multiplayer has been tested with simulated participants only.
