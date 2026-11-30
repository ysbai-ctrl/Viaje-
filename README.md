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
| **1. Accés IMAP** | Revisant l'apartat *Reenviament i POP/IMAP* a la configuració de Gmail. | Que l'accés IMAP estigui habilitat per defecte. | Està activat i operatiu. |
| **2. Dues sessions actives** | Obrint el compte A en una finestra normal i el compte B en una d'incògnit. | Poder gestionar tots dos comptes simultàniament sense tancar sessió. | Funcionen tots dos alhora correctament. |
| **3. Filtre i etiqueta** | Creant un filtre per assumpte «puig» i enviant un correu de A a B. | Que el correu arribi a B amb l'etiqueta «institut» aplicada. | Ha arribat etiquetat com a «institut». |
| **4. Resposta de correu** | Responent al missatge anterior des del compte B cap al compte A. | Que la resposta arribi a la safata d'entrada del compte A. | S'ha rebut correctament al compte A. |
| **5. Seguretat (SPF/DKIM/DMARC)** | Obrint l'opció «Mostra l'original» del missatge rebut. | Comprovar l'estat dels tres protocols d'autenticació. | SPF i DKIM apareixen en `PASS`, mentre que DMARC apareix en `FAIL`. |
| **6. Traçabilitat de servidors** | Cercant i comptant les línies `Received:` al codi font del correu. | Identificar el nombre de servidors pels quals ha passat el missatge. | Ha passat per **2** servidors. |



