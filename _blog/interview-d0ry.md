---
title: "Balkonkraftwerk smart steuern, ohne Cloud und Elektriker"
date: 2026-12-03
category: Solarenergie
excerpt: "Martin ist Physiker und forscht am Helmholtz-Zentrum München an Immuntherapien gegen Blutkrebs. Mit Elektrotechnik hat sein Job also wenig zu tun. Hardware entwickelt er trotzdem, seit er im Studium als Hobby damit angefangen hat. Durch den Prototype Fund Hardware hat er D0ry gebaut: einen kleinen, batteriebetriebenen Lesekopf für den Stromzähler, mit dem auch Mieter*innen ihr Balkonkraftwerk und ihren Speicher steuern können. Lokal, offen und ohne Hersteller-Cloud. Besonders interessant an D0ry ist die hohe Reichweite. Über mehrere Stockwerke kann so der Stromzähler ausgelesen werden."
featured: true
image: "/assets/images/photos/blog/martin-d0ry.jpg"
---

<figure class="article-figure">
  <img src="{{ '/assets/images/photos/blog/martin-d0ry.jpg' | relative_url }}" alt="">
  <figcaption>Der Entwickler von D0ry, Martin Grosshauser.</figcaption>
</figure>

### Schritt 1: Auf ein offenes System setzen. Hängt der Wechselrichter an einer Hersteller-Cloud, ist er angreifbar und funktioniert nur so lange, wie der Hersteller ihn unterstützt. Bei D0ry liegen Code und Platinendesign offen, und alle Daten bleiben im eigenen Haushalt.

