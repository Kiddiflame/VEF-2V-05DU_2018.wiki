1) Ubuntu server er server version af Ubuntu stýrikerfinu, sem er byggt út frá Open Source "Linux" kerfinu. Ubuntu server er oftast notaður í "headless" mode, eða interface sem nýtur ekki GUI. Serverar af slíku tagi eru gerðir til að hýsa vefsíður og þjóna clientum sem sækja vefsíðuna.

2) Apache og Nginx eru bæði vefþjónar sem eru hannaðir til að vísa beiðnum frá notendum á rétta staði á ákveðnum server. Báðir vefþjónarnir hafa síni kosti og galla. Nginx er t.d. mun betri í að halda utan um servera og gögn sem eru static í eðli sínu og á auðveldara með að höndla mörg beiðni í einu. Apache hinsvegar ræður betur við dynamic content og notar færri modules í keyrslu, og er því hraðari í keyrslu en svipaðir vefþjónar

3)
  a) Common gateway interface(CGI) er meðal elstu application servers í bransanum og það hefur gott öryggi til framboðar, 
     en það er fremur úrelt vegna hversu hægt það er í keyrslu
  b) Mod_Python er dauður server nú, en meðan hann var í notkun var hann meðal helstu keppinautum CGI's vegna auknum 
     keyrslu hraða, og var seinna meir slept í staðinn fyrir server-a eins og uWSGI.
  c) Bæði FastCgi og SCGI voru byggð útfrá CGI servernum og voru báðar sitthvorar gerðir af kerfinu með sínum kostum, SCGI 
     bauð upp á frekari möguleika fyrir hönnuði og FastCgi var mun hraðar en bæði grunn CGI og SCGI.
  d) Mod_WSGI er mjög auðvelt í bæði download of install, sem er fært í að kærast án þess að hafa svo kallað "root" en 
     updates fyrir servera af þessu tagi taka lengri tíma en keppinautar og er bara einn hönnuður sem getur unnið við 
     svona server-a í einu.
  e) Gunicorn er létt í keyrslu og höndlar mjög vel margar beiðnir í einu frá ýmsum serverum, og er líka laggott fyrir 
     server manager að lagfæra og breyta hlutum án þess að slökkva á heilum server, frekar, er hægt að lýta á hvert app 
     sem serverin geymir fyrir sig
  f)

4)

5) Pip er package installer fyrir python forrit sem heldur utan um öll forrit sem hafa verið niðurhlaðin svo það er hægt að nýta það annarstaðar

6)

7)

8)

9)

10)