#  Eine Einführung in die Prinzipien einer Single Page Application (SPA) (Designer)
<i>Als Single-Page-Webanwendung (englisch single-page application, kurz SPA) oder Einzelseiten-Webanwendung wird eine Webanwendung bezeichnet, die aus einem einzigen HTML-Dokument besteht und deren Inhalte dynamisch nachgeladen werden. Diese Art von Web-Architektur steht im Gegensatz zu klassischen Webanwendungen, die aus mehreren, untereinander verlinkten HTML-Dokumenten bestehen. Hierdurch wird allerdings die Grundlage geschaffen, eine Webanwendung in Form einer Rich-Client- bzw. Fat-Client-Verteilung zu entwickeln. Eine verstärkte clientseitige Ausführung der Webanwendung ermöglicht eine Reduzierung der Serverlast sowie die Umsetzung von selbstständigen Webclients, die beispielsweise eine Offline-Unterstützung anbieten.</i><br/>
https://de.wikipedia.org/wiki/Single-Page-Webanwendung <br/>

**-> Was heisst das nun?**<br/>

## Javascript und DOM Manipulation
Bei Gordan hattet ihr eine Einführung in JavaScript (https://tube.switch.ch/videos/9e9fa165). Da habt ihr auch angeschaut, wie man mit JavaScript auf das Document Object Model (kurz: DOM) zugreifen und es manipulieren kann. 
Das DOM stellt den ganzen Baum der HTML Seite dar https://www.w3schools.com/js/js_htmldom.asp.
Beispiel: 
<pre><code>let el = document.getElementById("demo");
</code></pre>
greift auf ein Element mit der ID demo zu. <br/>
Über folgenden Code verändet ihr den Inhalt des Elements:
<pre><code>document.getElementById("demo").innerHTML = "Hello World!";
</code></pre>
Über folgenden Code kreiert ihr ein neues Element und hängt es an das DOM:
<pre><code>let para = document.createElement("p");
let node = document.createTextNode("This is new.");
para.appendChild(node);
document.body.appendChild(para);
</code></pre>
Zusammengefasst: über JavaScript könnt ihr einzelne Teile oder das gesamte DOM verändern. <br/>
**-> Wieso ist das interessant?**
## HTTP Kommunikation
 ![HTTP](../wiki/assets/saps/http_1.jpg) <br/><br/>
 Ihr könnt die HTTP Kommunikation mit den Developer Tools untersuchen.
 ### Kurzübung
 Öffne im Chrome Browser einen neuen Tab oder ein neues Fenster. Öffne die Developer Tools und wähle den Tab 'Network'. Stelle sicher, dass die Record Funktion aktiviert ist. Dann gibst du als URL https://www.hslu.ch ein und schaust dir die Aufzeichnungen an. Wieviele Requests werden geschickt, wieviele MB geladen? Welche Datei dauert am längsten? Was wurde aus dem Cache geladen? Dann kannst du die Aufzeichnungen löschen und einen Menüpunkt anklicken. Du siehst, wie jeder Link neue Request schickt, die vom Server beantwortet werden.


## Vue.js
Vue.js ist ein JavaScript-Frameworks für SPAs (andere Möglichkeiten wären React.js oder Angular.js).
Typischerweise wird bei einem SPA initial eine einzelne HTML Page (und das Vue.js Bundle mit allen benötigten Ressourcen) an den Browser geschickt. Weitere Klicks und Seitenwechsel werden durch Vue.js abgefangen und über Austausch der entsprechenden Elemente bedient. Das führt zu einem viel schnelleren und flüssigeren Experience, die Web Applikation fühlt sich tendenziell eher wie Software an. <br/>
 ![HTTP Vue](../wiki/assets/saps/http_2.jpg)<br/>
 ![HTTP Vue](../wiki/assets/saps/http_3.jpg)<br/><br/>
 Der erste Request löst die folgenden Responses aus (Bild 1).
 Der zweite Klick löst keinen Request mehr an den Server aus, da er von Vue.js gehandhabt wird (Bild 2).<br/>
 ![HTTP Vue first Request](../wiki/assets/saps/vue-first.png)<br/>
 ![HTTP Vue Routing](../wiki/assets/saps/vue-second.png)<br/>