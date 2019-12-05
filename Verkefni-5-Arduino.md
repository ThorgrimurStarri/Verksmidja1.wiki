Verkefni 5 Arduino

5.1 
[Arduino Pushbutton](https://github.com/ThorgrimurStarri/Verksmidja1/blob/master/Arduino1.mp4)
* Þá fer rafmagnið framhjá viðnáminu og það verður floating state
* Vegna þess að það passar að það sé ekki floating state
* Ég set if í low og else í high, sný kóðanum við.


5.2 
[Potentiometer Analog Input](https://github.com/ThorgrimurStarri/Verksmidja1/blob/master/Arduino2.mp4)
* Það er verið að vinna með high og low gildi.
* Það myndi breyta rosalega litlu vegna þess að analog pinni getur unnið eins og digital pinni.

5.3 
[Using the Serial Monitor] 
* Það á við um hversu hratt það sendir skilaboð til að hafa samskipti við aðra hluti, í þessu tilviki 9600 bitar á sekúndu, og ef ég breyti gildinu þá breyti ég hraða á samskiptunum.

5.4 
[Photoresistor (Analog Input)](https://github.com/ThorgrimurStarri/Verksmidja1/blob/master/Arduino4.mp4)
* "0, 1023" er inputið og "0, 255" er outputtið, semsagt fyrri tölurnar er hversu mikið hann mun skynja og hinar eru output hversu mikið ljós á að skila eftir því hversu mikið inputið er.

5.5 
[Ultrasonic Distance Sensor](https://github.com/ThorgrimurStarri/Verksmidja1/blob/master/Arduino5.mp4)
* Það les frá pinna og í þessu tilfelli echopin, les hvers konar merki á að lesa high eða low, í þessu tilfelli high, og seinasti dálkurinn er biðin í míkrósekúndum.

5.6 
[Mood Cue (servo motor)]
* Vegna þess að þéttarinn virkar sem rafgeymir fyrir mótorinn til að nota, þannig að þegar hann ræsir tekur hann hleðslu frá þéttinum sem og Arduino hafa.
* Vegna þess að stjórnkerfið á PWM staðpúlsum er ekki fær um að koma beiðnum yfir handahófskennt svið - verður að takmarka kortlagningu púlsbreiddar til stöðu og það er skynsamlega sett upp til að kortleggja eitthvað sem tengist gagnlegu sviðinu.

5.7
[Light Theremin (hátalari og ljósviðnám)]
* Frequency-ið er gefin upp í lotum á sekúndu, eða Hz. Duty cycles er prósent af þeim tíma sem merkið helst á háu stigi. Það er venjulega gefið upp sem hlutfall tímabilsins. Sem dæmi hefur 100MHz merki (100 milljónir cycles á sekúndu) 10 nanósekúndur duty cycle.
*Vegna þess að tíðni er mæld í "Cycles" og hz er ein "Cycle" á sekúndu.

