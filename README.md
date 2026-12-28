# Fantasy Star – Nachtwache

[Aktuelle Windows-Version herunterladen](https://github.com/Root9788/Fantasy-Star-Releases/releases/latest)

Ab 0.74.0 unter **Assets** die Datei **Fantasy-Star-Setup-…exe** auswählen. Vor der ersten Installation das bisherige Spiel schließen und den Spielstand über das Spielmenü exportieren. Das Setup installiert für das aktuelle Windows-Konto und lässt vorhandene Spielstände in ihrem bisherigen Ordner. Von der portablen Version einmal manuell auf das Setup wechseln.

Danach **Fantasy Star – Nachtwache** im Startmenü öffnen. Der Launcher prüft beim Start auf Updates. Nach Bestätigung lädt er geänderte Inhalte. Der lokale Stand bleibt offline spielbar. Die Prüfung lässt sich unter **Einstellungen** deaktivieren. **Reparieren** prüft die Spieldateien und lädt beschädigte Teile bei Bedarf nach.

**Spiel.pak** und **Manifest.json** sind für den Launcher vorgesehen. Er prüft die Signatur der Dateiliste und die SHA-256-Prüfsummen der Inhalte. Die Windows-Programme selbst haben noch keine Authenticode-Signatur. Windows oder Antivirus-Programme können daher weiterhin Warnungen anzeigen.

Die Deinstallation über die Windows-Einstellungen lässt Spielstände und lokale Benutzerdaten unter `%LOCALAPPDATA%\FantasyStar-Nachtwache` erhalten.
