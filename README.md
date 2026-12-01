# Viaje-

## HERRAMIENTAS

| Eina | propòsit | target |
| :--- | :--- | :--- |
| **Gmail** | Per enviar correus i endreçar-los amb etiquetes i filtres | Particulars, estudiants i empreses |
| **Google Drive** | Un disc dur al núvol per guardar arxius i compartir carpetes | Estudiants, professors i equips de feina |
| **Google Drive** | Per escriure textos i editar-los entre diverses persones alhora | Estudiants, redactors i gent d'oficina |
| **Google sheets** | Per fer taules, comptes i gràfics fàcilment | Gent d'oficina, professors, estudiants o per controlar despeses |
| **Google Calendar** | Una agenda digital per apuntar cites o exàmens amb avisos | Estudiants, treballadors i qualsevol persona |
| **Google Clasroom** | Una classe online per penjar apunts, enviar deures i posar notes | Instituts, professors i estudiants |

---

## DIFERENCIA IMAP VS POP3

Amb IMAP, els correus es queden guardats al servidor (al núvol) i es van actualitzant al moment, així que pots veure els mateixos missatges i carpetes des del mòbil, la tauleta o l'ordinador. En canvi, POP3 et baixa els correus a un sol aparell i, normalment, els esborra d'internet, així que el que facis en un dispositiu no s'actualitza als altres.

---

## TAULA SERVEIS

| Parámetro | Servidor entrante (IMAP) | Servidor saliente (SMTP) |
| :--- | :--- | :--- |
| **Servidor** | `imap.gmail.com` | `smtp.gmail.com` |
| **Puerto** | `993` | `465` / `587` |
| **Seguridad** | `SSL` | `SSL` / `TLS` |
| **Autenticación** | Sí | Sí |
.


## Filtres al GMAIL
En primer lloc, fem clic a la icona "+" per crear una etiqueta nova

<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/d3572dac-78d6-42cb-a938-993a31521f09" />




Escrivim el nom de l'etiqueta, "Institut", i premem "Crear"

<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/e3cf96a7-43de-4a56-a8dc-a8c632e733e6" />




Fem clic a la icona dels tres punts, accedim a "Color de l'etiqueta" i triem el color verd

<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/dac41ca0-fe11-4380-a626-966d76ff6ee2" />




Fem clic a la icona de l'engranatge i accedim a "Mostra tota la configuració

<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/e417a03d-fc7a-4ca1-8612-92cde0bae41e" />




Accedim a l'apartat "Filtres i adreces bloquejades" i fem clic a "Crea un filtre"

<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/f01ec4e3-bfd3-48ff-b3ea-70a3d8b7ed3f" />




A l'apartat "Conté les paraules", hi escrivim "puig" hi li donem a "crear un filtre" 

<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/3e98c5ad-f853-4f3a-93e1-dd4d2c7c18d3" />




En aplicar etiqueta seleccionem "institut" i cliquem en "crear un filtre" 

<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/12f22752-34e1-4ab6-96dd-5398d5dde060" />




Ara en "conte les paraules" escrivim "publicitat" i cliquem a "crear un filtre"

<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/f0cf85cc-6e37-4c2a-87c6-87191a0bf316" />




Seleccionem "Omet de la safata d'entarada (archiva-ho)" y "en clasifica com a" seleccionem "promoció"

<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/d90afa2f-92e6-48d7-9695-2c74c9ab9a18" />




Ara tornem a crear un filtre i a "De" escribim "Rusben@elpuig.xeill.net OR Caridadcastillo@elpuig.xeill.net" i cliquem a "crear filtre"

<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/cb682a84-4e18-4dab-a25d-c3a46bececf7" />




Seleccionem "Marca sempre com important"

<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/d25d7a61-978d-4c04-b8b4-ba1e1dd599ee" />




Anem a l'apartat "general" de configuració, baixem fins al final i cliquem a "Resposta automatica activada" escribim la data, en assumptes "Vacances" i a missatge posem "Estic de vacances!"

<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/ae17d4d5-ab82-4d2c-83fd-fae662a34fa6" />


# Pràctica de correu electrònic (Gmail)

## 1. Configuració d'accés IMAP i paràmetres

L'accés IMAP està habilitat 

<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/2c919150-5300-4c04-b660-25ebc2f0e839" />


| Tipus de servidor | Adreça del servidor | Port | Xifratge / Seguretat | Autenticació |
| :--- | :--- | :--- | :--- | :--- |
| **Entrada (IMAP)** | `://gmail.com` | `993` | SSL/TLS | Obligatòria (usuari i contrasenya) |
| **Sortida (SMTP)** | `://gmail.com` | `465` (SSL) / `587` (TLS) | SSL/TLS | Obligatòria (usuari i contrasenya) |

## 2. Diferència entre IMAP i POP3

IMAP Mante els correus en el servidor de la nube, el que fa que sigui posible sicronitzar i veure la mateixa safata d'entrada a distints dispositius a la vegada 
POP3 descarga els correus directament a un dispositiu, el servidor els borra, perque els canvis que es fan en aquell equip no es sicronitzan amb ningun altre 


## 3. Missatge de compte A a B 

<img width="1859" height="1003" alt="imagen" src="https://github.com/user-attachments/assets/0e6b1f40-ddab-4154-bd3f-b6df62ab1826" />
## 4. Missatge de compte B a A

