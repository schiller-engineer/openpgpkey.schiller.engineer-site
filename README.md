# Was ist ein Web Key Directory (WKD)?
## Einfachere OpenPGP-Schlüsselsuche für eine sichere E-Mail-Kommunikation

In der sich ständig weiterentwickelnden Welt der digitalen Sicherheit bleibt OpenPGP eine der zuverlässigsten Methoden zur Verschlüsselung von E-Mails und zur Gewährleistung einer sicheren Kommunikation.
Eine anhaltende Herausforderung war jedoch bisher die Schlüsselsuche (Key Discovery): Wie können Nutzer einfach und zuverlässig die öffentlichen Schlüssel des jeweils anderen finden und verifizieren?

Das Web Key Directory (WKD) bietet eine elegante Lösung für dieses Problem und macht OpenPGP für die E-Mail-Verschlüsselung deutlich zugänglicher.
In diesem Artikel untersuchen wir die Rolle von WKD in OpenPGP, seine Integration in E-Mail-Clients, seine Vor- und Nachteile und warum es ein wichtiger Schritt hin zu einer benutzerfreundlicheren,
verschlüsselten E-Mail-Kommunikation ist.

## Was ist ein Web Key Directory (WKD)?

Das Web Key Directory (WKD) ist eine standardisierte Methode zur Verteilung öffentlicher OpenPGP-Schlüssel über HTTPS. Es ermöglicht Nutzern, den richtigen öffentlichen Schlüssel zu einer E-Mail-Adresse einfach abzurufen, ohne auf herkömmliche Keyserver angewiesen zu sein. Anstatt dass Nutzer Schlüssel manuell suchen und verifizieren müssen, automatisiert WKD diesen Prozess und macht die Verschlüsselung nahtlos.

WKD funktioniert, indem der öffentliche Schlüssel eines Nutzers auf einem Webserver unter einer bestimmten Verzeichnisstruktur gehostet wird. E-Mail-Clients und OpenPGP-Software können dieses Verzeichnis dann abfragen, um bei Bedarf den richtigen Schlüssel abzurufen. Dies beseitigt die Komplexität des manuellen Schlüsselaustauschs und erhöht die Sicherheit, indem das Risiko von Schlüsselverwechslungen oder Identitätsdiebstahl reduziert wird.

## Wie WKD mit OpenPGP und E-Mail-Clients zusammenarbeitet

WKD vereinfacht die Schlüsselsuche in folgenden grundlegenden Schritten:

1. Ein Nutzer möchte eine verschlüsselte E-Mail senden: Der E-Mail-Client des Absenders prüft, ob der öffentliche Schlüssel des Empfängers über WKD verfügbar ist.

