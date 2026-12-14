# ArcaneMP für CubeCoders AMP | Linux x86-64

Inoffizielles Generic-Template für den privaten, nicht kommerziellen Betrieb. Keine Serverdateien, Zugangsdaten oder Clientdateien enthalten. Die AMP3-Integration wurde nicht live getestet. Plane zuerst eine separate Testinstanz ein.

## 1. Template als Git-Quelle vorbereiten

1. ZIP lokal entpacken. Auf GitHub ein leeres Repository namens AMPTemplates mit Branch main anlegen. Für den einfachen Abruf ohne Zugangsdaten muss es öffentlich lesbar sein. Veröffentliche ausschließlich die Template-Dateien.
2. In manifest.json beide Vorkommen von OWNER durch deinen GitHub-Namen ersetzen. Bei abweichendem Repositorynamen auch AMPTemplates in beiden URLs anpassen. Die IDs unverändert lassen.
3. Über „Add file → Upload files“ manifest.json, arcanemp.kvp und die vier Dateien arcanempconfig.json, arcanempmetaconfig.json, arcanempports.json und arcanempupdates.json direkt im Hauptverzeichnis speichern. README.md und server.example.json sind optional. Keinen übergeordneten ZIP-Ordner hochladen.
4. Kontrolliere im privaten Browserfenster, ob https://raw.githubusercontent.com/OWNER/AMPTemplates/main/manifest.json mit deinem Namen JSON liefert. Nur vertrauenswürdige Personen dürfen in das Repository schreiben. Das Template führt bei Updates einen Bash-Befehl aus.

## 2. In AMP einbinden

CubeCoders nennt AMP2-Templates als kompatibel mit AMP3. Verfügbarkeit und Menüpfad für zusätzliche Quellen können je nach Build abweichen. Ein direkter ZIP-Import ist hier nicht vorausgesetzt.

- AMP3 als Administrator öffnen. In der zentralen Verwaltung nach „Templates“, „Repositories“ oder „Sources“ suchen. Wenn eigene Quellen unterstützt werden, eine weitere Quelle hinzufügen. Die CubeCoders-Quelle beibehalten.
- Für ein Git-URL-Feld https://github.com/OWNER/AMPTemplates.git und Branch main verwenden. Für ein Feld im AMP-Kurzformat OWNER/AMPTemplates:main verwenden. OWNER ersetzen.
- Speichern, „Fetch latest templates“ ausführen und nach ArcaneMP suchen. Die Beschreibung enthält „manual runtime upload“.
- Nur für AMP2 ADS ist der klassische Weg „Configuration → Instance Deployment → Configuration Repositories“ mit OWNER/AMPTemplates:main dokumentiert.
- Falls AMP3 nur das Aktualisieren der Standardquelle erlaubt, ist der Import über diesen Weg in deinem Build ungeklärt. Prüfe die Rechte zur globalen Verwaltung und die genaue Buildnummer. Keine verwalteten Cachedateien überschreiben. Für die Klärung mit CubeCoders die Buildnummer und einen Screenshot der Quellenverwaltung ohne Zugangsdaten verwenden.

## 3. Erste Installation

