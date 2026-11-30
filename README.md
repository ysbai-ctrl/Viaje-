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

![Configuració IMAP activada](img/captura1.png)

---

## 2. Diferència entre IMAP i POP3

IMAP Mante els correus en el servidor de la nube, el que fa que sigui posible sicronitzar i veure la mateixa safata d'entrada a distints dispositius a la vegada 
POP3 descarga els correus directament a un dispositiu, el servidor els borra, perque els canvis que es fan en aquell equip no es sicronitzan amb ningun altre 

---

## 3. Missatge Cuenta A i B 
En les dues comptes a funcionat be

<img width="1859" height="1003" alt="imagen" src="https://github.com/user-attachments/assets/0e6b1f40-ddab-4154-bd3f-b6df62ab1826" />

<img width="1327" height="690" alt="imagen" src="https://github.com/user-attachments/assets/fca36951-20ab-4293-88a3-52157bdcb7b3" />



---

## 4. Enviament de missatge amb «puig» i etiqueta «institut»

S'ha enviat un missatge des del Compte A cap al Compte B amb la paraula `puig` a l'assumpte i s'ha comprovat que el filtre hi aplica automàticament l'etiqueta **«institut»**.

![Missatge rebut amb l'etiqueta institut](img/captura3.png)

---

## 5. Resposta des del Compte B cap al Compte A

S'ha respost el missatge des del Compte B i s'ha verificat la recepció correcta a la safata d'entrada del Compte A.

![Resposta rebuda al Compte A](img/captura4.png)

---

## 6. Autenticació del missatge (SPF, DKIM i DMARC)

En obrir l'opció *Mostra l'original* del missatge rebut, es comprova que els tres protocols d'autenticació són correctes:

* **SPF:** `PASS`
* **DKIM:** `PASS`
* **DMARC:** `PASS`

![Resultats SPF, DKIM i DMARC](img/captura5.png)

---

## 7. Recompte de servidors (línies `Received`)

Revisant la capçalera tècnica a *Mostra l'original*, el missatge ha passat per un total de **[POSA AQUÍ EL TEU NÚMERO, ex. 3]** servidors (línies `Received:`).

![Línies Received a la capçalera](img/captura6.png)

---

## 8. Taula de proves

| # | Què proves | Com | Què esperes | Què ha passat |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Activació de l'accés IMAP | Accedint a *Configuració > Reenviament i correu POP/IMAP* del Compte A. | Que l'opció IMAP estigui habilitada per permetre la sincronització. | L'accés IMAP estava activat correctament. |
| **2** | Obertura simultània de dos comptes | Obrint el Compte A en finestra normal i el Compte B en finestra d'incògnit. | Poder gestionar tots dos comptes alhora sense conflictes de sessió. | Totes dues sessions han funcionat de manera independent. |
| **3** | Filtratge i etiquetatge automàtic | Enviant un correu de A a B amb la paraula «puig» a l'assumpte. | Que el missatge arribi al Compte B amb l'etiqueta «institut» aplicada. | El correu ha entrat a la safata de B amb l'etiqueta «institut». |
| **4** | Resposta i retorn de missatge | Fent clic a *Respon* des del Compte B sobre el missatge anterior. | Que la resposta arribi a la safata d'entrada del Compte A. | El Compte A ha rebut la resposta en pocs segons. |
| **5** | Autenticació del correu (SPF, DKIM, DMARC) | Obrint *Més > Mostra l'original* en un dels missatges rebuts. | Que els tres protocols d'autenticació indiquin l'estat `PASS`. | SPF, DKIM i DMARC han donat `PASS` tots tres. |
| **6** | Traçabilitat de servidors (`Received`) | Comptant les línies `Received:` a la capçalera de *Mostra l'original*. | Identificar el nombre de servidors intermedis que han processat el correu. | S'han comptat **[POSA EL TEU NÚMERO]** línies `Received:`. |