***Maximilian: D0ry wurde vom Förderprogramm für offene Hardware, dem [Prototype Fund Hardware](https://hardware.prototypefund.de/project/d0ry/), gefördert. Was ist D0ry und wieso entwickelst du das?***

**Martin**: Mit [D0ry](https://hardware.prototypefund.de/project/d0ry/) bekommt man die Kontrolle über die eigenen Stromdaten zurück. Das Gerät zeigt in Echtzeit, wie viel Strom der Haushalt gerade verbraucht, und verarbeitet diese Daten komplett lokal. Damit lassen sich kleine Wechselrichter steuern, also vor allem Balkonkraftwerke und Batteriespeicher. Vom Messen bis zum Steuern bleibt alles bei dir zu Hause. Du bist auf keine Hersteller-Cloud angewiesen, und die Angriffsfläche für Cyberangriffe und Datenlecks wird so klein wie möglich.

***Maximilian: Es gibt aber schon ähnliche Produkte. Was unterscheidet D0ry davon?***

**Martin**: D0ry ist einfach gehalten und Open Source. Jeder kann es installieren, und es macht genau eine Sache: Es stellt die Verbrauchsdaten bereit, die man für die Steuerung braucht, und zwar komplett lokal. Es werden keine Daten an irgendeinen fremden Server gesendet. Soweit ich weiß, gibt es dafür bisher keine fertige Lösung, die auch Open Source ist. Natürlich gibt es Module, mit denen man sich mit einem Arduino selbst einen Zählerleser zusammenbauen kann. D0ry ist dagegen als fertiges Paket gedacht, komplett herstellerunabhängig und ohne dass man selbst basteln muss. Außerdem habe ich Wert auf Sicherheit gelegt. Die Daten werden verschlüsselt.

***Maximilian: Warum ist es dir so wichtig, dass D0ry lokal funktioniert?***

**Martin**: Dieses Jahr fühlt sich ein bisschen an wie das schwarze Jahr der Cybersicherheit. Balkonkraftwerke und größere Solaranlagen wurden gehackt. Auch Geräte vom Hersteller Hoymiles. Es wurde sichtbar, wie hoch die Gefahr ist, wenn unsere Wechselrichter im Internet sind. Für mich sind diese Geräte kritische Infrastruktur. Es gibt eigentlich keinen Grund, sie ins offene Internet zu hängen. Wie viel Strom ich einspeisen soll, hängt nur davon ab, wie viel ich gerade verbrauche. Das lässt sich lokal regeln. Für einen einzelnen Haushalt mag das gar nicht so zentral sein. In der Summe ist es für das Stromnetz aber nicht gut, wenn sehr viele Wechselrichter nur halbsicher sind.

Dazu kommt die Unabhängigkeit. Es ist mein eigener Stromzähler, es sind meine eigenen Daten. Der Zähler hat eine standardisierte Schnittstelle, D0ry liest sie offen aus und stellt die Daten wiederum über offene Schnittstellen bereit, zum Beispiel für Home Assistant. So bin ich nicht darauf angewiesen, dass ein Hersteller freundlicherweise eine Schnittstelle anbietet, ich mir dort einen Account anlegen muss und er mir dann erlaubt, an meine eigenen Daten zu kommen.

<div class="pull-quote">
  <img src="{{ '/assets/images/icons/icon-quote.svg' | relative_url }}" alt="">
  <p>„Es wäre doch komisch, wenn dein Auto nur anspringt, wenn der Hersteller sagt: Okay, du darfst jetzt fahren.“</p>
</div>

***Maximilian: Lokal ginge vielleicht auch mit Geräten, die nicht technisch offen sind. Was bringt es, dass Code und Platinendesign zugänglich sind?***

**Martin**: Für mich persönlich geht es um Resilienz. Natürlich funktioniert auch ein Smart Meter von Fritzbox oder Shelly. Aber es wäre doch komisch, wenn dein Auto nur anspringt, wenn der Hersteller sagt: Okay, du darfst jetzt fahren. Immer wieder stoppen Hersteller den Support oder gehen pleite. Ich möchte, dass so etwas zuverlässig und langfristig funktioniert. Wenn man Wert auf eine resiliente Lösung legt, sollte es zumindest eine offene Alternative geben, bei der man die ganze Kette von Anfang bis Ende nachvollziehen kann.

Das ist auch aus Sicht des Stromnetzes wichtig. Wenn man sehen kann, wie die Steuerung implementiert ist, kann man auch beurteilen, was im schlimmsten Fall passiert. Ein bisschen Schwarzmalerei: Stell dir vor, sehr viele Wechselrichter oder Steuergeräte hätten eine Hintertür. Dann könnte jemand ihnen vorgaukeln, der Verbrauch sei plötzlich riesig. Alle fahren hoch, zwei Sekunden später ist der Verbrauch angeblich null, und alle fahren wieder runter. Da geht es um Gigawatt, und die Netzfrequenz gerät ins Wanken. Das kann das Stromnetz destabilisieren.

***Maximilian: Der offene Code macht also nachvollziehbar, ob das Gerät wirklich nur das tut, was es verspricht. Wer das nicht selbst kann, kann heute einen KI-Agenten drüberschauen lassen.***

**Martin**: Genau. Und gerade werden ständig und überall Sicherheitslücken gefunden. Man kann fast davon ausgehen, dass jede Software welche hat. Es gibt ja den Witz, dass bei IoT das S für Sicherheit steht. Viele Geräte waren mehr oder weniger ungeschützt und weil Exploits heute so viel einfacher sind, wird das jetzt richtig zum Problem.

Hersteller haben einen Anreiz, Lücken unter den Teppich zu kehren. Sie schaden dem Image und ein Produktrückruf ist das Allerschlimmste. Lieber hofft man, dass keiner etwas merkt, und wenn die Lücke dann ausgenutzt wird, heißt es: Sorry, blöd gelaufen. Bei Open Source ist das anders. Fehler lassen sich viel leichter finden, wenn man in den Quellcode schauen kann, statt einfach vertrauen zu müssen. Und niemand hat einen Grund, etwas zu vertuschen. Ist ein Fehler bekannt, kann man ihn schnell beheben.

### Schritt 2: Prüfen, ob sich die Steuerung lohnt. Ohne Akku läuft ein Balkonkraftwerk einfach mit voller Leistung. Erst mit Batterie braucht es D0ry: Dann wird nur so viel eingespeist, wie der Haushalt gerade verbraucht, und der Rest landet im Speicher.

***Maximilian: Für wen entwickelst du D0ry?***

**Martin**: Für Privathaushalte und vor allem für Menschen, die zur Miete wohnen. Bei der Energiewende haben Mieter\*innen bisher eher den Kürzeren gezogen, weil sie nicht so viel Platz haben und keine baulichen Veränderungen machen dürfen. Sie können keine PV-Anlage aufs Dach setzen, keinen fest installierten Wechselrichter einbauen und auch im Zählerschrank nichts verändern, etwa ein Smart Meter einsetzen.

Was Mieter\*innen am einfachsten machen können, ist ein Balkonkraftwerk und eine Batterie aufbauen, die man in die Steckdose steckt. Deshalb soll D0ry super einfach zu installieren sein. Man braucht keinen Elektriker und muss nichts fest verbauen. Man klemmt D0ry einfach auf die Schnittstelle am Zähler und liest nur aus, was dieser standardmäßig bereitstellt.

<figure class="article-figure">
  <img src="{{ '/assets/images/photos/blog/d0ry.jpg' | relative_url }}" alt="">
  <figcaption>D0ry im Betrieb, aufgeheftet auf einen Stromzähler.</figcaption>
</figure>

***Maximilian: Was genau ermöglicht D0ry? Für den Strom, den mein Balkonkraftwerk ins Netz schickt, bekomme ich ja kein Geld.***

**Martin**: Genau darum geht es. Wer ein Balkonkraftwerk ohne Akku betreibt, lässt es einfach die ganze Zeit mit voller Leistung laufen. Speichern kann man den Strom in diesem Fall ohnehin nicht. Das ändert sich, wenn eine Batterie dazukommt. Dann habe ich mehr Kontrolle über den Eigenverbrauch und D0ry kommt zum Einsatz. Mein Balkonkraftwerk liefert 800 Watt, bei großen Anlagen auch 2000 Watt Solarleistung. Wie viel davon geht ins Netz und wie viel in den Akku? Das Gerät an der Steckdose weiß nicht, wie viel der Haushalt gerade verbraucht. Es fliegt sozusagen blind.

D0ry misst genau das. Wenn niemand zu Hause ist, und das ist bei Mietwohnungen tagsüber oft so, liegt der Verbrauch fast bei null. Dann will ich nichts einspeisen, weil ich den Strom sonst verschenke. Stattdessen soll die Batterie laden. Komme ich nach Hause und koche mir einen Kaffee, steigt der Verbrauch. Jetzt soll die Anlage genau so viel einspeisen, wie ich gerade verbrauche, egal ob direkt vom Solarmodul oder aus der Batterie. Bei 200 Watt Verbrauch also genau 200 Watt. Nicht mehr und nicht weniger. Am Ende will ich bei null herauskommen, also weder Strom aus dem Netz ziehen noch welchen verschenken. Und um genau das zu erfassen, gibt es D0ry.

***Maximilian: D0ry ist also das Gerät, das am Ende dafür sorgt, dass sich der Akku überhaupt lohnt, weil es den Eigenverbrauch optimiert?***

**Martin**: Genau.

### Schritt 3: Zähler freischalten und Lesekopf anbringen. Das Funksignal reicht durch mehrere Stockwerke.

***Maximilian: Wie erklärst du D0ry jemandem, der sich mit Technik nicht auskennt?***

**Martin**: Jeder Haushalt hat einen Stromzähler. Sobald der digital ist, hat er eine Infrarot-Schnittstelle, über die man ihn auslesen kann. D0ry ist im Grunde ein Lesegerät, das man mit einem Magneten an diese Schnittstelle heftet. Es läuft mit Batterie, liest die Daten aus und funkt sie an ein Gateway. Das Gateway ist ein kleines Steuergerät. Es verbindet sich mit dem Wechselrichter, zeigt auf einem Display die Daten an und macht das Ganze steuerbar. Wer möchte, kann D0ry auch mit einer lokalen Smart-Home-Plattform wie Home Assistant verbinden und die Daten dort automatisiert verarbeiten. Mit dieser Lösung kann der Eigenverbrauch erhöht und mehr Geld gespart werden.

***Maximilian: Balkonkraftwerke sind vor allem in Städten interessant, für Menschen in Mietwohnungen. Die dürfen in der Regel nichts am eigenen Stromkasten ändern. Außerdem ist der Stromzähler oft im Keller und dadurch ein paar Stockwerke entfernt. Ein besonderer Punkt solcher Leseköpfe ist also die Reichweite. Wie weit kommt das Signal?***

**Martin**: Der Prototyp funkt per LoRa, und das hat eine ziemlich hohe Reichweite. Ein Mehrfamilienhaus ist kein Problem. In den ersten Tests ging das Signal problemlos durch sechs Geschossdecken. Bei Reichweitentests draußen, mitten in der Münchner Bebauung, hatte ich auf 100 Metern immer noch guten Empfang. Der typische Fall ist ja: Der Stromzähler hängt im Keller, und ich will die Daten trotzdem in meiner Wohnung im fünften oder zehnten Stock empfangen.

<div class="pull-quote">
  <img src="{{ '/assets/images/icons/icon-quote.svg' | relative_url }}" alt="">
  <p>„In den ersten Tests ging das Signal problemlos durch sechs Geschossdecken.“</p>
</div>

Das klappt sogar aus dem geschlossenen Zählerschrank heraus. Man hängt das Gerät samt Antenne einfach in den Metallschrank. Das klingt erst mal so, als wäre alles abgeschirmt, aber das Signal kommt trotzdem durch. Man muss also nichts durchbohren und keine Antenne nach außen legen.

Das Besondere am Design ist, dass sich diese Reichweite mit dem Batteriebetrieb verträgt. Stark senden kann man natürlich immer. LoRa braucht dabei aber relativ wenig Energie. Mit zwei AA-Batterien läuft D0ry mehrere Jahre.

### Schritt 4: Gateway neben den Wechselrichter stellen und verbinden.

***Maximilian: Wie richte ich D0ry als Laie ein, zum Beispiel mit einem Wechselrichter von Hoymiles?***

**Martin**: In der Minimalversion klemmst du den Lesekopf auf den Stromzähler und stellst das Gateway neben den Wechselrichter. Das Gateway spannt ein eigenes WLAN auf, das heißt dann zum Beispiel „Solar-WLAN“. In der App deines Wechselrichters stellst du ein, dass er sich mit diesem WLAN verbinden soll.

Die meisten Wechselrichter haben eine REST-API, also eine Schnittstelle, über die man mit ihnen sprechen kann. Darüber fragt das Gateway ab, wie viel der Wechselrichter gerade produziert und wie voll die Batterie ist. Zusammen mit den Daten vom Stromzähler sagt es ihm dann: Gib mir jetzt 600 Watt, jetzt 350 Watt und so weiter. D0ry übernimmt also die Steuerung. Mit Wechselrichtern von Hoymiles und Zendure funktioniert das bereits.

***Maximilian: Und wenn ich auch mit dem Handy oder über Home Assistant auf die Daten zugreifen will?***

**Martin**: Dafür ist das Gateway gebaut. Der Trick ist, dass der verbaute ESP32 in zwei WLANs gleichzeitig sein kann. Er spannt sein eigenes kleines, abgesichertes Netz nur für den Wechselrichter auf und ist zugleich ein ganz normales Gerät in deinem Heim-WLAN. Eingerichtet wird das wie bei einem Router: Das Gateway stellt eine kleine Webseite bereit, dort wählst du dein WLAN aus und gibst das Passwort ein. Danach taucht es als Gerät in deinem Netzwerk auf, und du kannst aus dem Heimnetz über die REST-API auf die Daten zugreifen.

Die Anbindung an Home Assistant habe ich ehrlich gesagt noch nicht ausprobiert. Ich habe selbst keinen Home Assistant und mich bisher auf die lokale Steuerung konzentriert. Wahrscheinlich ist MQTT dafür der einfachste Weg, technisch ist das nicht weit von der REST-API entfernt. Das ist jetzt der letzte Baustein, der noch fehlt.

### Schritt 5: Sicher betreiben. Der Wechselrichter hängt jetzt nur noch im abgeschirmten Solar-WLAN und nicht mehr im offenen Internet. Wer die Werte manipulieren will, muss physisch in den Keller und selbst dann geht im schlimmsten Fall nur etwas Akkuladung verloren.

***Maximilian: Der Lesekopf hängt im Keller, wo im Zweifel jeder rankommt. Wie schützt du das System vor Manipulation?***

**Martin**: Die LoRa-Funkverbindung zwischen Lesekopf und Gateway ist per Public-Key-Verfahren verschlüsselt. Die beiden Geräte sind fest miteinander gepaart, sie reden also nur miteinander. Würde jemand den Lesekopf in die Finger bekommen und den Schlüssel auslesen, könnte er dem Gateway falsche Zählerstände und Leistungswerte schicken. Das könnte er aber auch einfacher haben, indem er eine Infrarot-LED vor den Lesekopf hält. Mehr geht nicht. Fernsteuern lässt sich das Gateway über diesen Weg nicht.

Im schlimmsten Fall entlädt sich dadurch die Batterie, oder das Balkonkraftwerk speist 800 statt 600 Watt ein. Und dafür muss man physisch in den Keller. Damit kann man, glaube ich, leben. Man könnte zusätzlich prüfen, ob ein Zählerstand plausibel ist, und Werte verwerfen, die in einer Viertelstunde um den Faktor 3000 steigen. Das geht aber eigentlich schon über den Rahmen des Projekts hinaus.

***Maximilian: Und wenn D0ry künftig auch Steuerbefehle von außen annehmen soll, etwa bei dynamischen Stromtarifen?***

**Martin**: Die Steuerung beruht ausschließlich auf den Daten von Wechselrichter und Stromzähler. D0ry veröffentlicht Daten, lässt sich aber nicht von außen steuern. Das verringert die Angriffsfläche.

<div class="pull-quote">
  <img src="{{ '/assets/images/icons/icon-quote.svg' | relative_url }}" alt="">
  <p>„Intelligent steuern ja, aber ohne dass man per Knopfdruck von außen alle Wechselrichter ausschalten kann.“</p>
</div>

Perspektivisch wird Steuerung aber spannend. Mit flexiblen Stromtarifen stellt sich die Frage, wann man das E-Auto lädt oder den Speicher vollmacht. Dafür muss man wissen, wie viel Strom man gerade braucht, und D0ry ist ein Baustein für solche intelligenten Haushalte. Dann muss man genau überlegen, welche Steuerbefehle man akzeptiert. Ich finde, man sollte nicht beliebige Befehle sofort umsetzen, sondern sie zum Beispiel zufällig über 30 Sekunden verteilen. Sonst schalten alle zur gleichen Viertelstunde gleichzeitig, weil der Strom gerade günstiger wird, und das Netz bekommt jedes Mal einen großen Lastwechsel ab. Intelligent steuern ja, aber ohne dass man per Knopfdruck von außen alle Wechselrichter ausschalten kann.

### Schritt 6: Erfahrungen zurückgeben. Jeder Zähler und jeder Wechselrichter hat seine Eigenheiten. Wer D0ry mit dem eigenen Modell testet und meldet, wo es hakt, hilft dabei, dass daraus ein Plug-and-Play-Produkt für alle wird.

***Maximilian: Was braucht D0ry noch und wie können sich andere beteiligen?***

**Martin**: Die Seite zum Stromzähler ist mehr oder weniger fertig. Die Platine soll noch kleiner werden, und beim Gateway geht es jetzt um Integration und Schnittstellen, also um die Kommunikation mit Wechselrichtern und mit Home Assistant. Dann will ich die neue Revision veröffentlichen, damit Leute D0ry ausprobieren können. Funktional ist es. Die Frage ist aber, ob es das ist, was man im Alltag wirklich haben will, oder ob es noch Ecken und Kanten gibt.

Am meisten hilft es mir, wenn Leute D0ry mit unterschiedlichen Wechselrichtern und Stromzählern ausprobieren. Einen wirklich offenen Wechselrichter gibt es leider noch nicht. Man ist also auf die Schnittstellen der Hersteller angewiesen und manche Geräte lassen besser mit sich reden als andere. Ziel ist es, nach und nach die gängigen Modelle abzudecken. Am Ende soll D0ry ein Plug-and-Play-Produkt sein: auf den Zähler klemmen, Gateway neben den Wechselrichter stellen, fertig.

<div class="pull-quote">
  <img src="{{ '/assets/images/icons/icon-quote.svg' | relative_url }}" alt="">
  <p>„Theoretisch ist alles standardisiert, praktisch hat jeder Zähler so seine Macken.“</p>
</div>

Auch bei den Stromzählern gibt es Eigenheiten. Um die Schnittstelle freizuschalten, bekommt man vom Messstellenbetreiber eine PIN und jedes Modell will die etwas anders eingegeben haben. Theoretisch ist alles standardisiert, praktisch hat jeder Zähler so seine Macken. Ich habe gerade drei Zähler zum Testen, hoffentlich bald ein paar mehr. Wenn Leute sich dafür interessieren, D0ry bei sich ausprobieren und mir sagen, wo es hakt, wäre das das Allerbeste.

***Maximilian: Wie geht es weiter? Kann ich D0ry bald kaufen?***

**Martin**: Idealerweise soll man D0ry kaufen können. Offen ist, ob ich als One-Man-Show ein Hardware-Startup daraus mache oder ob sich jemand findet, der es produzieren möchte. Klar ist für mich: D0ry soll auch für Menschen nutzbar sein, die sich nicht selbst eine Platine fertigen lassen wollen.