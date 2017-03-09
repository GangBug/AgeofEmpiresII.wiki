<h2>Modes d'execució</h2>
Ara per ara tenim dos modes d'executar el joc.<br>
<ul>
<li>Normal -> En aquest mode s'imprimeix el joc de forma normal i per ara te la funcionalitat de fer un display de certes opcions de <b>debug</b> com imprimir els rectangles que engloben els components. <b>F1</b></li>
<li>Debug -> Per a executar el joc d'aquesta manera es necessari passar-li com a parametre la opció <b>-debug</b> d'aquesta manera el joc s'executarà en <a href="https://github.com/GangBug/AgeofEmpiresII/wiki/Tutorial#viewport">mode editor</a></li>
</ul>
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
<h2>Animacions</h2>
Per carregar animacions s'ha de pujar el png al zip (carpeta animation) junt amb el nou Units_data.xml editat. 
Al codi s'ha d'afegir la textura (png) al Start de M_Animation i al SetUnit d'Animation (i obviament afegir la nova classe a unit_type al Unit.h).
<hr>
<h2>Entity system</h2>
<p>
La idea d'aquest sistema és tenir una classe mare de la qual hereta qualsevol cosa que es vulgui posar a l'escena per tal d'aprofitar el polimorfisme. D'aquesta manera si es necessita una classe per fer qualsevol cosa que vagi a l'escena, aquesta hereta de Entity la qual disposa de funcionalitat que facilitarà la feina i té varis mètodes virtuals que pots sobreescriure.
Quan vulguis afegir funcionalitat per crear instàncies de la teva nova classe mira com es fa en el entity manager per tal d'assegurar-te que ho fas com cal.
</p>
<h3>Qué és una Entity?</h3>
<p>
Com ja s'ha dit Entity és una classe base per a totes les que hi hagin d'aparèixer a l'escena, aquesta consta d'algun atributs i mètodes per abstreure funcionalitat genèrica que només cal programar un cop, d'aquesta manera et podràs centrar en la funcionalitat específica de la teva classe.
</p>
<h3>Qué fa entity per tu?</h3>
<ul>
<li>Posicions i jerarquia.</li>
<p>

</p>
<li>Enable/Disable.</li>
<p>

</p>
<li>DrawQuad.</li>
<p>

</p>
<li>EnclosingBox.</li>
<p>

</p>
<li>Texture.</li>
<p>

</p>
<li>Métodes virtuals.</li>
<p>

</p>

</ul>

<h3>Info extra.</h3>
<p></p>





<hr>
<h3>
<b>Advertencies!</b>
</h3>
A partir d'ara s'ha de vigilar amb les posicions. Sempre han de ser relatives al tamany i la posició del viewPort.<br>
S'ha de vigilar també amb la raó del viewPort, sempre ha de ser 16:9<br>
