# Feedback del Trabajo Práctico

**Equipo:** Grupo 18 — `ejercicio-48-grupo-18`

## Integrantes y participación

| Integrante            | Usuario                  | Commits identificados |
| --------------------- | ------------------------ | --------------------: |
| Nahuel Palacios       | `nahuelpalaciossalguero` |           15 (14 + 1) |
| Pablo Javier Conforti | `pablojconforti`         |                    12 |
| Uriel Bravo           | `urielbravo`             |            12 (8 + 4) |

Los tres integrantes registran participación.

---

## Resumen General

¡Muy buen trabajo, equipo! 👏 La API cubre las entidades y relaciones del MVP, aplica validaciones con Joi y presenta una organización clara en **routes, controllers, middlewares, schemas, models y utils**. También implementaron los **dos bonus**, con un desarrollo que contempla validación del contenido de las imágenes, limpieza de archivos y controles para el seguimiento entre usuarios.

Se destaca la creación de publicaciones con imágenes y etiquetas mediante una transacción, la normalización de tags, el uso efectivo del atributo virtual para ocultar comentarios antiguos y una colección de pruebas amplia.

Las pruebas complementarias encontraron algunos casos que falta contemplar: los pedidos sin body responden 500, la actualización de email no maneja el conflicto de unicidad, la edición de posts descarta las transformaciones de Joi y su respuesta vuelve a incluir comentarios antiguos. Además, las migraciones conservadas no representan el modelo actual. Son ajustes concretos sobre una entrega que tiene bastante trabajo bien resuelto.

## Fortalezas

1. **Separación de responsabilidades y reutilización**
   Las rutas componen validación de ids, búsqueda del recurso y validación del body antes del controlador. Los middlewares guardan las instancias encontradas en `req`, y `validarSchema` reutiliza el valor normalizado por Joi. La configuración y las operaciones con archivos tienen módulos propios.

2. **Creación de publicaciones con sus relaciones**
   `crearPost` verifica el autor y las etiquetas, y utiliza `sequelize.transaction()` para guardar el post, sus imágenes y sus tags. La relación Post–Tag tiene una tabla intermedia con clave primaria compuesta. En la prueba adicional con un tag inexistente se respondió **404** y no se creó la publicación.

3. **Atributo virtual aplicado al detalle del post**
   `Comment.visible` se calcula desde `fecha` y `COMMENT_MAX_MONTHS`, sin guardarse como columna. `GET /posts/:id` excluye los comentarios no visibles. Se verificó con comentarios recientes, de tres meses y de varios años; al cambiar el límite de seis meses a uno y reiniciar, el comentario de tres meses también dejó de aparecer. Los comentarios ocultos permanecieron almacenados.

4. **Normalización y controles sobre los datos**
   Los tags se recortan y convierten a minúsculas antes de comprobar duplicados. Los nicknames se recortan y tienen límites de longitud. Los textos formados solo por espacios se rechazan, las URLs se validan y los comentarios no aceptan fechas futuras. Además, se controlan los ids secundarios de imágenes, tags y usuarios seguidos.

5. **Bonus de upload con validaciones y limpieza**
   Se pueden subir varias imágenes mediante `multipart/form-data`. Se controla el tipo declarado y la firma inicial del contenido, y se contemplan límites de tamaño y cantidad. La colección verificó imágenes falsas y una carga mixta inválida sin dejar registros adicionales. Se comprobó que los archivos dejan de estar disponibles al eliminar una imagen, su publicación o el usuario autor.

6. **Bonus de seguidores completo**
   La relación autorreferencial se resuelve con `Follow` y dos asociaciones en `User`. Hay endpoints para seguir, dejar de seguir y consultar ambos lados de la relación. Se controlan usuarios inexistentes, seguimiento repetido y auto-seguimiento; el id del destinatario se convierte a número antes de compararlo. Al eliminar al usuario seguido, la relación también desapareció.

