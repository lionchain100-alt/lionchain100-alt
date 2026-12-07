# Browser-Werkzeuge und kleine Prüffälle

Ich betreibe praktische Browser-Werkzeuge. Bei Auswahl- und Entscheidungshilfen interessieren mich verständliche Grenzen, nachvollziehbare Eingaben und das Verhalten beim Teilen einer Liste.

## Eigenes Projekt

Mein deutschsprachiges [glücksrad](https://gluecksrad.io/) ist ein kostenloses Zufallsrad ohne Anmeldung. Es unterstützt bis zu 24 Einträge pro Rad und eine Vollbildansicht. Typische Einträge sind Gruppenbezeichnungen, Wiederholungsfragen oder Aufgaben für einen Spieleabend.

Beim Teilen stehen die Einträge in der URL. Für öffentliche Beispielräder verwende ich daher neutrale Begriffe statt echter Personendaten.

## Ein kleiner URL-Prüffall

Dieses unabhängige JavaScript-Beispiel prüft nur den Round-trip einer geordneten Liste. Es ist kein Auszug aus dem Produktionscode und bildet nicht dessen URL-Format ab.

```js
import assert from 'node:assert/strict';

const wanted = ['Äpfel', 'A&B', 'C+D', 'Frage?', '100%'];
const query = new URLSearchParams({
  items: JSON.stringify(wanted)
}).toString();
const actual = JSON.parse(new URLSearchParams(query).get('items'));

assert.deepEqual(actual, wanted);
```

Ein solcher Test sollte Reihenfolge, Anzahl und Zeichen vergleichen. Eine zweite Prüfung gehört an die Kapazitätsgrenze: 24 Einträge vollständig erhalten, 25 verständlich ablehnen statt still abschneiden. Duplikate sollten nur nach einer ausdrücklich festgelegten Regel verändert werden, da sie bei einer Auswahl pro Listeneintrag die Gewichtung beeinflussen können.

Die Gleichheit einer geteilten Liste beweist noch keine gleichmäßige Zufallsverteilung. Dafür ist ein eigener Vertrag für die Auswahlfunktion nötig.
