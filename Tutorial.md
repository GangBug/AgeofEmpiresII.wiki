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
Les entitats es distribueixen com un arbre, és a dir, totes parteixen d'un pare i poden tenir fills que és guarden en un vector. Per tant l'escena penja íntegrament d'una entitat arrel. Aquesta jerarquia ens permet controlar dos tipus de posicions de l'entitat dins del món: la local i la global.
<ul>
<li>Global: Aquesta és la que està en referencia del món i serà la posició on es pintarà en cas que ho hagi de fer.</li>
<li>Local: Aquesta està en relació a la posició del pare de tal manera que un objecte amb posició local 1, 1 fill d'un objecte amb posició global de 3, 2 tindrà una posició global de 4, 3.</li>
</ul>
Aquestes diferències i els càlculs implicats els calculen internament i no cal que te'n preocupis però pel bon funcionament has d'utilitzar els mètodes per setejar la posició que ja té entity en lloc de modificar directament les variables (són privades per això i és important que no es manipulin a la lleugera).
</p>
<li>Enable/Disable.</li>
<p>
Les entitats consten de dos estats: actives o inactives. Quan estan actives aquestes executen la seva lògica i es pinten en pantalla, al contrari no ho faran si estan inactius. Quan s'activen o desactiven es criden els mètodes corresponents que podràs sobreescriure per tal que la teva classe actuï com vulguis.

De nou per canviar aquest estat s'han d'utilitzar els mètodes que té entity per fer-ho:
<ul>
<li>Enable()</li>
<li>Disable()</li>
<li>SetActive(bool set)</li>
</ul<
</p>
<li>DrawQuad.</li>
<p>
És un rectangle que defineix la secció de la textura que s'ha de pintar en cas que en tingui de tal manera que per fer animacions simplement s'ha de canviar aquest rectangle des de la teva classe i automàticament s'actualitzarà al final del frame.
</p>
<li>EnclosingBox.</li>
<p>
La enclosing box és un rectangle que defineix l'espai mínim que ocupa l'entitat per utilitzar el quadtree(més info més abaix) i simular col·lisions simples. Aquest tamany s'hauria d'ajustar manualment amb l'ajuda del mode debug. En cas que no s'assigni s'utilitzarà el drawQuad automàticament.
</p>
<li>Texture.</li>
<p>
Totes les entitats tenen un punter a una textura, en el cas que li proporcionis una i el punter deixi de ser null, si l'entitat està activa es pintarà per pantalla en la posició global que tingui.
Per tant si vols imprimir qualsevol objecte de l'escena només cal que li proporcionis una textura i una secció a l'entitat, de la resta ja se n'encarrega el mateix sistema i no caldrà que te'n preocupis més(no més blits des de qualsevol part del codi!!).
</p>
<li>Métodes virtuals.</li>
<p>
Entity consta de varis mètodes virtuals que es criden automàticament quan toca de tal manera que els pots sobreescriure per fer la classe en concret que vols fer. A continuació la llista de quins són:
<ul>
<li>Destructor: No molt a comentar. Vigila si alocates memòria!!!</li>
<li>void OnStart(): De moment no es crida mai pero serà quan es carregui una escena.</li>
<li>void OnFinish(): Es crida abans de fer el delete de l'entitat.</li>
<li>void OnEnable(): Es crida quan passa d'inactiva a activa.</li>
<li>void OnDisable(): Es crida quan passa d'activa a inactiva.</li>
<li>void OnTransformUpdated(): Es crida quan s'han reajustat les posicions per si la teva classe ho ha de tenir en compte.</li>
<li>void OnUpdate(float dt): Aquest és el més important, ja que és on has de posar la lògica de la teva classe. És crida cada frame si l'entitat està activa.</li>
<li>void DrawDebug(): Aquí pots definir que es pintarà en el mode debug.</li>
<li>bool Save(): De moment no funcional.</li>
<li>bool Load(): De moment no funcional.</li>
</ul>
</p>

</ul>

<h3>Info extra.</h3>
<p>
- Les entitats tenen un nom al qual pots accedir i et pot ajudar en algunes coses.<br>

- <b>MAI</b> esborris directament una entitat. Si vols eliminar definitivament una entitat utilitza el mètode "Remove()" per que s'elimini de forma segura en el següent frame. En moltes ocasions surt més a conta desactivar l'entitat, ja que no es tindrà en compte per a res però no alterarà l'estructura de l'escena.<br>

- Pots canviar el pare d'una entitat amb el mètode "SetNewParent" que ja s'encarrega de tot.<br>

- Per crear instàncies de la nova classe mira entity manager i intenta seguir com es fa allà per tal de formar una espècie de factoria d'entitats.<br>

- Per més informació el codi està tot comentat.<br>
- Si vols fer alguna modificació estigues <b>MOLT</b> segur del que fas i preferiblement consulta-ho abans.
</p>

<hr>
<h3>
<b>Advertencies!</b>
</h3>
A partir d'ara s'ha de vigilar amb les posicions. Sempre han de ser relatives al tamany i la posició del viewPort.<br>
S'ha de vigilar també amb la raó del viewPort, sempre ha de ser 16:9<br>
