# Medienfair Website-Umbau

Datum: 2026-12-20  
Repo: `antonspree/medienfair.de`  
Status: Entwurf zur Durchsicht

## Ziel

Dieses Repo wird die neue öffentliche Website von Medienfair. Das Paper-Design aus diesem Repo bleibt. Angebot, Projekte und bestehende Live-URLs kommen von der aktuellen Seite `medienfair.de`. Wiki und FAQ kommen aus diesem Repo und werden inhaltlich neu geschrieben.

Die Domain `medienfair.de` wird erst umgeschaltet, wenn das extra freigegeben ist. Bis dahin bleibt die Live-Seite unverändert.

## Ausgangslage

Zwei Stände existieren parallel:

- Dieses Repo zeigt „Planbar Kunden und Partner gewinnen“ im Paper-Look. Es ist unter `medienfair-de.vercel.app` erreichbar.
- Die Live-Domain zeigt „Websites, Videos & Software aus Hannover“ aus dem Repo `antonspree/medienfair-website`.

Der Umbau ersetzt den Inhalt dieses Repos. Das Live-Repo bleibt die Quelle für Texte, Projekte, Bilder, Kontaktversand, Kampagne und Tracking.

## Festgelegte Entscheidungen

- Angebot der Live-Seite: Websites und SEO, Foto und Video, Software.
- Design dieses Repos: Weiß, Navy `#1b263b`, Orange `#fca311`, Inter, runde Karten, schwebende Navigation.
- Seiten: Live-Seiten plus Wissen-Wiki und FAQ.
- Wiki und FAQ werden auf das Live-Angebot umgeschrieben.
- Startseite: Hybrid aus Paper-Hero und Karten plus Leistungen, Projekte, FAQ und Wissen-Teaser.
- Navigation: Leistungen, Projekte, Über uns, Wissen, Button Erstgespräch.
- Kontakt: Formular plus Calendly mit dem Live-Termin-Link.
- Umsetzung: Neuaufbau in diesem Repo.

## Seiten und URLs

Öffentliche Seiten:

| Pfad | Inhalt |
| --- | --- |
| `/` | Startseite |
| `/leistungen` | Website und SEO, Foto und Video, Software |
| `/projekte` | Projektübersicht |
| `/projekte/[slug]` | Projektdetail |
| `/ueber-uns` | Team und Geschichte |
| `/kontakt` | Formular und Calendly |
| `/wissen` | Wiki-Start |
| `/wissen/[slug]` | Wiki-Artikel |
| `/faq` | Gesamte FAQ |
| `/impressum` | Impressum |
| `/datenschutz` | Datenschutz |
| `/website-dezember` | Dezember-Kampagne, nicht in der Hauptnavigation |

Projekt-Slugs bleiben unverändert:

- `reintjes`
- `canguard`
- `maschinenbase`
- `metallbau-scheer`
- `herr-kayser`
- `moeller-brandschutz`
- `finanzpartner`
- `containerdienst-schaafheim`
- `beg-dienstleistungen`
- `valkona`

Dauerhafte Weiterleitungen:

- `/beispiele` → `/projekte`
- `/leistungen/kundengewinnung` → `/leistungen`
- `/leistungen/positionierung` → `/leistungen`
- `/leistungen/seo` → `/leistungen`
- `/leistungen/meta-ads` → `/leistungen`
- `/leistungen/content` → `/leistungen`
- `/leistungen/crm` → `/leistungen`
- `/leistungen/qualifizierung` → `/leistungen`
- `/leistungen/recruiting` → `/leistungen`

Unbekannte Pfade und unbekannte Projekt-Slugs zeigen die 404-Seite.

## Navigation und Footer

Die schwebende Paper-Leiste enthält:

- Logo, Link zur Startseite
- Leistungen → `/leistungen`
- Projekte → `/projekte`
- Über uns → `/ueber-uns`
- Wissen → `/wissen`
- oranger Button Erstgespräch → `/kontakt`

Auf kleinen Bildschirmen klappt dieselbe Liste im mobilen Menü auf. Der bisherige Login-Link entfällt.

Der Footer enthält:

- Kurztext zum Live-Angebot
- Links zu Leistungen, Projekte, Über uns, Wissen, FAQ, Kontakt
- Impressum, Datenschutz und Cookie-Hinweise; Cookie-Hinweise öffnen den Cookie-Hinweis erneut
- `© 2026 Medienfair GmbH`
- E-Mail `info@medienfair.de`

