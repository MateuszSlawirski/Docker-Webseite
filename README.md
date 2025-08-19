● Das "Works on my machine"-Problem: Welchen entscheidenden Vorteil bietet
dein Docker-Container im Vergleich dazu, wenn du einem Kollegen einfach nur
deinen Code-Ordner schicken würdest?

 Wenn ich nur den Code-Ordner schicke, ist das wie ein **Rezept** zu schicken. Mein Kollege muss dann selbst die richtigen Zutaten (also alle Programme und Versionen) zusammensuchen und hoffen, dass es klappt.

Mein Docker-Container ist wie eine **komplette Kochbox**: Da ist nicht nur das Rezept (mein Code) drin, sondern auch alle Zutaten, perfekt abgemessen und startklar. 
Er muss nix installieren, es läuft bei ihm sofort genauso wie bei mir. Problem gelöst.



● Blaupause für die Infrastruktur: Erkläre in deinen eigenen Worten, warum das
Dockerfile als "Infrastructure as Code" bezeichnet werden kann.


Ein Dockerfile ist wie ein **Kochrezept für einen Computer**. 

Früher hat man einen Server per Hand eingerichtet – alles mühsam zusammengeklickt. Jeder Server war am Ende ein bisschen anders.

***

Heute schreibst du in die `Dockerfile`-Datei einfach rein, was du brauchst:
* **Zutat 1:** Ein kleines Linux-Betriebssystem.
* **Zutat 2:** Das Programm X in Version Y.
* **Zutat 3:** Mein eigener Code-Ordner.



Dieses "Rezept" ist **Code**, weil jeder, der es benutzt, **automatisch und garantiert exakt denselben Computer** bekommt. Du klickst also nicht mehr, sondern du *beschreibst* die Infrastruktur in einer Textdatei. Das ist "Infrastructure as Code".



● Trennung von Code und Abhängigkeiten: Warum ist es (insbesondere bei
Node.js und Python) eine gute Praxis, die Abhängigkeiten (node_modules oder
virtuelle Umgebungen) nicht direkt in das Image zu kopieren, sondern sie durch
einen RUN-Befehl im Dockerfile installieren zu lassen?

Kopierst du den `node_modules`-Ordner einfach nur, ist da oft Zeug drin, das nur auf deinem Betriebssystem (z.B. Windows) läuft, aber im Linux-Container abstürzt.

Wenn du sie stattdessen mit einem `RUN`-Befehl im Container installierst, holt er sich immer die exakt passenden Pakete für sein System und alles funktioniert.


● Ports: Was ist der Unterschied zwischen dem Port, den du mit EXPOSE im
Dockerfile angibst, und dem Port, den du im docker run -p Befehl verwendest?

`EXPOSE` ist quasi nur ein Hinweisschild im Container, das sagt: "Hey, die Software hier drin *würde gerne* Port 80 benutzen." Es ist nur eine Notiz für dich, die aber nichts am Netzwerk ändert.


Der `-p` Befehl ist der entscheidende Teil: Er bohrt tatsächlich ein Loch von deinem PC zum Container und verbindet einen Port von außen (z.B. 8080) mit dem Port im Container (z.B. 80), damit du die Anwendung auch erreichen kannst.