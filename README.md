# FinancePal – Finanzplaner als iPhone-Web-App

Eine installierbare Web-App (PWA): läuft in Safari, wird über **Teilen → Zum Home-Bildschirm** wie eine App installiert, funktioniert offline. Alle Daten bleiben lokal auf dem iPhone (kein Server, kein Konto).

Dateien: `index.html` (die ganze App), `manifest.webmanifest`, `sw.js` (Offline-Cache), `icon-*.png`.

## Funktionen

**Ausgaben**
- CSV- und Excel-Import (.xlsx) mit automatischer Spaltenerkennung (Sparkasse, DKB, ING, N26, comdirect, PayPal, Kreditkarten …), Umlaute/Windows-Kodierung, deutsche Zahlen- und Datumsformate, Duplikat-Schutz bei erneutem Import
- Mehrere Konten: Konto je Import, Filter „Alle Konten / Girokonto / PayPal …“, Gruppierung nach Konto
- Erkennt automatisch **Umbuchungen** zwischen eigenen Konten und **doppelte PayPal/Klarna-Abbuchungen** (Bank bucht „PayPal – Ihr Einkauf bei Zalando“ ab, der eigentliche Einkauf steht im PayPal-Export → wird nur einmal gezählt)
- Händlernamen werden bereinigt („REWE Markt GmbH Fil. 1234“ → „REWE“, PayPal-Buchungen → echter Shop)
- Auswertungen: nach Kategorie, Laden, Fix/Variabel, Notwendig/Optional, Monat, Konto; Suche; Monatsverlauf
- Kategorie per Tipp ändern, App merkt sich den Händler für künftige Importe

**Kredite**
- Felder: Kaufbetrag, Anzahlung, Darlehensbetrag, Sollzins, Laufzeit, Rhythmus (monatlich / alle 30 Tage), erste Rate, Rate laut Vertrag, Sondertilgung
- Vorlagen für PayPal (30 Tage, Pay in 3, Ratenzahlung 6/12/24 Mon.) und Klarna (Rechnung, 3 Raten, Finanzierung)
- Tilgungsplan (Zins/Tilgung/Restschuld je Rate), effektiver Jahreszins, Zinskosten, Fortschritt, Enddatum
- Prognose: Raten pro Monat über alle Kredite, Zeitstrahl, „Schuldenfrei am …“

## Kategorien-Vorschlag

Best Practice aus Haushaltsbuch-Ratgebern (u. a. Finanztip): Kategorien weder zu grob noch zu fein, Fixkosten (wiederkehrend, planbar) getrennt von variablen Kosten. Zusätzlich hat jede Kategorie eine zweite Achse nach der **50/30/20-Regel**: ≤ 50 % Notwendiges, ≤ 30 % Optionales (Wünsche), ≥ 20 % Sparen & Schulden tilgen. Beide Achsen sind in der App pro Kategorie änderbar.

| Kategorie | Rhythmus | 50/30/20 |
|---|---|---|
| Wohnen (Miete, Hausgeld) | Fix | Notwendig |
| Energie & Nebenkosten | Fix | Notwendig |
| Versicherungen | Fix | Notwendig |
| Handy & Internet | Fix | Notwendig |
| Bank & Gebühren | Fix | Notwendig |
| Abos & Streaming (inkl. Fitness, Rundfunk) | Fix | Optional |
| Kredite & Raten | Fix | Sparen & Tilgung |
| Sparen & Anlage | Fix | Sparen & Tilgung |
| Lebensmittel | Variabel | Notwendig |
| Drogerie & Haushalt | Variabel | Notwendig |
| Mobilität (Tanken, ÖPNV, Auto) | Variabel | Notwendig |
| Gesundheit | Variabel | Notwendig |
| Bildung & Kinder | Variabel | Notwendig |
| Restaurant & Lieferdienst | Variabel | Optional |
| Shopping & Kleidung | Variabel | Optional |
| Freizeit & Hobby | Variabel | Optional |
| Reisen & Urlaub | Variabel | Optional |
| Geschenke & Spenden | Variabel | Optional |
| Bargeld | Variabel | Optional |
| Sonstiges | Variabel | Optional |
| Einnahmen / Umbuchung | – | nicht als Ausgabe gezählt |

Hinweis Rundfunkbeitrag: ist Pflicht, steht aber bei „Abos“ – bei Bedarf per Tipp auf „Wohnen“ umstellen.

## Kredit-Konditionen der Vorlagen (Stand Dezember 2026, bitte mit dem eigenen Vertrag abgleichen)

- **PayPal Ratenzahlung:** 99–10.000 €, 3/6/12/24 Monate, Sollzins 10,86–11,80 %, eff. 11,49 % (24 Mon.: 12,49 %). Quelle: paypal.com/de/cshelp/article/was-ist-paypal-ratenzahlung--help1184
- **Klarna Finanzierung:** 6–36 Monate, eff. Jahreszins 13,27 % (Vorlage nutzt rechnerischen Sollzins ≈ 12,54 %, passend zu Klarnas Beispiel 12 × 89,10 € auf 1.000 €). „In 3 Raten“: zinsfrei, alle 30 Tage, erste Rate beim Kauf. Quelle: klarna.com/de/zahlungsmethoden/ratenzahlung/
- Raten bis heute gelten als bezahlt. Bei Abweichungen „Rate laut Vertrag“ eintragen.

## Installation auf dem iPhone

Die App braucht eine HTTPS-Adresse. Kostenlos z. B. über GitHub Pages:
1. Öffentliches GitHub-Repository anlegen (enthält nur den App-Code, keine Finanzdaten) und die Dateien hochladen.
2. Repository → Settings → Pages → Branch `main` / root → Save.
3. Die Adresse `https://<benutzer>.github.io/<repo>/` in **Safari** auf dem iPhone öffnen → Teilen → **Zum Home-Bildschirm**.

Backups: Mehr → Backup exportieren (JSON) – sinnvoll, da iOS Web-App-Daten bei langer Nichtnutzung löschen kann.
