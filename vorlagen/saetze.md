# Sätze an die KI

Sechs Sätze zum Kopieren. Lies einen Satz, bevor du ihn deiner KI gibst.
Die KI findet nicht alles, und sie behauptet manchmal Dinge, die nicht stimmen. Ein Satz ersetzt das eigene Testen nicht.

## 1. Review: alle vier Fragen

In einem neuen Chat (/new):

```text
Geh meine App mit den vier Fragen durch: Was ist hier wertvoll? Was liegt offen herum? Wem glaubt die App? Wer darf was? Nenne zu jedem Fund Datei und Zeile und wie ich ihn selbst nachprüfe. Ändere noch keinen Code.
```

## 2. Fix

Ersetz die eckigen Klammern durch deinen Fund.

```text
In meiner App gibt es diese Lücke: [Was passiert]. So stellt man sie nach: [Schritte]. Erklär mir zuerst, warum das passiert. Schlag dann den kleinsten Fix vor, der das Problem auf dem Server löst, und schreib einen Test, der genau diesen Angriff prüft. Ändere nichts anderes. Hat meine App keinen Server, bau keinen ein: Sag mir, ab wann ich einen brauche.
```

## 3. Tests zuerst, Teil 1: nur die Tests

```text
Schreib nur die Tests für dieses Feature, auch für die Sonderfälle. Starte sie und zeig mir, dass sie rot sind. Dann stopp.
```

Jetzt du: Tests lesen, Checkpoint setzen.

## 4. Tests zuerst, Teil 2: jetzt bauen

```text
Jetzt bauen: eine Aufgabe nach der anderen, bis die Tests grün sind. Ändere keinen Test, damit er grün wird. Wenn ein Test falsch ist, sag es mir zuerst.
```

## 5. Zweiter Blick

In einem neuen Chat (/new):

```text
Prüf diese Änderung wie ein strenger Reviewer. Lies zuerst spec.md und den Diff. Passt sie zur Spec? Was fehlt in den Tests? Was ist unnötig kompliziert? Nenne nur, was kaputtgehen kann. Geschmack lass weg. Nenne Datei und Zeile. Ändere noch nichts.
```

## 6. Lernen statt abgeben

```text
Erklär mir zuerst die Idee, ohne Code. Dann bau es. Stell mir danach zwei Fragen dazu.
```
