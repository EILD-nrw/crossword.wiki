Die einzelnen Aufgaben des Trainers wurden als `Task`-Interface definiert und in der `Tasks.ts`-Datei in einer Liste abgespeichert.

## Aufbau des Aufgabenobjektes

### `word`

Word ist ein String der im eigentlich Puzzle angezeigt wird. Es ist das Wort was mit Hilfe des Hint erraten werden soll.

Beispiel:

```
word: 'aggregation'
```

### `hint`

Hint ist ein String der einen Hinweis auf das zu erratene Word geben soll.

Beispiel: 

```
hint: 'Besondere 1:n beziehung im EERM'
```

### `topic`

Topic ist eine Number die der ID eines Themenbereichs entspricht. Die einzelnen Bereiche sind in `src/Helper/Topics.ts` aufgelistet.

Beispiel: 

```
topic: 1
```


