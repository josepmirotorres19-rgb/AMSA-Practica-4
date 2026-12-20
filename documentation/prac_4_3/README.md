# 4.3 Desplegament de l'API a AWS

## Pujar la imatge a ECR

Per poder executar l'API a AWS, primer he creat un repositori privat a ECR amb el nom amsa-api, a la regió us-east-1. He deixat el xifratge AES-256 i l'opció de poder reutilitzar l'etiqueta latest quan pugi una altra versió.

![Configuració del repositori][1]

![Repositori creat][2]

Des d'Ubuntu he connectat Docker al registre d'ECR amb les credencials temporals del laboratori. El missatge Login Succeeded confirma que hi he pogut accedir.

![Connexió de Docker a ECR][3]

Des del terminal he entrat a la carpeta del projecte i he creat la imatge amb docker build.

![Creació de la imatge][4]

He etiquetat la imatge amb l'adreça del repositori i l'he pujada amb docker push.

![Pujada de la imatge][5]

Per comprovar que era la mateixa imatge, he comparat l'inici de l'identificador que surt al terminal amb el que apareix a ECR. Tots dos comencen per 110c9af5. A ECR també es veu que la imatge ocupa 83,71 MB.

![Imatge amb l'etiqueta latest][6]

## Preparar la tasca

A ECS he creat la definició de tasca amsa-api-task i he seleccionat Fargate. Aquí és on s'indica quina imatge s'ha d'executar i amb quins recursos.

![Nom de la tasca i selecció de Fargate][7]

He indicat quins recursos necessita el contenidor. He triat Linux amb arquitectura x86_64, 0,5 vCPU i 1 GiB de memòria.

Com a rol d'execució he seleccionat LabRole perquè ECS pugui descarregar la imatge i enviar els registres a CloudWatch. El rol de la tasca l'he deixat buit perquè l'API treballa amb SQLite i aquí no necessita accedir a altres serveis d'AWS.

![Recursos i permisos][8]

Al camp de la imatge he enganxat l'adreça que m'ha donat ECR per a la versió latest. He marcat amsa-api com a contenidor essencial i he configurat el port 8000 amb TCP i HTTP, que és el que fa servir l'API.

![Imatge i port del contenidor][9]

He deixat activats els registres de CloudWatch per poder consultar què ha passat si el contenidor falla en arrencar.

![Registres de CloudWatch][10]

En desar la configuració, la primera revisió de la tasca amsa-api-task ha quedat activa.

![Primera revisió de la tasca][11]

## Crear el servei

A partir de la primera revisió de la tasca he creat el servei amsa-api-service.

![Nom del servei i revisió de la tasca][12]

He seleccionat el clúster de la pràctica i he triat Fargate perquè així puc executar el contenidor sense haver de configurar una màquina EC2.

![Clúster de la pràctica i Fargate][13]

He triat l'opció de rèplica i he indicat que vull una tasca en execució. D'aquesta manera, si s'atura, ECS n'arrenca una altra.

En seleccionar la xarxa amsa2526-vpc em sortien tres subxarxes. He tret les dues privades i he deixat només amsa2526-public-subnet1. També he seleccionat el grup de seguretat amsa2526-svc-sg i he activat la IP pública per accedir a l'API des del navegador.

![Configuració de la xarxa][14]

He configurat l'escalat automàtic perquè el servei pugui passar d'una a cinc tasques segons la càrrega. He triat el seguiment d'un valor objectiu.

![Mínim i màxim de tasques][15]

He fixat l'objectiu en un 70 % d'ús mitjà de CPU. Tant per augmentar com per reduir el nombre de tasques he deixat 300 segons de recuperació per evitar canvis massa seguits.

![Temps de recuperació][16]

## Provar l'API

Abans de fer les proves he esperat que ECS indiqués que ja hi havia una tasca en execució.

![Servei amb una tasca en execució][19]

Dins de la tasca he trobat la IP pública. En el moment de la prova era 54.160.231.238. Amb aquesta IP i el port 8000 he obert la pàgina /docs al navegador.

![IP pública de la tasca][18]

Primer he fet un GET a /users/ per veure si hi havia algun usuari. La resposta ha estat 200 i la llista estava buida.

![Llista buida abans de crear cap usuari][20]

Després he fet un POST a /users/ per crear un usuari amb el nom usuari_prova. L'API ha retornat el codi 201 i li ha assignat l'identificador 1.

![Creació de l'usuari de prova][21]

Per acabar he repetit el mateix GET del principi. Aquest cop la resposta ha estat 200 i a la llista hi apareixia usuari_prova amb l'identificador 1.

![Consulta amb l'usuari que acabo de crear][22]

En aquesta prova només hi havia una tasca en execució. Com que el fitxer de SQLite es guarda dins de la tasca, si l'aturo i n'arrenco una altra, l'usuari de prova es perd. Si s'executen diverses tasques alhora, cadascuna té la seva pròpia base de dades. La IP pública també pot canviar quan es torna a arrencar la tasca.

[1]: IMATGE%201.png
[2]: IMATGE%202.PNG
[3]: IMATGE%203.PNG
[4]: IMATGE%204.PNG
[5]: IMATGE%205.PNG
[6]: IMATGE%206.PNG
[7]: IMATGE%207.PNG
[8]: IMATGE%208.PNG
[9]: IMATGE%209.PNG
[10]: IMATGE%2010.PNG
[11]: IMATGE%2011.PNG
[12]: IMATGE%2012.PNG
[13]: IMATGE%2013.PNG
[14]: IMATGE%2014.PNG
[15]: IMATGE%2015.PNG
[16]: IMATGE%2016.PNG
[18]: IMATGE%2018.PNG
[19]: IMATGE%2019.PNG
[20]: 20.webp
[21]: 21.webp
[22]: 22.webp
