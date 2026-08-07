# Datenschutzerklärung für GK Advanced Tickets
**English version:** [privacy‐policy‐eng](https://github.com/thecrafterjt/GK-Advanced-Tickets/wiki/privacy%E2%80%90policy%E2%80%90eng)

**Zuletzt aktualisiert:** 2026/08/07 [V1.1]

Diese Datenschutzerklärung erklärt, wie GK Advanced Tickets ("der Bot") deine Daten erfasst, verwendet, speichert und schützt, wenn du mit ihm auf der Discord-Plattform interagierst. 

Wir verpflichten uns dem Schutz deiner Privatsphäre. Dieses Dokument wurde ausdrücklich verfasst, um unsere zwingend notwendige Nutzung des **Message Content Intents** (Nachrichteninhalte) von Discord transparent darzustellen und aufzuzeigen, wie wir die von uns verarbeiteten sensiblen Daten schützen.

## 1. Welche Informationen wir erfassen

Um als vollwertiges Ticket-Management-System zu funktionieren, muss der Bot mit Nutzern interagieren und bestimmte Informationen über die Discord-API verarbeiten. 

### A. Nachrichteninhalte (Message Content)
Der Bot benötigt ausdrücklich den **Message Content Intent**, um zu funktionieren. **Der Bot liest, verarbeitet und wertet Nachrichteninhalte ausschließlich innerhalb ausgewiesener Ticket-Kanäle aus.** 

Bei der Interaktion innerhalb eines offenen Tickets erfasst der Bot:
*   **Nachrichtentext:** Der textliche Inhalt von Nachrichten, die zur Kommunikation mit dem Server-Team gesendet werden.
*   **Anhänge & Medien:** Bilder, Dokumente oder andere Dateien, die an Nachrichten innerhalb des Tickets angehängt sind.
*   **Embeds (Eingebettete Inhalte):** Rich Media oder Links, die innerhalb des Ticket-Kanals eingebettet werden.

*Wichtiger Hinweis: Der Bot liest, verarbeitet, bewertet oder speichert KEINE Nachrichteninhalte in allgemeinen Serverkanälen außerhalb der aktiv zugewiesenen Support-Tickets.*

### B. Nutzer- und Serverdaten
Wir erfassen standardmäßige Discord-Daten, die notwendig sind, um Nutzer zu identifizieren, Berechtigungen zu verwalten und Tickets den richtigen Personen zuzuordnen:
*   Discord User-IDs, Benutzernamen und Nicknames.
*   User-Avatar-URLs.
*   Discord Server- (Guild-) IDs und Kanal-IDs.
*   Den Nutzern zugewiesene Rollen (zur Überprüfung von Team-/Admin-Berechtigungen).

### C. Konfigurationsdaten
Von Server-Administratoren bereitgestellte Daten zur Konfiguration des Bots, wie z. B. Tag-Namen, Kategorienamen, Footer-Texte, Auto-Response-Regex und Willkommensnachrichten.

## 2. Wie wir deine Informationen nutzen

Wir verwenden die erfassten Daten ausschließlich zur Bereitstellung und Aufrechterhaltung des Ticket-Bot-Dienstes. **Wir verkaufen keine Daten und geben sie nicht zu Marketing- oder Werbezwecken an Dritte weiter.**

*   **Bereitstellung von Support:** Nachrichteninhalte werden aktiv verarbeitet, um Informationen zwischen normalen Nutzern und dem Server-Support-Team in einer privaten Ticket-Umgebung weiterzuleiten.
*   **Erstellung von Transkripten & Archiven:** Wenn ein Ticket geschlossen wird, haben Server-Administratoren die Möglichkeit, ein Transkript (Archiv) des Tickets zu erstellen. Der Bot verwendet die erfassten Nachrichteninhalte, Benutzernamen und Anhänge, um diese Historie ausschließlich für Referenzzwecke des Server-Teams, für Team-Schulungen, zur Beweissicherung und zur Streitschlichtung zu generieren.
*   **Systembetrieb:** User-IDs und Guild-IDs werden verwendet, um die Ticket-Zugehörigkeit zu verfolgen und Missbrauch zu verhindern (z. B. Durchsetzung von Cooldowns und Limits für die Ticketerstellung).

## 3. Datenspeicherung und Sicherheit

Wir nehmen Datensicherheit extrem ernst, insbesondere in Bezug auf private Unterhaltungen, die in Support-Tickets stattfinden. 

**Alle sensiblen Nutzerdaten, insbesondere die archivierten Nachrichteninhalte, werden "at rest" verschlüsselt.** (Die Daten sind verschlüsselt, während sie auf physischen Datenträgern gespeichert werden).

Wenn ein Ticket archiviert und in unserer Datenbank gespeichert wird, werden die folgenden Datenpunkte mit branchenüblichen Verschlüsselungsprotokollen (AES-256) verschlüsselt, bevor sie jemals auf die Festplatte geschrieben werden:
*   **Archivierte Nachrichteninhalte** (die tatsächlichen Texte und Links der Nachrichten).
*   Archivierte Kanalnamen, Rollennamen und Benutzernamen.
*   Ticket-Themen und vom Nutzer bereitgestellte Antworten auf Ticket-Setup-Fragen.
*   Von Nutzern hinterlassene Feedback-Kommentare.

Diese "Verschlüsselung-at-rest-Architektur" garantiert, dass im höchst unwahrscheinlichen Fall einer Datenbankverletzung deine privaten Nachrichteninhalte und personenbezogenen Ticketdaten für unbefugte Dritte vollständig unlesbar bleiben. 

*(Hinweis: Öffentliche, von Server-Admins bereitgestellte Konfigurationsdaten wie Kategorienamen oder allgemeine Bot-Einstellungen werden nicht verschlüsselt, da sie nicht als sensible Endnutzerdaten gelten und häufigen, schnellen Zugriff erfordern.)*

## 4. Datenaufbewahrung

*   **Aktive Tickets:** Nachrichteninhalte werden dynamisch zwischengespeichert, während ein Ticket geöffnet ist, um eine reibungslose Kommunikation zu ermöglichen.
*   **Archivierte Tickets:** Wenn ein Server-Administrator ein Ticket archiviert, wird das verschlüsselte Transkript in unserer Datenbank gespeichert. Diese Daten werden auf unbestimmte Zeit aufbewahrt, es sei denn, die Discord-Server-Administratoren entscheiden sich, das Archiv zu löschen, oder es liegt eine gültige Löschanfrage des Nutzers vor. 
*   **Deinstallierte Bots:** Wenn der Bot von einem Server entfernt wird, können Server-Administratoren eine vollständige Löschung der mit ihrem Server verknüpften Daten beantragen.

## 5. Deine Rechte und Datenlöschung

Gemäß globalen Datenschutzrichtlinien und den Discord Developer Terms of Service hast du das Recht, auf deine personenbezogenen Daten zuzugreifen, sie zu korrigieren oder vollständig löschen zu lassen. 

**Exklusivität & Aufsicht des privaten Bots**
Bitte beachte, dass dieser Bot eine private, nicht gelistete Anwendung ist. Er kann nicht öffentlich auf fremde Discord-Server eingeladen werden. Er wird ausschließlich auf Discord-Servern betrieben, auf denen der Bot-Entwickler (der Inhaber des GitHub-Repositories) ein aktives Teammitglied ist. 

Aufgrund dieser direkten administrativen Aufsicht und des begrenzten Einsatzbereichs ist die Ausübung deiner Datenrechte unkompliziert und wird lokal abgewickelt.

*   **Anfrage auf Auskunft oder Löschung:** Um eine Kopie der mit deiner Discord-User-ID verknüpften Daten anzufordern oder die dauerhafte Löschung deiner verschlüsselten Nachrichteninhalte und Nutzerdaten zu verlangen, kannst du dies direkt auf dem Server selbst tun. 
*   **Wie du eine Anfrage einreichst:** Öffne einfach **ein neues Support-Ticket über den Bot** auf dem Server, auf dem du deine Rechte ausüben möchtest, und formuliere dein Anliegen. Da der Entwickler ein aktives Mitglied des Server-Teams ist, wird deine Anfrage direkt über dieses Ticket gesichtet und bearbeitet.

Wenn du den Server verlassen hast oder keinen gemeinsamen Server mehr mit dem Bot teilst und eine Löschanfrage einreichen musst, kannst du dich auch direkt an uns wenden über:
*   **E-Mail:** management@triofilmt.de

## 6. Drittanbieter-Dienste

Wir nutzen ausgewählte Drittanbieter-Dienste ausschließlich für Hosting, Datenbankmanagement und betriebliche Infrastruktur. Wir geben deine Nachrichteninhalte oder personenbezogenen Daten nicht für deren eigene Zwecke an diese Anbieter weiter. 
*   **Hosting & Datenbank:** Unser Bot und die verschlüsselten Datenbanken werden auf einer sicheren Infrastruktur gehostet, die von ST-Hosting [NUXOA GmbH] bereitgestellt wird.

## 7. Kontaktinformationen

Wenn du Fragen oder Bedenken bezüglich dieser Datenschutzerklärung oder dem Umgang mit deinen Daten hast, wende dich bitte direkt an den Entwickler:
*   **Discord-Ticket:** Öffne ein neues Support-Ticket über den Bot.
*   **E-Mail:** management@triofilmt.de