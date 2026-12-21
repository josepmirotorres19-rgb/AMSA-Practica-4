# 4.4 Persistència de dades amb Amazon RDS

A l'apartat anterior l'API utilitzava SQLite. El problema era que les dades es guardaven dins del contenidor i es podien perdre quan ECS substituïa la tasca. Per solucionar-ho he configurat una base de dades PostgreSQL a RDS.

## Crear la base de dades

He seleccionat la plantilla de capa gratuïta i una instància en una única zona de disponibilitat.

![Plantilla i disponibilitat][1]

He triat PostgreSQL com a motor i he posat amsa-db com a identificador de la instància.

![Motor i identificador][2]

He seleccionat una instància db.t3.micro.

![Classe de la instància][3]

He configurat 20 GiB d'emmagatzematge SSD gp2 i he deixat desactivat l'escalat automàtic de l'emmagatzematge.

![Emmagatzematge][4]

He seleccionat la VPC i el grup de subxarxes de la pràctica. He deixat desactivat l'accés públic perquè la base de dades no sigui accessible directament des d'Internet.

![Connectivitat][5]

He seleccionat el grup de seguretat de la base de dades i he mantingut el port 5432, que és el que utilitza PostgreSQL.

![Grup de seguretat i port][6]

He deixat Database Insights en mode estàndard, amb una retenció de mètriques de 7 dies.

![Supervisió][7]

He posat amsa com a nom inicial de la base de dades i he deixat activat el xifratge.

![Nom de la base de dades i xifratge][8]

He activat les còpies de seguretat automàtiques amb un període de retenció d'un dia.

![Còpies de seguretat][9]

Un cop creada la instància, he esperat fins que ha aparegut com a disponible.

![Instància RDS disponible][10]

Des de l'apartat de connectivitat he obtingut el punt de connexió de RDS i he comprovat el port i el nom de la base de dades.

![Punt de connexió de RDS][11]

## Configurar la tasca d'ECS

He creat una nova revisió de la definició de tasca amsa-api-task. Perquè l'API utilitzi PostgreSQL en lloc de SQLite, he configurat les variables d'entorn PROD, DB_HOST, DB_PORT, DB_NAME, DB_USER i DB_PASSWORD.

He posat PROD a true, el punt de connexió de RDS a DB_HOST, el port 5432, amsa com a nom de la base de dades i postgres com a usuari. La contrasenya no apareix a la captura.

![Variables d'entorn][12]

He mantingut els recursos de la tasca anterior, amb 0,5 vCPU i 1 GiB de memòria. En desar la configuració s'ha creat la revisió 2.

![Segona revisió de la tasca][13]

## Actualitzar el servei

He actualitzat el servei amsa-api-service perquè utilitzi la revisió 2 de la tasca, mantenint una tasca desitjada.

![Actualització del servei][14]

He mantingut l'escalat automàtic entre una i cinc tasques, amb un objectiu del 70 % d'ús mitjà de CPU i 300 segons de recuperació en els dos sentits.

![Configuració de l'escalat][15]

He esperat que el desplegament acabés i que la nova tasca estigués en execució.

![Tasca en execució][16]

Als registres he comprovat que la nova tasca mostrava el missatge `Using production PostgreSQL database.` i que el servidor Uvicorn havia arrencat al port 8000.

![Registres de PostgreSQL][17]

## Provar l'API

He consultat la IP pública de la tasca, que en aquest moment era 18.206.174.24.

![IP pública de la tasca][18]

Amb aquesta IP i el port 8000 he accedit a /docs des del navegador.

![Documentació de l'API][19]

Primer he fet un GET a /users/. La resposta ha estat 200 i la llista estava buida.

![Consulta inicial][20]

Després he fet un POST a /users/ per crear l'usuari josep_amsa. La resposta ha estat 201 i l'API li ha assignat l'identificador 1.

![Creació de l'usuari][21]

He repetit el GET i he comprovat que l'usuari apareixia a la llista.

![Consulta de l'usuari][22]

## Comprovar la persistència de les dades

Per comprovar que les dades no es perdien en substituir el contenidor, he actualitzat el servei marcant l'opció de forçar una nova implementació.

![Nova implementació][23]

Quan ha acabat el desplegament, he comprovat que la tasca anterior estava aturada i que hi havia una nova tasca en execució.

![Substitució de la tasca][24]

He consultat la IP pública de la nova tasca. Aquest cop era 107.21.150.7.

![Nova IP pública][25]

He tornat a fer un GET a /users/ des de la nova IP. La resposta ha estat 200 i continuava apareixent josep_amsa amb l'identificador 1, sense haver de tornar a crear l'usuari.

![Comprovació de la persistència][26]

A diferència de l'apartat anterior amb SQLite, les dades es mantenen encara que ECS substitueixi la tasca, perquè es guarden a PostgreSQL fora del contenidor.

## Comprovar l'escalat automàtic

He comprovat que la política amsa-api-autoscaling continuava activa després d'actualitzar el servei i que el nombre de tasques es podia ajustar entre una i cinc.

![Política activa][27]

He revisat els detalls de la política i he comprovat que mantenia l'objectiu del 70 % de CPU i els períodes de recuperació de 300 segons.

![Detalls de la política][28]

Finalment he consultat les activitats d'escalat. Les activitats visibles apareixien amb estat correcte. En aquesta prova he verificat la configuració de la política, però no he fet una prova de càrrega per comprovar un augment real del nombre de tasques.

![Activitats d'escalat][29]

[1]: imatge%201.png
[2]: imatge%202.png
[3]: imatge%203.png
[4]: imatge%204.png
[5]: imatge%205.png
[6]: imatge%206.png
[7]: imatge%207.png
[8]: imatge%208.png
[9]: imatge%209.png
[10]: imatge%2010.png
[11]: imatge%2011.png
[12]: imatge%2012.png
[13]: imatge%2013.png
[14]: imatge%2014.png
[15]: imatge%2015.png
[16]: imatge%2016.png
[17]: imatge%2017.png
[18]: imatge%2018.png
[19]: imatge%2019.png
[20]: imatge%2020.png
[21]: imatge%2021.png
[22]: imatge%2022.png
[23]: imatge%2023.png
[24]: imatge%2024.png
[25]: imatge%2025.png
[26]: imatge%2026.png
[27]: imatge%2027.png
[28]: imatge%2028.png
[29]: imatge%2029.png