`/website-dezember` erscheint im Footer nur, solange die Kampagne läuft.

## Startseite

Reihenfolge:

1. Hero im Paper-Look mit der Überschrift „Ein Auftritt, gemacht für mehr Kunden.“, der Unterzeile „Websites, Videos und Software aus Hannover.“, dem Button Erstgespräch und dem zweiten Button zu den Projekten.
2. Kundenlogos der Live-Seite.
3. Drei Leistungskarten: Websites, Videos, Software. Jede Karte führt zu `/leistungen`.
4. Projektbereich mit den Live-Projekten und Link zu `/projekte`.
5. Ablauf: Erstgespräch, Konzept und Vorschau, Umsetzung.
6. Über uns mit Nico Sulimma, Anton Spreemann und Enna Spreemann.
7. FAQ-Auswahl im Paper-Akkordeon, Link zu `/faq`.
8. Wissen-Teaser mit drei Einstiegsartikeln, Link zu `/wissen`.
9. Abschluss-CTA zum Erstgespräch.

Englische Resttexte dieses Repos wie „Get started“, „See demo“ und „Login“ entfallen.

## Unterseiten

`/leistungen` erklärt die drei Leistungen mit Nutzen, Beispielen und Ablauf. Es gibt keine einzelnen Leistungs-Unterseiten mehr.

`/projekte` listet alle Projekte mit Filter nach Website, Software und Film. Die Detailseite zeigt Fakten, Text, Galerie oder Screenshots und den Link zum Live-Projekt.

`/ueber-uns` übernimmt Team, Geschichte und Haltung der Live-Seite: ein Team für Website, Video und Software, Herkunft Hannover, Firmensitz Bielefeld.

`/kontakt` zeigt:

- Formular mit Name, Unternehmen, E-Mail, Telefon, Interesse und Nachricht
- Pflicht: Name, gültige E-Mail, Datenschutz-Zustimmung
- Calendly-Einbettung mit `https://calendly.com/medienfair/erstgesprach-mit-nico?hide_event_type_details=1&hide_gdpr_banner=1`
- Ablauf danach: Rückmeldung innerhalb eines Werktags, 30-minütiges Erstgespräch, festes Angebot mit Vorschau

`/impressum` und `/datenschutz` behalten das Paper-Layout. Firmendaten bleiben Medienfair GmbH, Detmolder Str. 630a, 33699 Bielefeld, `info@medienfair.de`, Geschäftsführung Anton Spreemann. Die Datenschutzerklärung wird um Kontaktformular, Resend, Calendly und optionales Marketing-Tracking ergänzt.

`/website-dezember` übernimmt Angebot, Preis 999 € zzgl. MwSt., Leistungen, Ablauf, Beispiele und Bedingungen der Live-Kampagne. Platzhalter in eckigen Klammern aus dem Live-Repo bleiben sichtbar, bis sie fachlich ersetzt sind. Die Kampagne endet am 31.12.2026 um 23:59 Uhr Europe/Berlin. Danach verschwinden Preis, Countdown und Footer-Link. Die Seite selbst bleibt erreichbar und erklärt, dass das Angebot beendet ist.

## Wissen und FAQ

Das Wiki behält Layout, Sidebar und Inhaltsverzeichnis. Inhalte werden neu geschrieben.

Kategorien:

- Website & SEO
- Video & Foto
- Software
- Zusammenarbeit

Geplante Artikel, jeweils ein Thema pro Slug:

- Website & SEO: `website`, `seo`, `local-seo`, `google-unternehmensprofil`, `ladezeit`
- Video & Foto: `imagefilm`, `recruiting-video`, `reels`, `fotos`
- Software: `kundenportal`, `terminbuchung`, `interne-tools`
- Zusammenarbeit: `erstgespraech`, `vorschau`, `ablauf`, `dsgvo`, `impressumspflicht`

Die Willkommensseite erklärt Zweck, Zielgruppe und die vier Bereiche. Alte Artikel zu Positionierung, Meta Ads, CRM, Lead-Qualifizierung und Partnergewinnung entfallen. Alte Wiki-Slugs leiten auf `/wissen` weiter.

Die FAQ übernimmt die Live-Fragen zu Zeit, bestehender Website, Branche, Kosten, Vorschau, Dauer, Pflege, Drehort und eigener App. Die Startseite zeigt fünf Fragen, `/faq` die volle Liste.

