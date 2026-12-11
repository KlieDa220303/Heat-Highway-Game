## Heat Highway Videospiel-Konzept

Übersetzung schon früh bedenken DE, EN, ...
Mit ? markierte Sachen sind Ideen, die nicht zwingend inkludiert werden müssen.
Keine Kosten oder Geld im Spiel!

## Konzept Intro (Interactive Cutscene)

Der Spieler steht vor einer Heizung, der Raum ist von einer Schicht Eis umhüllt (oder ähnliche Effekte, Ziel der Spieler soll verleitet werden, den Heizknopf zu drehen).

In VR physisch drehen, Non-VR mit Button-Prompt (z. B. drücke E).

Danach geht das Spiel über in eine Top-down-Strategie-Sicht.

## Wie funktioniert das Spiel?/Ablauf

Auf einer ?Höhen-Karte von Linz steht das Fernwärme-Verteilerzentrum (Name nicht final), ein Gebäude, zu dem viele Fernwärmeleitungen angeschlossen werden können. Dieses Gebäude ist zu einer großen Heizung am Himmel verbunden, die den gesamten Verbrauch symbolisiert, diese glüht mehr oder weniger angepasst an den vom Spiel verlangten Output (an Wärme).

Das Fernwärmezentrum ist bereits an mehrere Gaskraftwerke verbunden, das Ziel des Spiels ist es, die Nutzung dieser nicht erneuerbaren Kraftwerke zu reduzieren, wenn die nicht erneuerbaren nicht gebraucht werden, hören sie auf zu rauchen und der Nebel im Spiel wird weniger.

Das Tutorial ist es, eine Müllverbrennungsanlage mit dem Verteilerzentrum zu verbinden (das könnte auch jeder andere Erzeuger sein). Das Ziel davon ist es, dem Spieler das Platzieren von Rohren beizubringen.

Danach poppen immer wieder Partnerfirmen auf, die man zum Zentrum verbinden soll. Um diese nutzbar zu machen, müssen Gebäude verwendet werden, die Gebäude werden auch, eines mit jeder Partnerfirma (passendes z. B. Firma liefert 130° -> Kombinator zum Abmischen) freigeschalter.

Man startet im Sommer zu Mittag, wo der Verbrauch niedrig ist, und spielt im ersten Level bis zum Abend, an dem der Verbrauch steigt. Danach geht es in den Winter über, in dem der Verbrauch höher ist, man spielt wieder von Mittag bis Abend.

Nach dem ersten Level sollte eine gewisse Infrastruktur mit Speichern stehen. Wenn zu viel produziert wird, wird die Hitze an die Luft oder Donau abgegeben, deswegen sollen Speicher gebaut werden.
Diese Speicher werden dann im Winter aufgebraucht und zur Not werden auch die Gaskraftwerke wieder eingeschaltet.

### Das Ziel

Das Ziel des Spiels ist es, die erneuerbaren Erzeuger so weit auszubauen, dass die nicht erneuerbaren nicht mehr benutzt werden müssen.
Es wird ein Score zurückgegeben und auf einem Ranking angezeigt.

## Spielgegenstände/Gebäude

### Rohre

Ein kurzes Rohr, das an beiden Seiten gezogen werden kann, um es zu verlängern, es snappt zu Verbinderpunkten, wobei eine Seite ein Verbraucher und die andere ein Lieferant sein muss, die echte Verbindung geschieht im Backend.
? Umso länger Rohre sind, desto mehr fällt die Temperatur bis zum Ende (nur leicht, immer unter 10 Grad z. B.).
Die Flowrate ist ein fixer Wert, der angezeigt wird und durch eine schnellere Animation oder Indikator auf den Rohren angezeigt wird.

### Fernwärme-Verteilerzentrum (Gebäude)

An dieses Gebäude werden alle Erzeuger angeschlossen, jeder Anschluss nimmt jede Flowrate, aber nicht jede Temperatur (Werte z. B. zwischen 90° und 110°) aus Gameplay-Gründen.
Das Verteilerzentrum ist zu der großen Heizung am Himmel verbunden.

### Die große Heizung im Himmel

Muss nicht wirklich im Himmel sein.
Ist eine Veranschaulichung des Verbrauches des gesamten Systems.
Verbraucht abhängig von Tageszeit (morgen und abends viel, zu Mittag wenig) unterschiedlich viel Hitze. ?Flowrate-Verbrauch

### Gaskraftwerke

Erzeuger
Nicht erneuerbare Kraftwerke, die viel CO2 verursachen. Der CO2-Ausstoß wird durch Rauch aus dem Schornstein und je nach Verbrauch mehr Nebel/Smog im Himmel oder über der Karte.
Wird der Smog verringert, kommt die Sonne raus und der Kontrast geht nach oben.
Das Ziel ist es, diese Kraftwerke nicht mehr zu benutzen.

### Partnerfirmen-Gebäude

Erzeuger
Poppen nacheinander auf ihren wirklichen Positionen (wo sie im echten Leben auch stehen) auf der Karte auf.
Sind erneuerbar (im Spiel).
Liefern je nach Firma mehr oder weniger Wasser mit einer gewissen Temperatur (Flow und Temp je Firma fix definiert).
Der Output ist immer konsistent.

### Speicher

Hat einen Input und einen Output.
Speichert eine gewisse Menge eingespeistes Wasser.
Gibt automatisch Wasser ab, sobald der Verbrauch steigt (über den Wert, der von erneuerbaren Quellen gedeckt werden kann).

### ?Wärmepumpe

Erhöht die Temperatur des eingespeisten Wassers.
?Kosten oder Downside (da wir keine Kosten erwähnen)

### Wärmekombinator

Hat 2 Inputs, gibt Wasser mit gemittelter Temperatur (abhängig von Flow) aus mit addiertem Flow.

<img width="1440" height="1152" alt="image" src="https://github.com/user-attachments/assets/3d4c6e46-51fe-4b61-b01a-4ee4e3be27f4" />