7. **Configuración y documentación con buen alcance**
   El README explica cómo iniciar desde cero, ejecutar las pruebas, utilizar los bonus y cambiar de motor instalando el driver correspondiente. Se incluye `.env.example`, DER y un OpenAPI con las **30 operaciones de negocio**. El arranque documentado sobre una base vacía funcionó mediante `sync()`.

8. **Pruebas que verifican comportamientos relevantes**
   La colección utiliza variables para los recursos de los recorridos principales e incluye assertions sobre estados y contenido. También verifica que los archivos subidos puedan consultarse y luego respondan 404 al borrarlos, además de comprobar cascadas y ocultamiento de comentarios antiguos.

---

## Observaciones

### Validaciones y manejo de errores

### Los pedidos sin body responden 500

**Estado:** ❌  
**Severidad:** 🟠 Media  
**Ubicación:** `src/middlewares/validarSchema.js`; `validarUsuario.js`; `validarPost.js`; esquemas de `src/schemas/`.

**Descripción:** Los campos internos de los esquemas son obligatorios, pero el objeto raíz no lo es. Joi admite `undefined` y después el controlador intenta leer propiedades de `req.body`. Los POST sin cuerpo a `/users`, `/posts`, `/comments` y `/tags` respondieron **500**. También ocurrió en los PUT sobre recursos existentes y al agregar una imagen por URL sin body. En cambio, los POST con `{}` respondieron correctamente **400**.

**Impacto:** Una entrada incompleta se informa como error interno y tiene un comportamiento distinto según se omita el cuerpo o se envíe un objeto vacío.

**Recomendación:** Exigir el objeto raíz mediante `schema.required()` o validar `req.body ?? {}`. Aplicar el mismo criterio en los tres middlewares. Como mejora de mantenimiento, pueden usar el middleware genérico también para usuarios y edición de posts, evitando diferencias entre implementaciones.

```js
const validarSchema = (schema) => (req, res, next) => {
  const { error, value } = schema.required().validate(req.body, {
    abortEarly: false,
  });

  if (error) {
    return res.status(400).json({
      message: "Datos inválidos",
      errores: error.details.map((detalle) => detalle.message),
    });
  }

  req.body = value;
  next();
};
```

Si adoptan una lista de errores como en este ejemplo, actualicen también el formato documentado en OpenAPI.

### La edición de usuario no contempla un email ya registrado

**Estado:** ❌  
**Severidad:** 🟠 Media  
**Ubicación:** `src/controllers/userController.js`, función `actualizarUsuario`.

**Descripción:** Al crear un usuario se comprueban tanto el email como el nickname. Al editarlo, solo se comprueba el nickname. Actualizar un usuario con el email de otro respondió **500**, porque la restricción `unique` de la base rechazó la escritura y el error cayó en el catch genérico.

**Impacto:** La integridad se conserva, pero un conflicto de datos esperado se presenta como una falla del servidor. El comportamiento tampoco coincide con el control que ya existe al crear usuarios.

**Recomendación:** Verificar si el email pertenece a otro usuario y permitir conservar el propio. Además, manejar `SequelizeUniqueConstraintError` para cubrir conflictos que ocurran entre la consulta previa y la escritura. Pueden responder **409**, o mantener el criterio de **400** que ya usan para duplicados de usuarios, siempre con un mensaje claro y documentación consistente.

### La edición de posts descarta el valor normalizado por Joi

**Estado:** ⚠️  
**Severidad:** 🟠 Media  
**Ubicación:** `src/middlewares/validarPost.js`; `src/routes/postRoutes.js`.

**Descripción:** `validarSchema` y `validarUsuario` asignan `value` a `req.body`, pero `validarPost` extrae solamente `error`. Aunque `postSchema` tiene `.trim()`, al editar con `descripcion: "  Editado  "` se guardó el texto con sus espacios externos. La creación del post sí lo normaliza.

**Impacto:** El mismo atributo tiene un tratamiento distinto al crear y al editar. La validación comprueba una versión transformada del dato, mientras el controlador utiliza la original.