1. ArcaneMP als neue Linux-x86-64-Instanz anlegen. Autostart zunächst ausschalten. Bash und die Linux-Standardwerkzeuge einschließlich base64 müssen im Ausführungsumfeld verfügbar sein.
2. Im Panel „Update“ ausführen. Das legt unter arcanemp/serverfiles die Ordner resources, data und logs sowie eine anfängliche server.json an. Der Dateimanager kann direkt in serverfiles beginnen. Eine Meldung zum fehlenden Upload ist beim ersten Durchlauf normal.
3. Das zum Client passende Release aus dem offiziellen Discord-Kanal #builds beziehen. Versionsnummer und Kanal müssen übereinstimmen. Das ZIP lokal entpacken. Nur den vollständigen Inhalt von server-linux/ über den Dateimanager oder SFTP in das Verzeichnis mit server.json übertragen. Vorhandene server.json, data, logs und eigene resources erhalten. Keine zusätzliche Ordnerebene anlegen. Bibliotheken und symbolische Links des Releases erhalten.
4. Neben server.json müssen ArcaneMPServer und die mitgelieferte libnode.so liegen. Ältere Pakete mit HogwartsMPServer als Dateinamen sind nicht Ziel dieser Vorlage. Erneut „Update“ ausführen. Das setzt das Ausführungsrecht für den Dateieigentümer. Der Server läuft unter dem Instanzbenutzer.
5. In AMP die Bind-Adresse (normalerweise 0.0.0.0), den zugewiesenen UDP-Port und das Spielerlimit (Vorgabe 32, maximal 512) kontrollieren. Für den ersten Test das Token leer lassen. Den zugewiesenen UDP-Port in Firewall und ggf. NAT zum Server freigeben. Vorgabe ist 27015. Bei Portumsetzung für Direct Connect den externen Port verwenden. Ein gewöhnlicher HTTP-Reverse-Proxy reicht für UDP nicht aus.
6. Starten. Im Dateimanager server.json mit server.example.json vergleichen. port und maxplayers müssen Zahlen sein, map muss leer bleiben. AMP verwaltet host, port, maxplayers und server-token. Mods unter mod.curseforge.mods direkt in der gestoppten Instanz pflegen und nach dem Start kontrollieren. Falls AMP Werte falsch schreibt, stoppen und das JSON-Mapping prüfen.
7. logs/hogwarts-mp.log öffnen und mit passendem Client per Direct Connect über öffentliche IP und Port testen. „Immediate“ zeigt nur den Prozessstart an. Bei leerem Token ist der Server erreichbar, aber nicht gelistet. Für einen privaten Test den Zugriff per Firewall begrenzen.
8. Stoppen und neu starten. Auf sauberes Beenden und erhaltene Daten prüfen. Die Vorlage nutzt SIGTERM mit 60 Sekunden Wartezeit. Konsolenausgabe ist lesbar, interaktive Befehle und Spielerzählung sind nicht eingerichtet.

## 4. Foundation und öffentliche Liste

Für einen öffentlichen Spielbetrieb das komplette kompatible Foundation-Paket installieren. Server stoppen und sichern. Eine eigene Datenbank mit eigenem, auf diese Datenbank beschränktem Benutzer in MariaDB ab 10.6 oder MySQL 8.x einrichten. Die interne Adresse muss aus der Instanz erreichbar sein. Den Datenbankport privat halten.

Die hmp-Ordner aus dem Release direkt unter resources/ ablegen, etwa resources/hmp-core/. Die Verbindung gemäß INSTALL.md in data/hmp-mysql.json konfigurieren. Zugangsdaten und Token gehören ausschließlich in die Instanz. Beim Start die Datenbankverbindung und die geladenen Ressourcen im Log prüfen. Erst danach bei Bedarf den privaten MafiaHub-Schlüssel im AMP-Feld Server-Token eintragen, ausgehendes HTTPS erlauben und neu starten. Das Passwortfeld maskiert die Eingabe. In server.json steht der Schlüssel im Klartext.

## 5. Updates und Fehlerbehebung

„Update“ initialisiert Verzeichnisse und Rechte. Es lädt keine neue Version herunter. Vor jedem Versionswechsel die Instanz stoppen, das ganze Serververzeichnis und die Datenbank gemeinsam sichern. Das neue Linux-Paket mit passenden Bibliotheken einspielen, eigene Daten erhalten, Foundation als Einheit aktualisieren und „Update“ ausführen. Bei Problemen auch die zur Sicherung passende Datenbank wiederherstellen.

- Startdatei fehlt → Verzeichnis und Großschreibung kontrollieren. Bei Bedarf im Serverordner als Instanzbenutzer chmod u+x ArcaneMPServer ausführen.
- libnode.so fehlt → vollständigen Linux-Ordner derselben Version prüfen. Das Template setzt LD_LIBRARY_PATH auf das Serververzeichnis.
- server.json fehlt → server.example.json als server.json in den Serverordner kopieren und Port prüfen.
- Keine Verbindung → zuerst den ersten Fehler im Log prüfen, danach UDP-Zuweisung, Firewall, NAT und Clientversion.
- Ein automatischer Download, Foundation-Migrationen und Backup-Zeitpläne sind nicht Bestandteil des Templates. Backups in AMP und Datenbank-Dumps separat einrichten.

## Referenzen

- https://arcane.mp/hosting
- https://github.com/arcane-mp/hosting
- https://github.com/arcane-mp/foundations/blob/main/INSTALL.md
- https://github.com/arcane-mp/foundations/releases
- https://github.com/CubeCoders/AMPTemplates
- https://discourse.cubecoders.com/t/announcing-amp-3/41039/