<img width="1327" height="690" alt="imagen" src="https://github.com/user-attachments/assets/fca36951-20ab-4293-88a3-52157bdcb7b3" />


---


## 5. Anàlisi de seguretat (SPF, DKIM, DMARC) i traçabilitat

al obrir l'opció "Mostra l'original" del missatge rebut s'han obtingut els resultats d'autenticació següents:

SPF:PASS amb la IP 209.85.220.41



DKIM:PASS amb el domini ://gappssmtp.com




DMARC:FAIL 


<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/fe0f2d56-9d4e-40dd-83e4-3af79b398dd0" />

<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/72ea5a2f-a257-4644-9869-e4cf6cf14210" />

Si mirem les capçaleres Received al codi font del correu, el missatge ha passat per 2 servidors abans d'arribar al destinatari



## 6. Taula de proves

| Què proves | Com | Què esperes | Què ha passat |
| :--- | :--- | :--- | :--- |
| 1. Accés IMAP | Entrant a Reenviament i POP/IMAP a la configuració del Gmail. | Veure si l'IMAP està activat d'entrada. | Està activat i va be. |
| 2. Dues sessions actives | Entrant al compte A des d'una finestra normal i al compte B des d'una d'incògnit. | Fer servir els dos comptes al mateix temps sense haver d'anar sortint i entrant. | Van tots dos alhora perfectament. |
| 3. Filtre i etiqueta | Fent un filtre per a l'assumpte «puig» i enviant un mail del compte A al B. | Veure si el correu entra a B directament amb l'etiqueta «institut». | Sí, ha arribat directe amb l'etiqueta «institut». |
| 4. Resposta de correu | Contestant el correu d'abans des del compte B al compte A. | Veure si la resposta arriba a la safata d'entrada d'A. | Sí, ha entrat perfectament al compte A. |
| 5. Seguretat (SPF/DKIM/DMARC) | Entrant a «Mostra l'original» dins del missatge rebut. | Veure si els tres protocols d'autenticació estan correctes. | SPF i DKIM surten com a PASS, en canvi el DMARC dona FAIL. |
| 6. Traçabilitat de servidors | Mirant i comptant quants Received: surten al codi font del mail. | Veure per quants servidors ha anat passant el correu. | Ha passat per 2


## VIATGE 
maps [Ver ruta por Roma en Google Maps](https://www.google.com/maps/dir/Aeropuerto+de+Roma-Fiumicino,+Fiumicino,+Roma,+Italia/Colosseu,+P.za+del+Colosseo,+1,+00184+Roma+RM,+It%C3%A0lia/Bas%C3%ADlica+de+Sant+Pere,+Piazza+San+Pietro,+00120+Citt%C3%A0+del+Vaticano,+Ciutat+del+Vatic%C3%A0/Fontana+di+Trevi,+Piazza+di+Trevi,+00187+Roma+RM,+It%C3%A0lia/Pante%C3%B3+d%27Agripa,+Piazza+della+Rotonda,+00186+Roma+RM,+It%C3%A0lia/Castillo+de+Sant%27Angelo,+Lungotevere+Castello,+Roma,+Italia/Galer%C3%ADa+Borghese,+Piazzale+Scipione+Borghese,+Roma,+Italia/Bas%C3%ADlica+de+San+Pablo+Extramuros,+Piazzale+San+Paolo,+Roma,+Italia/@41.8627437,12.3050435,11.96z/data=!4m50!4m49!1m5!1m1!1s0x1325f07938981467:0x77b0353830a03e8!2m2!1d12.2462384!2d41.7998868!1m5!1m1!1s0x132f61b6532013ad:0x28f1c82e908503c4!2m2!1d12.4922309!2d41.8902102!1m5!1m1!1s0x132f6061b7149b59:0x724bf077cd875283!2m2!1d12.4539367!2d41.9021667!1m5!1m1!1s0x132f6053278340d5:0xf676f1e1cc02bbb6!2m2!1d12.483313!2d41.9009325!1m5!1m1!1s0x132f604f678640a9:0xcad165fa2036ce2c!2m2!1d12.4768729!2d41.8986108!1m5!1m1!1s0x132f6057379538f3:0x608374a90f8c1d18!2m2!1d12.466276!2d41.9030632!1m5!1m1!1s0x132f610620030321:0x8269923f21a1e8f!2m2!1d12.4921417!2d41.9142103!1m5!1m1!1s0x13258a991c7d8553:0x1b64234389865c7a!2m2!1d12.4768211!2d41.8586972!3e0?entry=ttu&g_ep=EgoyMDI2MTEyMy4wIKXMDSoASAFQAw%3D%3D)
## GOOGLE SHEETS 
Full de càlcul amb el pressupost, gastos i total
[Ver hoja de cálculo en Google Sheets](https://docs.google.com/spreadsheets/d/14UgxIx-PHNrNMLt3ZieyzirQSETSwGCtTgpTptjlSZs/edit?usp=sharing)
## CALENDARIO 
<img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/3a93a221-59e8-4e1d-8197-201c552156e9" />
<img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/e82c099c-661e-4fcc-a5b4-f5c70562a7e5" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6580db99-ca90-4211-a867-e363ca3c1dd1" />