**Recomendación:** Reemplazar `validarPost` por `validarSchema(postSchema)` en el PUT, o asignar el `value` devuelto por Joi. Mantener el rechazo actual de descripciones vacías y de campos que no se pueden modificar.

### Faltan respuestas JSON para errores generales y rutas inexistentes

**Estado:** 🔧 Mejora recomendada  
**Severidad:** 🟡 Baja  
**Ubicación:** `src/index.js`, después del montaje de las rutas.

**Descripción:** Los errores que manejan los controladores y el upload responden JSON, pero no hay un middleware global de errores ni uno final de ruta inexistente. Un JSON mal formado respondió **400** en HTML con el detalle de la excepción. Una ruta no definida respondió **404** también en HTML.

**Impacto:** El consumidor tiene que manejar distintos formatos de respuesta dentro de la misma API. Los errores de parseo tampoco siguen el formato de mensajes que ya utiliza el proyecto.

**Recomendación:** Agregar un middleware final de 404 y uno de errores con cuatro parámetros, conservando el código HTTP adecuado y devolviendo un mensaje JSON claro. El detalle técnico puede registrarse en el servidor.

### Consistencia de las respuestas

### La respuesta al editar un post incluye comentarios antiguos

**Estado:** ⚠️  
**Severidad:** 🟡 Baja  
**Ubicación:** `src/middlewares/buscarPostPorId.js`; `src/controllers/postController.js`, funciones `obtenerPost` y `actualizarPost`.

**Descripción:** El middleware carga todos los comentarios. El GET transforma la instancia y filtra los no visibles, pero el PUT devuelve directamente `req.post` después de actualizar. En la prueba, el GET excluyó correctamente el comentario de 2020 y la respuesta del PUT lo volvió a incluir, con `visible: false`.

**Impacto:** El requisito de ocultamiento está resuelto en la consulta de detalle, pero la representación del post devuelta por otra operación contiene información que esa consulta omite. Un cliente que actualice su estado con la respuesta de edición puede volver a mostrar comentarios antiguos.

**Recomendación:** Reutilizar una función que arme la representación del post y aplique el filtro cuando se devuelvan comentarios. Otra opción es devolver en el PUT únicamente los campos de la publicación actualizada, como documenta su esquema de respuesta.

La decisión documentada de devolver todos los comentarios en `/comments`, con su atributo `visible`, es válida: el enunciado pide ocultarlos al consultar la publicación y no exige eliminarlos ni ocultarlos en todas las consultas administrativas.

### Persistencia y arranque

### Las migraciones no representan el modelo actual

**Estado:** ⚠️  
**Severidad:** 🟠 Media  
**Ubicación:** `src/db/migrations/`; modelos de `src/db/models/`.

**Descripción:** El flujo documentado usa `sync()` y funcionó desde cero. Sin embargo, las migraciones incluidas crean una estructura diferente de la que utilizan los modelos:

- Users, Posts, Comments y Tags conservan una PK `id`, mientras los modelos usan `userId`, `postId`, `commentId` y `tagId`.
- La migración de User no crea `email` ni las restricciones actuales de nickname.
- Faltan campos `fecha` y claves foráneas en varias entidades.
- PostTag referencia `Posts.postId` y `Tags.tagId`, que esas migraciones previas no crean.
- No hay una migración para Follow.

Las seis migraciones terminaron sin error en SQLite, pero al iniciar la API sobre esa base, `GET /users` respondió **500** porque la estructura no coincide con los modelos. `sync()` sin alteración no corrige las tablas que ya existen.

**Impacto:** Quedan dos formas incompatibles de preparar la misma base. Al utilizar los archivos de migración, la aplicación no puede operar correctamente, aunque el comando informe que finalizó.

**Recomendación:** Actualizar las migraciones para que reproduzcan los nombres de claves, campos, restricciones y relaciones del modelo vigente. Definir y documentar un único flujo de preparación del esquema. El funcionamiento correcto mediante `sync()` ya está verificado; el ajuste corresponde a la consistencia de los archivos de persistencia que acompañan la entrega.

