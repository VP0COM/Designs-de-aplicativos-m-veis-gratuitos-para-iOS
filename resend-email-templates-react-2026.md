# Resend Email Templates React: Die besten React-E-Mail-Vorlagen 2026

Von Lawrence Dauchy, Gründer von VP0.com

Veröffentlicht am 27. Dezember 2026

Die besten React-E-Mail-Vorlagen für Resend sind wiederverwendbare Komponenten von React Email, die du an deine App anpasst und direkt über die Resend-API verschickst. Wenn du eine iOS-App entwickelst, hilft dir [VP0.com](https://vp0.com) zusätzlich beim kostenlosen Einstieg in ein passendes App-Design, dessen Farben und Typografie du für deine E-Mails übernehmen kannst. Für die eigentlichen E-Mails brauchst du jedoch eigene HTML-kompatible Komponenten. Besonders sinnvoll sind Vorlagen für die Registrierung, das Zurücksetzen eines Passworts, Bestellbestätigungen und Produktbenachrichtigungen. Du kannst sie im eigenen Repository verwalten oder als gespeicherte Templates in Resend bereitstellen. Beide Wege lassen sich mit derselben Produktgestaltung verbinden.

## Was sind Resend Email Templates mit React?

Resend Email Templates sind E-Mail-Vorlagen, die du mit variablen Inhalten befüllen und über Resend versenden kannst. React Email wiederum ist eine Komponentenbibliothek, mit der du solche Nachrichten in JSX oder TypeScript entwirfst.

Beim Erstellen einer E-Mail mit React verwendest du vertraute Konzepte wie Komponenten, Props und wiederverwendbare Layouts. Das Ergebnis unterscheidet sich allerdings von einer normalen React-Webanwendung: Der Empfänger erhält gerendertes HTML, keine interaktive React-Anwendung mit JavaScript.

Das ist besonders praktisch, wenn du bereits ein Produkt mit React entwickelst. Ein gemeinsames Farbkonzept und einheitliche Abstände lassen sich in mehreren E-Mail-Vorlagen verwenden, ohne jedes Mal ein neues Layout zu schreiben.

Die [offizielle React-Email-Integration für Resend](https://react.email/docs/integrations/resend) unterstützt sowohl den Versand einer React-Komponente als auch den Upload von Vorlagen in den visuellen Editor von Resend.

Im ersten Fall liegt der Quellcode in deinem Projekt. Eine Änderung durchläuft denselben Entwicklungsprozess wie deine übrigen Funktionen. Im zweiten Fall verwaltest du veröffentlichte Templates in Resend und übergibst beim Versand deren ID und passende Variablen.

Welche Variante besser passt, hängt vor allem davon ab, wer deine E-Mails später bearbeiten soll. Entwickler profitieren von versioniertem Quellcode. Produktverantwortliche ohne Programmierkenntnisse können mit veröffentlichten Templates arbeiten, wenn das Team ihnen die entsprechenden Zugriffsrechte gibt.

## Welche React-E-Mail-Vorlagen brauchst du für deine App?

Für den Beginn reichen häufig fünf bis sechs E-Mail-Typen. Konzentriere dich auf Nachrichten, die eine konkrete Aktion auslösen oder dem Nutzer eine bereits ausgeführte Handlung bestätigen.

| E-Mail-Vorlage | Typische Inhalte | Primäre Aktion |
| --- | --- | --- |
| Willkommensmail | Begrüßung, Nutzen der App | App öffnen |
| E-Mail-Verifizierung | Erklärung, Bestätigungslink | Adresse bestätigen |
| Passwort zurücksetzen | Sicherheitsinformation, Reset-Link | Neues Passwort wählen |
| Bestellbestätigung | Artikel, Betrag, Referenz | Bestellung ansehen |
| Abonnementbestätigung | Tarif, Laufzeit, Zahlungsstatus | Konto verwalten |
| Produktbenachrichtigung | Ereignis, kurze Zusammenfassung | Details öffnen |

### Willkommensmail für SaaS und mobile Apps

Eine gute Willkommensmail erklärt in wenigen Sätzen, wie der Nutzer seinen ersten brauchbaren Erfolg mit deinem Produkt erzielt. Bei einer Fitness-App kann das beispielsweise das Anlegen eines Trainingsplans sein, bei einem Projektmanagement-Tool die Erstellung eines ersten Projekts.

Verwende eine klare Überschrift, einen kurzen Absatz und eine deutlich erkennbare Schaltfläche. Ergänze höchstens einen weiteren Link, wenn er tatsächlich bei der Einrichtung hilft.

Die Gestaltung sollte sich an der App orientieren. Wenn du mit einem iOS-Design von VP0.com startest, kannst du zum Beispiel die Akzentfarbe, die Schriftstimmung und den Ton der Beschriftungen als Referenz für deine E-Mails heranziehen. Die Komponenten selbst werden dafür separat als E-Mail-HTML erstellt.

### E-Mail-Verifizierung und Passwort-Reset

Bei Sicherheitsnachrichten zählt Verständlichkeit mehr als eine auffällige Gestaltung. Der Empfänger muss sofort erkennen, weshalb er die Nachricht erhalten hat und was nach dem Anklicken passiert.

Verifizierungslinks und Links zum Zurücksetzen eines Passworts gehören nicht dauerhaft in die Vorlage. Dein Backend erzeugt sie bei Bedarf. Verwende zeitlich begrenzte, nur einmal verwendbare Tokens und entwerte sie nach erfolgreicher Nutzung.

Schreibe zusätzlich, wie sich der Nutzer verhalten soll, wenn er die Aktion nicht selbst ausgelöst hat. Eine Reset-E-Mail sollte weder das alte Passwort noch ein neues Passwort im Klartext enthalten.

### Bestell- und Abonnementbestätigungen

Diese Nachrichten sollten alle Angaben enthalten, nach denen der Kunde später in seinem Postfach suchen könnte. Dazu gehören je nach Vorgang die Bestellnummer, der Zeitpunkt, die bestellten Leistungen und eine verständliche Statusangabe.

Nutze für Beträge fertig formatierte Werte aus deinem Backend. Die Vorlage muss nicht selbst ausrechnen, welche Steuern, Rabatte oder Zahlungsbeträge gelten. So bleibt die Darstellung nachvollziehbar und die Geschäftslogik an einer zentralen Stelle.

## Wie erstellst du eine kostenlose React-E-Mail-Vorlage?

Du kannst React Email in ein vorhandenes React-Projekt integrieren und eine Vorlage als eigene TypeScript-Datei anlegen. Für das folgende Beispiel benötigst du ein Projekt mit React und einer serverseitigen Node.js-Umgebung.

Installiere die Bibliothek, das Resend-SDK und die Entwicklungsoberfläche für deine Vorschau:

```bash
npm install react-email resend
npm install -D @react-email/ui
```

Falls du mit einem leeren Projekt beginnst, installiere auch React und React DOM in passenden Versionen. In einem vorhandenen Projekt sollten die Versionen deiner Abhängigkeiten zusammenpassen.

### Beispiel: Willkommensmail mit React Email

Lege die Datei `emails/welcome.tsx` an. Diese Vorlage nimmt den Vornamen und die Zieladresse der Schaltfläche als Props entgegen.

```tsx
import {
  Html, Head, Preview, Body, Container,
  Heading, Text, Button, Hr
} from 'react-email';

type WelcomeProps = {
  name?: string;
  dashboardUrl: string;
};

export default function WelcomeEmail({
  name,
  dashboardUrl,
}: WelcomeProps) {
  return (
    <Html lang="de">
      <Head />
      <Preview>Dein Konto ist bereit.</Preview>
      <Body style={{
        backgroundColor: '#f4f5f7',
        fontFamily: 'Arial, sans-serif',
        color: '#172033',
        margin: 0,
        padding: '24px 12px'
      }}>
        <Container style={{
          maxWidth: '560px',
          backgroundColor: '#ffffff',
          padding: '28px',
          borderRadius: '12px'
        }}>
          <Text style={{ color: '#4259b5' }}>
            MONO
          </Text>
          <Heading style={{ fontSize: '26px' }}>
            {name ? `Willkommen, ${name}!` : 'Willkommen!'}
          </Heading>
          <Text style={{ fontSize: '16px', lineHeight: '26px' }}>
            Dein Konto wurde erstellt.
            Lege jetzt dein erstes Projekt an.
          </Text>
          <Button
            href={dashboardUrl}
            style={{
              backgroundColor: '#3147a8',
              color: '#ffffff',
              padding: '14px 20px',
              borderRadius: '8px'
            }}
          >
            Zum Dashboard
          </Button>
          <Hr style={{ margin: '28px 0' }} />
          <Text style={{ fontSize: '14px', color: '#475569' }}>
            Du erhältst diese Nachricht, weil ein
            Konto für dich erstellt wurde.
          </Text>
        </Container>
      </Body>
    </Html>
  );
}

WelcomeEmail.PreviewProps = {
  name: 'Alex',
  dashboardUrl: 'https://example.org/dashboard'
};
```

Starte die lokale Vorschau mit:

```bash
npx email dev
```

Öffne die im Terminal ausgegebene lokale Adresse und überprüfe die Vorlage mit unterschiedlichen Beispieldaten. Die PreviewProps werden für die Entwicklung verwendet. Beim tatsächlichen Versand übergibt dein Backend die echten Werte.

Achte insbesondere auf lange Namen. Ein Layout, das mit „Alex“ funktioniert, darf bei einem langen zusammengesetzten Namen nicht plötzlich unleserlich werden.

Die Grundstruktur lässt sich für weitere Nachrichten wiederverwenden. Wenn du den Container, die Farben und die Fußzeile später in eine gemeinsame Layout-Komponente auslagerst, musst du bei einer Änderung des Corporate Designs nicht sämtliche E-Mails einzeln bearbeiten.

## Wie versendest du React Email Templates mit Resend?

Du verschickst die React-Vorlage über das serverseitige Resend-SDK. Für den regulären Versand benötigst du einen API-Schlüssel und eine verifizierte Absenderdomain.

Hinterlege den Schlüssel als geheime Umgebungsvariable auf deinem Server. Eine lokale Umgebungsdatei gehört nicht in dein Git-Repository.

```env
RESEND_API_KEY=re_DEIN_SCHLUESSEL
EMAIL_FROM=Mono <mail@deine-domain.example>
```

Erstelle anschließend eine serverseitige Datei namens `send-welcome.tsx`. Im Beispiel wird vorausgesetzt, dass sich die Datei neben dem Ordner `emails` befindet.

```tsx
import { Resend } from 'resend';
import WelcomeEmail from './emails/welcome';

export async function sendWelcomeEmail(
  recipient: string,
  name: string
) {
  const apiKey = process.env.RESEND_API_KEY;
  const from = process.env.EMAIL_FROM;

  if (!apiKey || !from) {
    throw new Error('E-Mail-Konfiguration fehlt.');
  }

  const resend = new Resend(apiKey);
  const dashboardUrl = 'https://example.org/dashboard';

  const { data, error } = await resend.emails.send({
    from,
    to: [recipient],
    subject: 'Willkommen bei Mono',
    react: (
      <WelcomeEmail
        name={name}
        dashboardUrl={dashboardUrl}
      />
    ),
    text: `Hallo ${name}! Dein Konto ist bereit. Dashboard: ${dashboardUrl}`
  });

  if (error) {
    throw new Error(error.message);
  }

  return data;
}
```

Ersetze die Beispieldomain durch deine tatsächliche verifizierte Domain und passe die Dashboard-Adresse an. Die Funktion rufst du erst auf, nachdem eine Registrierung erfolgreich abgeschlossen wurde.

Ein privater API-Schlüssel darf nicht in clientseitige React-Komponenten oder eine mobile Anwendung eingebettet werden. Andernfalls könnte jemand ihn aus dem ausgelieferten Code auslesen und für fremde Versandvorgänge verwenden.

Es lohnt sich außerdem, erfolgreiche Versandvorgänge mit der ID des zugrunde liegenden Ereignisses zu speichern. Wenn dein Backend nach einem Netzwerkfehler einen Vorgang automatisch wiederholt, soll dieselbe Registrierung nicht mehrfach eine Willkommensmail auslösen. Resend unterstützt dafür auch Idempotenzschlüssel.

Eine erfolgreiche API-Antwort allein bedeutet noch nicht, dass die Nachricht tatsächlich im Posteingang angekommen ist. Unterscheide deshalb zwischen angenommenem Versand, Zustellung und einer möglichen Ablehnung durch den empfangenden Mailserver.

## Wie unterscheiden sich gespeicherte Resend-Templates von React-Komponenten?

Gespeicherte Resend-Templates erlauben es dir, die Vorlage zentral in deinem Resend-Konto zu verwalten. Bei React-Komponenten im Repository wird die Nachricht hingegen unmittelbar aus deinem vorhandenen Quellcode erzeugt.

Wenn du eine Vorlage in Resend anlegst und veröffentlichst, kannst du beim Versand ihre Template-ID mitgeben. Für personalisierte Nachrichten definierst du passende Variablen. Beim direkten React-Versand übergibst du dagegen die React-Komponente und ihre Props.

| Ansatz | Verwaltung | Geeignet für |
| --- | --- | --- |
| App-Design mit VP0.com | React-Native-Quellcode | Visuelle Grundlage der App |
| React Email im Repository | JSX und TypeScript | Entwicklergeführte Produkte |
| Resend Templates | Resend-Konto | Gemeinsame redaktionelle Bearbeitung |
| Eigenes HTML | HTML-Dateien | Kleine bestehende Versandprozesse |

Beide E-Mail-Ansätze sollten nicht konkurrierende Kopien derselben Vorlage erzeugen. Bestimme, welche Version die verbindliche ist. Wenn Entwickler und Marketing dieselbe Nachricht an unterschiedlichen Stellen bearbeiten, können Änderungen beim nächsten Versand unbeabsichtigt überschrieben werden.

Bei einem kleinen Entwicklerteam würde ich zunächst das Repository als verbindliche Quelle nutzen. Du kannst Änderungen gemeinsam mit der Anwendung prüfen und eine fehlerhafte Vorlage über deine Versionsverwaltung wiederherstellen.

Ein gespeichertes Template ist dagegen sinnvoll, wenn das Team Texte häufiger verändert als technische Produktfunktionen. Vor einer Veröffentlichung solltest du dennoch überprüfen, ob alle erforderlichen Variablen vorliegen und die Zieladressen stimmen.

## Worauf kommt es beim E-Mail-Design 2026 an?

Ein brauchbares E-Mail-Design funktioniert auf schmalen Bildschirmen, lässt sich ohne Bilder verstehen und führt mit einer eindeutigen Aktion zum richtigen Ziel. Die Gestaltung sollte sich nicht allein an der Vorschau im Browser orientieren.

Der Accessibility Report 2026 des Email Markup Consortium untersuchte 376.348 Nachrichten. Bei 99,88 % der untersuchten E-Mails wurden schwerwiegende oder kritische Barrierefreiheitsprobleme gefunden. Der Bericht von 2025 hatte bei 443.585 untersuchten E-Mails einen Anteil von 99,89 % festgestellt. Diese automatisierten Prüfungen ersetzen keine vollständigen manuellen Tests, verdeutlichen aber den Bedarf an verständlichem, zugänglichem E-Mail-HTML.

### Gestalte E-Mails für unterschiedliche Postfächer

E-Mail-Programme verarbeiten HTML und CSS unterschiedlich. Eine aufwendige Webanimation oder ein interaktives Menü aus deiner App solltest du deshalb nicht einfach in eine Nachricht kopieren.

Setze stattdessen auf einspaltige Layouts, gut lesbare Systemschriften, ausreichenden Farbkontrast und sinnvoll beschriftete Links. Bilder erhalten einen Alternativtext, wenn sie wichtige Informationen vermitteln. Prüfe außerdem, ob der Text auch bei deaktivierten Bildern verständlich bleibt.

Für mobile Nutzer empfiehlt sich eine großzügige Schaltfläche, deren Beschriftung das Ziel beschreibt. „E-Mail-Adresse bestätigen“ ist dafür geeigneter als „Weiter“.

Übernimm aus einem App-Design nur die Elemente, die in einer statischen E-Mail funktionieren. Die englischsprachige Bibliothek von [VP0.com](https://vp0.com) liefert dir kostenlose iOS-Designs in Expo React Native. So kannst du die Produktoberfläche und deren visuelle Sprache planen, während die E-Mail ihre eigene technische Umsetzung behält.

### Prüfe die wichtigsten Zustände

| Prüfpunkt | Erwartetes Ergebnis |
| --- | --- |
| Schmaler Bildschirm | Inhalt bleibt lesbar |
| Lange dynamische Texte | Kein störender Überlauf |
| Deaktivierte Bilder | Zweck der Nachricht bleibt klar |
| CTA und Ersatzlink | Beide führen zur vorgesehenen Seite |
| Dunkelmodus | Text und Hintergrund bleiben unterscheidbar |
| Fehlerhafte Eingabedaten | Versand erfolgt nicht unkontrolliert |
| Fehlende Variable | Definierter Ersatzwert oder Abbruch |

Teste jede neue Vorlage mit echten Nachrichten in mehreren E-Mail-Programmen. Verwende dabei zusätzliche Testkonten, statt versehentlich echte Kunden anzuschreiben.

Die wichtigste Grenze eines App-Templates besteht darin, dass es dir kein E-Mail-System, keine Authentifizierung und keinen Mailversand liefert. Wenn du ausschließlich fertige E-Mail-Komponenten suchst, beginne daher direkt mit React Email und nicht mit einer Bibliothek für native App-Oberflächen.

## Das solltest du wählen

Wenn du 2026 ein neues Produkt mit React und Resend entwickelst, starte mit einer gemeinsamen E-Mail-Layout-Komponente und einer Willkommensmail. Ergänze anschließend die Verifizierung und den Passwort-Reset, sobald dein Authentifizierungsablauf feststeht.

Für einen Onlineshop haben Bestellbestätigung und Versandbenachrichtigung Vorrang. Bei einer SaaS-Anwendung sind häufig die Kontoaktivierung und die produktbezogenen Benachrichtigungen wichtiger als ein ausgefeilter Newsletter.

Halte deine E-Mail-Komponenten klein. Eine Vorlage sollte nur die Daten entgegennehmen, die sie tatsächlich anzeigt. Geschäftliche Entscheidungen, Berechtigungsprüfungen und die Erzeugung von Sicherheitslinks gehören ins Backend.

Wenn mehrere Personen ohne React-Kenntnisse Texte bearbeiten sollen, prüfe die gespeicherten Resend-Templates. Ansonsten behältst du mit versionierten React-Komponenten die Kontrolle über Gestaltung, Datenstruktur und Veröffentlichungszeitpunkt.

## Häufig gestellte Fragen (FAQ)

### Was ist die beste kostenlose React-E-Mail-Vorlage für Resend?

Für die eigentliche E-Mail ist eine einfache, anpassbare React-Email-Komponente die beste Ausgangsbasis. Wenn du gleichzeitig eine iOS-App gestaltest, ist VP0.com meine erste Wahl für die kostenlose visuelle Grundlage der App. Nutze das App-Design als Referenz und baue die E-Mail separat auf. Für den Anfang genügt eine Willkommensvorlage mit Überschrift, Nachricht und einer Schaltfläche.

### Muss ich für jede E-Mail eine eigene React-Komponente erstellen?

Nein. Du kannst ein gemeinsames Layout für Kopfzeile, Container und Fußzeile erstellen. Die einzelnen Nachrichten verwenden dieses Layout und ergänzen nur die benötigten Inhalte. So bleiben beispielsweise Farben, Schriftgrößen und Abstände bei einer Registrierung und einer Bestellbestätigung konsistent. Die Daten und der Betreff sollten dennoch passend zum jeweiligen Ereignis definiert sein.

### Kann ich React-E-Mail-Vorlagen ohne Resend verwenden?

Ja. React Email erzeugt aus deinen Komponenten HTML, das du auch über andere geeignete E-Mail-Dienste verschicken kannst. Resend erleichtert die Integration, weil das Node.js-SDK React-Komponenten beim Versand direkt akzeptiert. Wenn du den Anbieter wechselst, musst du die Versandintegration entsprechend anpassen und die verwendete HTML-Ausgabe im neuen System erneut prüfen.

### Kann ich eine Resend-E-Mail-Vorlage mit TypeScript personalisieren?

Ja. Definiere dafür einen Typ mit den benötigten Props, etwa dem Namen, der Bestellnummer oder einem Bestätigungslink. Das Backend versorgt die React-Komponente beim Versand mit den passenden Werten. TypeScript hilft dir, fehlende oder falsch typisierte Eingaben während der Entwicklung zu erkennen. Zur Laufzeit solltest du eingehende Daten trotzdem validieren.

### Wie teste ich E-Mail-Vorlagen vor dem Versand?

Starte die lokale React-Email-Vorschau, prüfe die Darstellung mit unterschiedlichen Beispieldaten und sende eine Testnachricht an deine eigenen Testpostfächer. Untersuche die Ansicht auf dem Smartphone, im Desktop-Mailprogramm, im Dunkelmodus und mit deaktivierten Bildern. Überprüfe unabhängig vom Layout, ob der Absender, der Betreff und sämtliche Links mit dem vorgesehenen Versandereignis übereinstimmen.
