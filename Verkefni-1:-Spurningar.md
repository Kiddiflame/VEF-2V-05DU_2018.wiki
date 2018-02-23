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

4) Application server fyrst of fremst myndar tengls milli serversins og python þýðandanum sem er notaður til að tengjast. Serverinn sjálfur keyrir ekki kóða, hann einfaldlega tekur bara við beiðnum til að senda notanda ákveðin gögn, sem eru síðan túlkuð í gegnum þýðanda. Vefþjónninn, eða Ubuntu í þessu tilviki, tekur við requests frá notanda og sendir svör til baka í gegnum app serverinn, sem ákveður hvaða gögn notandinn fær sem svar

5) Pip er package installer fyrir python forrit sem heldur utan um öll forrit sem hafa verið niðurhlaðin svo það er hægt að nýta það annarstaðar

6) Mesti munurinn milli HTTP 1.1 og 2.0 er hraðinn sem beiðnir eru 'process'-aðar frá notendunum. HTTP 2.0 er mun fljótari útgáfan meðal þessarra tveggja og voru ýmsum hlutum breytt til að framkvæma þetta, t.d header compression

7) SSH stendur fyrir Secure Shell, og er SSH meðal algengustu og öruggustu leiðum til að mynda tengingu frá ákveðnum einstaklingi og serverinum. SSH key er það sem er notað til að mynda þessa tengingu, og er þessi lykill algjörlega private. Er síðan búinn til 'public key' fyrir beiðnina sem fór á milli notanda og server, sem er sýðan encryptað. Er heppilegt að nota SSH key til að koma í veg fyrir security breach fyrir servera, ef eru einhver mikilvæg gögn sem mega alls ekki vera stolin.

8) Two-factor authentication er öryggisaðferð sem er notuð til þess hindra óheimilaðan aðgang að efni á netinu. Á ýmsum vefsíðum og forritum getur notandinn búið til sinn eigin reikning eða vefsvæði. Inná vefsvæði notenda eru oft viðkvæmar upplýsingar. Algengast gefur verið að verja þessar upplýsingar með því að láta notendan búa til lykilorð sem hann notar til þess að nálgast þær. Two-factor authentication myndar auka skref sem bætist við lykilorðið. Með öðrum orðum, þú þarf bæði lykilorðið og seinna skref auðkenningarinnar til þess að komast inná vefsvæði notenda. Algengustu Two-factor auðkenningarnar eru; Auðkenningarkóði sendur í SMS eða email notenda. Auðkennislykill sem notandi hefur í höndunum og býr til kóða. SSH lykill, t.d á USB kubbi.

9) Internet Protocol Version 6 er protocolið sem tekur við af IPV4. Helsti munurinn er sá að í IPV4 voru notuð 4 octects. Sem gerði IPV4 kleift að mynda u.þ.b 7 milljarða mismunandi IP tala. Þó svo að það hljómi sem nægilegt magn þá dugar það bara ekki í tækniöldinni sem við búum í þar sem hver manneskja er kannski með 2 eða 3 nettengd tæki sem hvert og eitt þarf IP tölu til að auðkenna sig á internetinu. IPV6 tæklar þennan vanda með því að nota Sextánundakerfið í stað Tugakerfisins. Í IPV4 voru notuð 4 octects. Hvert octect var með 255 sem hámarksgildi. Sem þýddi að 255^4 var stærsta IP tala sem IPV4 gat myndað. IPV6 bætir við "octet" sem kallast reyndar "hextet" í þessu tilfelli þar sem Sextánundakerfið er notað. IPV6 styður 3.4×10^38 mismunandi IP tölur. Helstu kostir IPV6 eru t.d að NAT tilheyrir sögunni. Gallar þess eru að í fyrstu getur verið erfiðara að vinna með og skilja það þar sem Sextándakerfið getur verið flóknara að skilja og lesa.


10)http://159.89.143.148:5000/