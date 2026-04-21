# Manual de usuario: Tarjetas móviles

## ¿Qué son las tarjetas?

Las tarjetas son bloques de información que se muestran en la página principal (landing page). Cada tarjeta puede tener un título, un ícono, contenido detallado y un enlace. Algunas tarjetas pueden fijarse en la parte superior de la página.

---

## Acceder al editor

1. Ingresar al panel de administración de Sanity.
2. En el menú lateral, buscar la sección **"Tarjetas móviles"**.

---

## Crear una tarjeta nueva

1. Hacer clic en el botón **"+ New"** (o equivalente según la versión del panel).
2. Completar los campos según se describe en la sección [Campos de una tarjeta](#campos-de-una-tarjeta).
3. Hacer clic en **"Publish"** para que la tarjeta sea visible en la página.

> Si no se publica, la tarjeta queda en borrador y no se muestra en la página.

---

## Editar una tarjeta existente

1. En la lista de tarjetas, hacer clic sobre la tarjeta que se desea modificar.
2. Editar los campos necesarios.
3. Hacer clic en **"Publish"** para guardar y aplicar los cambios.

---

## Campos de una tarjeta

### Name *(requerido)*
Nombre interno de la tarjeta. **No se muestra en la página**, sirve únicamente para identificar la tarjeta dentro del editor.

### Title
Título visible de la tarjeta en la página. Si se deja en blanco, no se mostrará ningún título.

### ID *(requerido, único)*
Número identificador de la tarjeta. **No puede repetirse** entre tarjetas. Este número también se usa para fijar tarjetas en la parte superior (ver [Tarjetas fijadas](#tarjetas-fijadas)).

### Enabled
Casilla de activación. Si está marcada, la tarjeta **se muestra** en la página. Si está desmarcada, la tarjeta queda oculta sin necesidad de eliminarla.

### Modifiable
Campo de solo lectura gestionado por el sistema. Indica si la tarjeta puede ser modificada. No es necesario interactuar con este campo.

### Icon
URL de una imagen que se mostrará como ícono de la tarjeta. Debe ser un enlace web válido a una imagen (ej: `https://ejemplo.com/icono.png`).

---

### Link (enlace de la tarjeta completa)
Permite que toda la tarjeta sea clickeable y redireccione a una URL. Tiene dos sub-campos:

| Campo | Descripción |
|-------|-------------|
| **Type** | Tipo de enlace: `Interno` (ruta dentro de la página, ej: `/contacto`) o `Externo` (URL completa a otro sitio) |
| **URL** | La dirección a la que redirige al hacer clic en la tarjeta |

> Si este campo se deja vacío, la tarjeta no tendrá enlace global. Aún así pueden definirse enlaces en las filas del contenido.

---

### CSS Classes
Permite aplicar estilos visuales predefinidos a distintas partes de la tarjeta. Cada sub-campo acepta uno o más nombres de clase separados por espacio (ej: `card-rounded shadow-nohover`).

| Sub-campo | Parte de la tarjeta afectada |
|-----------|------------------------------|
| Title | Título de la tarjeta (`<h4>`) |
| Card | Contenedor principal de la tarjeta |
| Content | Área de filas de contenido |
| Image | Ícono o imagen de la tarjeta |

#### Clases disponibles

**Para el campo Card** (afectan el fondo o la forma del contenedor):

| Clase | Efecto |
|-------|--------|
| `card-rounded-top` | Redondea las esquinas superiores de la tarjeta |
| `card-rounded-bottom` | Redondea las esquinas inferiores de la tarjeta |
| `card-rounded` | Redondea todas las esquinas de la tarjeta |
| `shadow-nohover` | Agrega una sombra permanente a la tarjeta |
| `bg-teatro` | Aplica una imagen de fondo del teatro |
| `jeut-d` | Aplica una imagen de fondo JEUT-D |

**Para los campos Title, Content e Image:**

| Clase | Efecto |
|-------|--------|
| `card-rounded` | Redondea todas las esquinas del elemento |
| `text-black` | Fuerza el color del texto a negro |

> Se pueden combinar varias clases en el mismo campo separándolas con un espacio. Ejemplo en el campo **Card**: `bg-teatro card-rounded shadow-nohover`

---

### Content (contenido)
Lista de filas de información que componen el cuerpo de la tarjeta. Cada fila tiene:

| Campo | Descripción |
|-------|-------------|
| **Title** | Etiqueta o descripción de la fila (ej: "Teléfono", "Horario") |
| **Description** | Valor o detalle de esa fila (ej: "0800-999-1234", "Lunes a viernes de 9 a 17 hs") |
| **Link** | Enlace opcional para ese valor específico. Igual estructura que el enlace de la tarjeta: *Type* + *URL* |

Para agregar una nueva fila de contenido, hacer clic en el botón **"Add item"** dentro de la sección Content.

**Ejemplo de contenido:**

| Title | Description | Link |
|-------|-------------|------|
| Teléfono | 0800-999-1234 | (vacío) |
| Sitio web | www.ejemplo.com | Externo → `https://www.ejemplo.com` |

---

### Footer (pie de página)
Campos opcionales para el pie de la tarjeta.

| Campo | Descripción |
|-------|-------------|
| **Separator** | Si está marcado, muestra una línea separadora antes del pie |
| **Class** | Clase CSS para el pie. Se aplica tanto al separador como al texto. Acepta las mismas clases de la tabla anterior (ej: `text-black`) |
| **Content** | Texto que se muestra en el pie de la tarjeta |

---

## Tarjetas fijadas

Las tarjetas fijadas se muestran **siempre en la parte superior** de la página, independientemente del orden de las demás. Se permite fijar un máximo de **3 tarjetas**.

### Cómo fijar tarjetas

1. En el menú lateral del editor, buscar el documento **"Tarjetas fijas en parte superior"**.
2. Dentro del campo **"Tarjetas fijadas"**, agregar el **ID** de cada tarjeta que se desee fijar (el mismo número definido en el campo ID de la tarjeta).
3. Publicar el documento.

> Al eliminar un ID de esta lista, la tarjeta deja de estar fijada pero sigue apareciendo en el cuerpo principal de la página (si está habilitada).

---

## Ocultar o deshabilitar una tarjeta

Para ocultar una tarjeta sin eliminarla:

1. Abrir la tarjeta en el editor.
2. Desmarcar el campo **Enabled**.
3. Publicar los cambios.

La tarjeta dejará de aparecer en la página pero se conservará en el sistema.

---

## Eliminar una tarjeta

1. Abrir la tarjeta en el editor.
2. Hacer clic en el menú de opciones (ícono `···` o similar) y seleccionar **"Delete"**.
3. Confirmar la eliminación.

> Si la tarjeta eliminada tenía un ID incluido en la lista de tarjetas fijadas, se recomienda remover ese ID de la lista de fijadas para evitar inconsistencias.

---

## Preguntas frecuentes

**¿Por qué no se ve la tarjeta que acabo de crear?**
Verificar que el campo **Enabled** esté marcado y que se haya publicado (botón "Publish"). Los borradores no son visibles en la página.

**¿Puedo tener dos tarjetas con el mismo ID?**
No. El ID debe ser único. Usar IDs duplicados puede generar comportamiento impredecible en la página.

**¿Cuántas tarjetas puedo fijar en la parte superior?**
Un máximo de 3 tarjetas fijadas a la vez.

**¿El campo "Modifiable" puedo editarlo?**
No, es de solo lectura y lo gestiona el sistema.
