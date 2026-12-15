<p align="center">
  <img src="imagenes/00-logo.png" alt="Her" height="60">
</p>

<p align="center">
  <img alt="Plataforma" src="https://img.shields.io/badge/plataforma-Windows%2010%2F11-6a9bcc">
  <img alt="Versión" src="https://img.shields.io/badge/versi%C3%B3n-1.0-d97757">
  <img alt="Idiomas" src="https://img.shields.io/badge/idiomas-ES%20%C2%B7%20EU%20%C2%B7%20EN-788c5d">
</p>

# Her · Asistente de escritorio

**Her** es un asistente de escritorio para Windows que reúne en una sola ventana un chat con IA y varias herramientas del día a día: redactar y traducir textos, trabajar con PDF, enviar correos, apuntar eventos en la agenda, descargar vídeo o audio de YouTube y grabar la pantalla.

![Ventana principal de Her](imagenes/01-ventana-principal.png)

## Inicio rápido

1. **Descarga** `Her.exe` desde [Releases](https://github.com/jabitxu55/Her/releases/latest).
2. **Ábrelo** con doble clic (si Windows avisa, elige *Más información → Ejecutar de todas formas*).
3. **Elige un proveedor de IA** arriba a la derecha y pega tu clave en *Menú → Ajustes y claves API*.

¿Prefieres empezar sin configurar nada? Usa **OpenCode (local)**, que funciona gratis y sin clave.

## Qué puedes hacer

- **Chat con IA** sobre tus archivos, con varios proveedores (OpenCode local, Groq, OpenRouter, Claude o DeepSeek).
- **Redactar y traducir** textos y correos.
- **PDF**: convertir a Word, unir, extraer páginas e intercambiar con imágenes.
- **Correo y agenda** con avisos automáticos.
- **Crear documentos** en Word, PDF, PNG o JPG.
- **YouTube**: descargar vídeo (MP4) o solo audio (MP3).
- **Grabar** la pantalla o una ventana concreta.
- **Sugerencias al copiar**: analiza al instante lo que copias.

---

## Índice

- [Inicio rápido](#inicio-rápido)

1. [Descarga](#1-descarga)
2. [Instalación](#2-instalación)
3. [Primer arranque y configuración](#3-primer-arranque-y-configuración)
4. [Guía de uso](#4-guía-de-uso)
5. [Personalización](#5-personalización)
6. [Solución de problemas](#6-solución-de-problemas)
7. [Licencia](#7-licencia)

---

## 1. Descarga

1. Entra en la página de versiones: **[Releases](https://github.com/jabitxu55/Her/releases/latest)**.
2. En el apartado **Assets**, pulsa sobre el archivo **`Her.exe`** (o `Her.zip`) para descargarlo.

| Archivo | Enlace directo |
|---|---|
| Her (Windows) | [Descargar última versión](https://github.com/jabitxu55/Her/releases/latest/download/Her.exe) |

> **Requisitos:** Windows 10 u 11. No hace falta instalar Python. Para usar la IA necesitas conexión a internet (salvo el modo local de OpenCode).

---

## 2. Instalación

1. Guarda `Her.exe` en una carpeta de tu elección (por ejemplo, `Documentos\Her`).
2. Haz doble clic en `Her.exe` para abrirlo.
3. Si Windows muestra el aviso **"Windows protegió su PC"** (es habitual en programas sin firma digital), pulsa **Más información → Ejecutar de todas formas**.

No requiere instalador: para desinstalarlo basta con borrar el archivo y su carpeta.

---

## 3. Primer arranque y configuración

### 3.1. Elegir el proveedor de IA

Arriba a la derecha, el botón con el nombre del proveedor (por ejemplo, *OpenRouter*) abre la lista de proveedores disponibles:

![Selector de proveedor](imagenes/04-selector-proveedor.png)

| Proveedor | Coste | Necesita clave API |
|---|---|---|
| OpenCode (local) | Gratis | No (modo local) |
| Groq | Gratis | Sí |
| OpenRouter | Gratis | Sí |
| Claude | De pago | Sí |
| DeepSeek | De pago | Sí |

Desde este mismo menú también puedes elegir el **modelo de OpenCode**, activar **OpenCode API de pago**, y definir la **carpeta del proyecto** sobre la que trabaja el chat (o quitarla para usar solo chat).

### 3.2. Poner tus claves API

1. Pulsa **Menú → Ajustes y claves API**.
2. En la sección **Claves API**, pulsa **Poner…** junto al proveedor que quieras usar y pega tu clave.
3. Si aún no tienes clave, pulsa **Conseguir ↗** para ir a la web del proveedor.

![Ajustes y claves API](imagenes/12-ajustes.png)

En esta pantalla también puedes:

- **Prompt del sistema:** instrucciones fijas que recibe la IA en todas las conversaciones. Pulsa **Guardar** para aplicarlas.
- **Límite de tokens gratis:** tokens aproximados por modelo y sesión. Debajo se muestra cuántos llevas gastados y cuántos te quedan.
- Borrar una clave con **Borrar**.

> Una clave configurada aparece en verde como *configurada*; si no hay clave, se muestra *sin clave*. La clave de Groq se usa solo para el dictado por voz.

---

## 4. Guía de uso

La pantalla principal muestra todas las herramientas como botones. A la izquierda tienes tus **conversaciones**, agrupadas por proyecto, y el botón **+** para crear una nueva. Con **Esc** vuelves atrás.

### 4.1. Chat IA

Conversa con la IA y, si lo deseas, sobre los archivos de un proyecto.

![Chat IA](imagenes/05-chat-ia.png)

- **Barra lateral:** busca chats, organiza tus **proyectos** (por ejemplo, *General* o *github*) y consulta tus **chats**. En *Instrucciones del proyecto* puedes definir indicaciones propias de cada proyecto.
- **Cuadro de mensaje:** escribe y pulsa **Enviar**.
- **Micrófono:** dicta el mensaje por voz.
- **Clip:** adjunta archivos.
- **Skills:** activa instrucciones adicionales (ver [Skills](#52-skills)).
- **Selectores inferiores:** cambia de proveedor y de modelo sin salir del chat.
- **Contador de tokens:** abajo a la derecha verás los tokens usados y los que quedan.

### 4.2. Redactar y Traducir

- **Redactar:** escribe un correo o mensaje a partir de una idea breve.
- **Traducir:** elige el idioma de destino y pega el texto.

### 4.3. Pantalla (sugerencias al copiar)

Con la opción **Sugerencias al copiar** activada, al copiar un texto o una imagen aparece una pequeña miniatura en la esquina inferior derecha para analizarlo con la IA.

![Sugerencia al copiar](imagenes/02-sugerencia-al-copiar.png)

### 4.4. PDF

Herramientas para trabajar con archivos PDF:

![Herramientas PDF](imagenes/06-pdf.png)

| Opción | Qué hace |
|---|---|
| PDF a Word | Convierte a `.docx` editable |
| Unir varios PDF | Combina varios archivos en uno solo |
| Extraer páginas | Saca solo las páginas que elijas |
| PDF a imágenes JPG | Genera una imagen por página |
| Imágenes a PDF | Une varias fotos en un PDF |

### 4.5. Agenda

Crea eventos con aviso por correo.

![Agenda: nuevo evento](imagenes/07-agenda.png)

1. Escribe el **Título** y, si quieres, unas **Notas**.
2. Elige **Fecha**, **Hora** y **Duración** (los botones *Hoy*, *Mañana* y *+7 días* ayudan a rellenar la fecha).
3. Añade un **Lugar** (dirección o enlace), opcional.
4. Marca cuándo quieres recibir **Avisos**: 5 min, 15 min, 30 min, 1 hora o 1 día antes.
5. Pulsa **Enviar**.

> Requiere configurar antes la cuenta de correo y agenda (ver [Cuenta de correo y agenda](#53-cuenta-de-correo-y-agenda)).

### 4.6. Correo

Escribe, adjunta y envía correos desde la propia aplicación.

![Correo](imagenes/08-correo.png)

1. **Contactos:** elige un contacto de la lista para rellenar el campo *Para*, o pulsa **Añadir** para guardar uno nuevo (te pedirá nombre y correo). **Quitar** elimina el contacto seleccionado.
2. Rellena **Para**, **Copia** (opcional), **Asunto** y **Mensaje**.
3. Pulsa **Adjuntar archivos…** si quieres añadir documentos.
4. Pulsa **Enviar correo**.

### 4.7. Crear documentos

Genera documentos a partir de tu contenido:

![Crear documentos](imagenes/09-crear-documentos.png)

| Opción | Resultado |
|---|---|
| Crear documento Word | Editable, con títulos y tablas |
| Crear PDF | Listo para imprimir o enviar |
| Crear imagen PNG | Cartel, portada o diseño |
| Crear imagen JPG | Foto o diseño para compartir |
| Insertar fotos | Usa las fotos que tengas adjuntas |

### 4.8. YouTube

Descarga contenido de YouTube:

![YouTube](imagenes/10-youtube.png)

- **Descargar vídeo (MP4):** eliges calidad y carpeta de destino.
- **Descargar solo audio (MP3):** música, con etiquetas.

> Descarga solo contenido del que tengas derechos o permiso de uso.

### 4.9. Grabar

![Grabar](imagenes/11-grabar.png)

- **Grabar pantalla:** graba toda la pantalla.
- **Grabar ventana:** eliges una ventana y graba solo esa zona.

---

## 5. Personalización

Todas las opciones generales están en **Menú**:

![Menú](imagenes/03-menu.png)

| Opción | Descripción |
|---|---|
| Ajustes y claves API | Prompt del sistema, límite de tokens y claves |
| Cuenta de correo y agenda | Conecta tu cuenta para enviar correos y avisos |
| Skills instaladas | Gestiona las instrucciones extra de la IA |
| Voz | Voz de lectura (por ejemplo, *Elvira · España*) |
| Sugerencias al copiar | Activa o desactiva la miniatura al copiar |
| Tema claro / oscuro | Cambia el aspecto de la aplicación |
| Idioma | Español, Euskera o English |
| Transparencia / opacidad | Ajusta de 0 a 100 % |
| Arrancar con Windows | Inicia Her al encender el equipo |
| Ocultar en la bandeja del sistema | Mantiene Her en segundo plano |
| Salir del asistente | Cierra la aplicación |

### 5.1. Idioma

![Idioma](imagenes/14-idioma.png)

Disponible en **Español**, **Euskera** e **English**.

### 5.2. Skills

Las *skills* son instrucciones en formato Markdown que se añaden al prompt del asistente.

![Skills](imagenes/13-skills.png)

- Activa o desactiva cada skill con su interruptor.
- **Usar:** aplica la skill solo en la próxima pregunta.
- **Editar / Quitar:** modifica o elimina una skill.
- **Nuevo grupo:** agrupa varias skills para activarlas a la vez.
- Añade nuevas desde **Carpeta…**, **ZIP…**, **URL…** o **Nueva**.
- El contador inferior muestra cuántas están instaladas y activas, y cuántos caracteres ocupan en el prompt.

> Si el aviso indica que el prompt *se recortará*, desactiva algunas skills para que todas las instrucciones queden incluidas.

### 5.3. Cuenta de correo y agenda

Es necesario para que funcionen *Correo* y los avisos de *Agenda*. Se configura en **Menú → Cuenta de correo y agenda**.

![Configuración de cuenta](imagenes/17-cuenta-correo-agenda.png)

1. **Tu correo (Gmail):** escribe tu dirección de Gmail.
2. **Contraseña de aplicación:** no es tu contraseña normal de Gmail. Pulsa **Obtener contraseña de aplicación** para abrir la página donde crearla y pégala aquí.
3. **Enviar a (agenda):** dirección a la que se envían los avisos de los eventos de la Agenda.
4. **Servidor SMTP:** ya viene preparado para Gmail (`smtp.gmail.com`, puerto `465`, con **Usar SSL** marcado). Solo tendrías que cambiarlo si usas otro proveedor de correo.
5. Pulsa **Guardar**. **Borrar datos** elimina la cuenta guardada.

> **Cómo conseguir la contraseña de aplicación en Gmail:** primero activa la **verificación en 2 pasos** en tu cuenta de Google; después crea una contraseña de aplicación y cópiala en el campo correspondiente.

### 5.4. Temas

| Tema claro | Tema oscuro con fondo |
|---|---|
| ![Tema claro](imagenes/15-tema-claro.png) | ![Tema oscuro](imagenes/16-tema-oscuro-fondo.png) |

---

## 6. Solución de problemas

| Problema | Posible solución |
|---|---|
| Windows bloquea el `.exe` | Pulsa **Más información → Ejecutar de todas formas**. |
| La IA no responde | Revisa que el proveedor elegido tenga clave (*configurada*) en **Ajustes** y que haya conexión a internet. |
| Dice que no quedan tokens | Sube el límite en **Ajustes → Límite de tokens gratis** o cambia de proveedor. |
| Correo o Agenda no envían | Comprueba **Menú → Cuenta de correo y agenda**. |
| Las respuestas ignoran mis instrucciones | Puede haber demasiadas skills activas; desactiva algunas. |
| La ventana no aparece | Busca el icono de Her en la bandeja del sistema (junto al reloj). |

¿Algo más? Abre una incidencia en [Issues](https://github.com/jabitxu55/Her/issues).

---

## 7. Licencia

Her se distribuye para uso personal. Consulta el archivo `LICENSE` del repositorio para conocer los términos exactos. El código de terceros y las marcas mencionadas (Gmail, YouTube, etc.) pertenecen a sus respectivos propietarios.

---

<p align="center"><sub>Manual de Her · versión 1.0 · hecho para Windows</sub></p>