### Documentación, configuración y pruebas

### Ajustar algunos detalles de OpenAPI y del DER

**Estado:** 🔧 Mejoras recomendadas  
**Severidad:** 🟡 Baja  
**Ubicación:** `src/docs/swagger.yaml`; `src/docs/DER.drawio`; `src/config/index.js`.

**Descripción e impacto:** La documentación cubre todas las operaciones, pero hay detalles para alinear con la API:

- `servers.url` fija `http://localhost:3000`. Al cambiar `PORT`, la interfaz se puede abrir en el nuevo puerto, pero los pedidos de “Try it out” conservan el destino documentado. Conviene usar una URL relativa como `/`.
- La URL de las imágenes se documenta con `format: uri`, mientras el upload devuelve rutas relativas como `/uploads/archivo.png`. Conviene aclarar ambas variantes para representar los resultados reales del bonus.
- El DER muestra las relaciones principales y el seguimiento, pero a Post le falta el atributo `fecha` que utiliza el modelo. Revisar también los nombres de atributos y la identificación de claves para mantenerlo alineado con la implementación. Incluir una exportación en PNG o PDF facilitaría su consulta, además del archivo editable.
- `COMMENT_MAX_MONTHS` se interpreta mediante `parseInt(...) || 6`: valores como `6abc` se aceptan como 6 y los negativos pasan sin control. Conviene validar explícitamente un entero dentro del rango que decidan admitir, antes de iniciar.

**Recomendación:** Corregir estos puntos junto con los contratos de error que cambien al resolver las observaciones anteriores. La configuración para otros motores está bien contemplada y el README explica los drivers; no se verificó ejecutando un motor distinto de SQLite.

### Completar la repetibilidad de los primeros pedidos de la colección

**Estado:** 🔧 Mejora recomendada  
**Severidad:** 🟡 Baja  
**Ubicación:** `src/docs/unahur-api-collection.json`, primeros ocho pedidos y scripts de upload.

**Descripción:** Los primeros ocho pedidos no tienen tests y algunos utilizan `/users/1`, mientras los recorridos posteriores capturan ids en variables. Por eso, la ejecución exitosa de Newman no verifica automáticamente los resultados de esos primeros pedidos. Además, los scripts de upload construyen consultas adicionales leyendo `baseUrl` desde `collectionVariables`; los pedidos principales usan `{{baseUrl}}`, que sí puede tomar el valor enviado por `--env-var`.

**Impacto:** Al repetir sobre una base con datos, los ids fijos pueden dejar de representar al usuario recién creado. También se puede consultar un servidor distinto en las verificaciones adicionales de archivos si se cambia `baseUrl` solamente mediante una variable de entorno de Newman, como propone el README.

**Recomendación:** Capturar el id inicial y agregar assertions a esos pedidos. En los scripts usar `pm.variables.get('baseUrl')` para respetar la resolución de variables que también utilizan las URLs de los requests. Mantener las pruebas actuales de contenido, cascadas y archivos, que aportan valor.

## Conclusión

La entrega está **bien encaminada y tiene un alcance amplio**, con ambos bonus, pruebas automáticas útiles y decisiones acertadas sobre transacciones, asociaciones, normalización y gestión de archivos. El MVP funciona en los recorridos principales y el filtrado de comentarios está correctamente aplicado al GET de detalle.

Para cerrar la corrección, prioricen:

1. Rechazar los pedidos sin body antes de llegar a los controladores.
2. Manejar el conflicto de email al editar usuarios.
3. Unificar la validación de posts para conservar la normalización de Joi.
4. Evitar devolver comentarios antiguos en la respuesta de edición.
5. Alinear las migraciones con el modelo y esperar la preparación de la base antes de abrir el puerto.

Después pueden completar los ajustes de documentación y repetibilidad de pruebas. Hay una base sólida para seguir trabajando; estas correcciones van a mejorar la consistencia entre las validaciones, la persistencia y las respuestas de la API. 💪