2. Schlüsselabfrage (Key Lookup): Der Client fragt die Domain des Empfängers ab (z. B. https://openpgpkey.schiller.engineer/.well-known/openpgpkey/), um den öffentlichen Schlüssel zu finden.

3. Schlüsselabruf (Key Retrieval): Wenn der Schlüssel existiert, wird er automatisch heruntergeladen und für die Verschlüsselung verwendet.

4. Sichere Kommunikation: Der Absender kann die E-Mail nun mit dem verifizierten Schlüssel verschlüsseln und so eine sichere Kommunikation gewährleisten.

Viele moderne OpenPGP-kompatible E-Mail-Clients, wie z. B. Thunderbird und GnuPG, unterstützen WKD. Das bedeutet: Wenn eine Domain korrekt mit WKD konfiguriert ist, können die Schlüssel der Nutzer innerhalb dieser Domain automatisch und ohne zusätzlichen Aufwand gefunden und verwendet werden.

## Vorteile der Nutzung von WKD

WKD bietet mehrere Vorteile, die OpenPGP für die alltägliche E-Mail-Verschlüsselung praktischer machen:

1. Vereinfacht die Schlüsselsuche: Nutzer müssen Schlüssel nicht mehr manuell hochladen, suchen oder per E-Mail bzw. über Drittanbieter-Keyserver austauschen.

2. Sicherere Schlüsselverifizierung: Da die Schlüssel direkt vom HTTPS-geschützten Server der Domain abgerufen werden, wird das Risiko von Man-in-the-Middle-Angriffen (MITM) erheblich reduziert.

3. Verbesserter Datenschutz: Im Gegensatz zu öffentlichen Keyservern legt WKD nicht die gesamte Schlüsseldatenbank für jeden Suchenden offen. Das erschwert es Angreifern, E-Mail-Adressen und Schlüssel massenhaft abzugreifen.

4. Geringere Abhängigkeit von Keyservern: Herkömmliche OpenPGP-Keyserver hatten oft mit veralteten Schlüsseln und Spam-Problemen zu kämpfen. WKD bietet eine kontrolliertere und vertrauenswürdigere Verteilungsmethode.

5. Einfache Automatisierung: E-Mail-Clients können Schlüssel automatisch abrufen, wodurch das Verschlüsseln so nahtlos wird wie das Senden einer normalen E-Mail.

## Einschränkungen und Herausforderungen von WKD

Trotz seiner Vorteile ist WKD nicht ohne Nachteile:

1. Erfordert Domain-Kontrolle: Nur der Domain-Inhaber kann WKD einrichten und pflegen. Einzelpersonen können ihre Schlüssel also nicht unabhängig veröffentlichen, es sei denn, ihr E-Mail-Anbieter unterstützt WKD.

2. Nicht universell verbreitet: Obwohl viele moderne E-Mail-Clients WKD unterstützen, ist es noch nicht in allen OpenPGP-Implementierungen flächendeckend integriert.

3. Kein Widerrufs-Management (Revocation Handling): WKD bietet keine einfache Möglichkeit, Informationen über widerrufene Schlüssel zu verteilen. Das macht es schwierig, Nutzer zu informieren, wenn ein Schlüssel kompromittiert oder ersetzt wurde.

4. Serverkonfiguration erforderlich: Die Einrichtung von WKD erfordert technisches Fachwissen, darunter die Konfiguration von HTTPS, das Anlegen der korrekten Verzeichnisstruktur und die Verwaltung der Schlüssel-Uploads.

5. Abhängigkeit von HTTPS: Wenn eine Domain kein HTTPS unterstützt oder der WKD-Dienst nicht ordnungsgemäß gewartet wird, schlägt der Schlüsselabruf fehl.

Fazit: Ist WKD die Zukunft der OpenPGP-Schlüsselsuche?Das Web Key Directory ist ein Wendepunkt für die Verbreitung von OpenPGP. Durch die Automatisierung der Schlüsselsuche, die Verbesserung der Sicherheit und den Wegfall des komplexen manuellen Austauschs macht WKD verschlüsselte E-Mails für den Durchschnittsnutzer deutlich zugänglicher. Obwohl es noch Herausforderungen gibt – insbesondere bei der Verbreitung und der Verwaltung von Schlüsselwiderrufen, überwiegen die Vorteile bei Weitem.

Für Organisationen und Domain-Inhaber, die eine nahtlose und sichere E-Mail-Verschlüsselung anbieten möchten, ist die Einrichtung von WKD eine lohnende Investition. Da immer mehr E-Mail-Anbieter und OpenPGP-Anwendungen WKD übernehmen, hat es das Potenzial, zum Standard für die sichere Schlüsselverteilung im OpenPGP-Ökosystem zu werden.

Wenn du OpenPGP für deine E-Mail-Sicherheit nutzt, lohnt es sich zu prüfen, ob dein E-Mail-Anbieter WKD unterstützt – und falls nicht, ihn dazu zu ermutigen. Ein stärker verschlüsseltes und datenschutzfreundlicheres Internet beginnt mit einfachen, effektiven Lösungen wie dem Web Key Directory.
