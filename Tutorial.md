<h2>ViewPort</h2>
<p>
Que es el viewPort?
Es la zona de la pantalla en la que renderitza. D'aquesta manera pots dividir la pantalla en diferents zones.
</p>
<hr>
<p>
Com afecta això al nostre motor?
Comptant que tenim dos modes d'execució normal i debug.<br>
En Normal es fa un display del viewPort del joc i en versions futures també del minimapa.<br>
En Debug es fa un display dels 3. Un, el mas gran es el display de l'editor. I dins, estaria el viewport del joc.<br>
En el viewPort del joc que esta dins del viewPort de l'editor es veuran les coses amb el mateix tamany, ergo es veura una porció mes petita del món.<br>
</p>
<hr>
<h3>
<b>Advertencies!</b>
</h3>
A partir d'ara s'ha de vigilar amb les posicions. Sempre han de ser relatives al tamany i la posició del viewPort.<br>
S'ha de vigilar també amb la raó del viewPort, sempre ha de ser 16:9<br>
