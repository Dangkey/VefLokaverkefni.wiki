Vef Lokaverkefni<br>

Index.Html<br>
Kallar í öll Javascriptinn<br>

main.js<br>
Aðal javascript file sem við gerðum, það býr til allt scene og kallar í hinar javascriptirnar eins og THREE og<br> OrbitalControls inn í því<br>
init functionið er aðal function þar sem er búið til alla kassana, gólfið og bakgrunninn. Undir því er function sem heitir <br>createMesh fyrir hringina til að spawna hverjar 3 sec.<br>
onWindowResize function er svo function sem er notuð með öllu threejs og breytir render eftir stærð á browsernum.<br>
Svo er animate sem requestar animation frame og kallar í render, <br>
Síðast kemur render sem renderar öllu og kveikir á Physics.<br>

OrbitalControls er til að stjórna myndavélini með músinni <br>
Three.min.js er library fyrir WEBGL<br>
PhysiJS og Ammo.js er notað til þess að gera þyngdarafl<br>

Við ætluðum að láta það vera hægt að taka í kassana og henda þeim í aðra kassa en við hættum við það því við náðum ekki að láta það gerast án þess að það kæmu fullt af errors í console. Þessi errors komu af því að kassarnir voru að updateast á hverri millisekúndu og vissi ekki hvar inputið á músinni væri.


Næstu skrefinn í verkefninu væru að búa til leik úr þessu þar sem maður notar pointerlockcontrols og notar WASD til að controlla camera, sem maður reynir að komast upp í toppinn 
 
