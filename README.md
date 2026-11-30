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



# Práctica de Configuración y Verificación de Correo (Gmail)

## 1. Parámetros de acceso IMAP en Gmail

| Tipo de Servidor | Dirección del Servidor | Puerto | Seguridad |
| :--- | :--- | :--- | :--- |
| **Entrada (IMAP)** | `imap.gmail.com` | 993 | SSL/TLS |
| **Salida (SMTP)** | `smtp.gmail.com` | 587 | STARTTLS (TLS) |

## 2. Diferencia entre IMAP y POP3

**IMAP** sincroniza el correo con el servidor, por lo que los mensajes se mantienen allí y se ven igual en todos los dispositivos conectados. **POP3** descarga el correo al dispositivo y suele borrarlo del servidor, por lo que no hay sincronización real entre varios aparatos.

## 3. Sesiones Simultáneas

*   **Cuenta A:** `[Tu cuenta de origen]`
*   **Cuenta B:** `[Tu cuenta de destino]`

*(Se han abierto dos sesiones simultáneas en el navegador).*

## 4. Envío de mensaje con etiqueta "institut"

*   **Acción:** Se ha enviado un correo desde la Cuenta A hacia la Cuenta B.
*   **Asunto:** Se ha incluido la palabra **"puig"** en el asunto.
*   **Etiqueta:** Se ha aplicado la etiqueta **"institut"** al correo.
*   **Verificación:** El correo ha llegado correctamente a la Bandeja de Entrada de la Cuenta B.

## 5. Respuesta desde la Cuenta B

*   **Acción:** Se ha respondido al correo recibido en la Cuenta B.
*   **Verificación:** La respuesta ha aparecido correctamente en la Cuenta A, confirmando el flujo bidireccional.

## 6. Verificación de SPF, DKIM y DMARC

Al inspeccionar los encabezados del correo original:

*   **SPF:** PASS
*   **DKIM:** PASS
*   **DMARC:** PASS

## 7. Rastreo de servidores (Received)

Al revisar las líneas `Received:` en los encabezados, se han identificado **[NÚMERO]** saltos de servidor.

*(Nota: Reemplaza `[NÚMERO]` con el conteo real que obtuviste al contar las líneas "Received" en los encabezados de tu correo).*

## 8. Tabla de pruebas

| Qué pruebas | Cómo | Qué esperas | Qué ha pasado |
| :--- | :--- | :--- | :--- |
| 1. Configuración IMAP | Revisar ajustes de Gmail | Servidores activos y puertos correctos | ✅ Correcto (IMAP activado) |
| 2. Envío de correo | Enviar de A a B con asunto "puig" | Correo llega a B | ✅ Recibido correctamente |
| 3. Etiquetado | Aplicar etiqueta "institut" | El correo tiene la etiqueta | ✅ Etiqueta aplicada |
| 4. Respuesta | Responder desde B | La respuesta llega a A | ✅ Respuesta recibida |
| 5. Autenticación | Inspeccionar encabezados | SPF, DKIM y DMARC sean PASS | ✅ Todos PASS |
| 6. Rastreo de rutas | Contar líneas "Received" | Identificar saltos de servidor | ✅ [NÚMERO] saltos contados |