## Design

Bestehende Paper-Bausteine bleiben die visuelle Grundlage: Header, Buttons, Badges, Karten, Reveal-Bewegung, Footer, Wiki-Shell, FAQ-Akkordeon, Rechtsseiten.

Neue Flächen wie Projektkarten, Kontaktformular, Kampagnenseite und Cookie-Hinweis nutzen dieselben Farben, Radien, Abstände und die Schrift Inter. Die Live-Farben Limette und Mona Sans werden nicht übernommen.

Bilder kommen aus dem Live-Repo: Projektfotos, Teamfotos, Kundenlogos, Drehbilder. Das Paper-Logo dieses Repos bleibt.

## Technik

Stack bleibt Next.js 16 App Router, React 19, TypeScript, Tailwind CSS 4, Framer Motion.

Inhalte liegen in typisierten Dateien:

- `src/content/site.ts` für Firmendaten, Navigation, Logos, Team
- `src/content/projects.ts` für Projekte
- `src/content/faq.ts` für FAQ
- `src/content/wissen/` für Wiki
- `src/content/offer.ts` für die Dezember-Kampagne
- `src/content/rechtliches/` für Impressum und Datenschutz

Kontaktversand:

- `POST /api/kontakt`
- Validierung von Name, E-Mail und Datenschutz-Zustimmung
- Versand über Resend, wenn `RESEND_API_KEY` gesetzt ist
- Empfänger `KONTAKT_EMPFAENGER`, Standard `info@medienfair.de`
- Absender `KONTAKT_ABSENDER`
- Ohne Schlüssel: Anfrage ins Server-Log, Antwort trotzdem erfolgreich, damit lokale Entwicklung möglich bleibt
- Kampagnenanfragen tragen `campaign=dezember999` und UTM-Felder
- Nach Erfolg auf der Kampagnenseite wird ein Lead-Ereignis ausgelöst, sofern Tracking geladen ist

Tracking:

- Cookie-Hinweis mit „Nur notwendige“ und „Alle akzeptieren“, sobald mindestens eine Tracking-Variable gesetzt ist
- Meta Pixel und Google Ads nur bei gesetzten `NEXT_PUBLIC_META_PIXEL_ID`, `NEXT_PUBLIC_GADS_ID`, `NEXT_PUBLIC_GADS_LEAD_LABEL` und nach Zustimmung
- Ohne Tracking-Variablen erscheinen weder Cookie-Hinweis noch Marketing-Skript

Weitere technische Punkte:

- `app/sitemap.ts` und `app/robots.ts` für die öffentlichen Seiten außer der Kampagne
- Metadaten und JSON-LD für Medienfair GmbH
- Weiterleitungen in `next.config.ts`
- `.env.example` mit den Kontakt- und Tracking-Variablen
- Keine Secrets im Repo

## Fehlerfälle

- Ungültiges Formular: sichtbare Fehlermeldung, keine Anfrage.
- Versandfehler: Hinweis, es später erneut zu versuchen oder `info@medienfair.de` zu schreiben.
- Unbekanntes Projekt: 404.
- Abgelaufene Kampagne: Seite ohne Preis und Countdown.
- Fehlende optionale Projektmedien: Seite bleibt lesbar, ohne leere Galerie.

## Prüfung

Vor Abschluss:

- `npm run lint`
- `npm run build`
- Browserprüfung von Startseite, Leistungen, Projektliste, einem Projektdetail, Über uns, Kontakt inklusive Formularvalidierung, Wissen, FAQ, Kampagne, Impressum, Datenschutz, einer Weiterleitung und der mobilen Navigation

## Nicht Teil dieses Umbaus

- Umschalten der Domain `medienfair.de`
- Änderungen am Live-Repo `antonspree/medienfair-website`
- Neue Kundenprojekte oder neue Teammitglieder
- Ausfüllen der Kampagnen-Platzhalter, solange Seitenzahl und Lieferzeit nicht feststehen
- Login-Bereich

## Erfolg

Der Umbau ist inhaltlich fertig, wenn dieses Repo die Live-Inhalte im Paper-Design zeigt, die genannten URLs funktionieren, Wiki und FAQ zum neuen Angebot passen und Build sowie Browserprüfung durch sind. Der Livegang bleibt ein eigener, später freizugebender Schritt.
