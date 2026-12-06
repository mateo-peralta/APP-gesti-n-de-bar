# Ecosistema Digital · marcha blanca

App web de un solo archivo (`index.html`) + base de datos en Supabase + hosting gratis en GitHub Pages.
Arranca **limpia**: sin catálogo, sin eventos ni recetas de ejemplo. Solo quedan las tareas de apertura/cierre.

## 1. Crear el proyecto Supabase (≈10 min)
1. supabase.com → **New project** (región más cercana, anota la contraseña de la base).
2. **Authentication → Providers → Email**: deja Email activo y **desactiva "Confirm email"**
   (los usuarios se crean como `usuario@ecosistema.app`; no son correos reales).
3. **SQL Editor → New query**: pega y ejecuta, en este orden, `sql/08_base_nube.sql`.
4. **Authentication → Users → Add user → Create new user**:
   correo `peralta.m@live.com`, una contraseña (mín. 6), marca **Auto Confirm User**.
5. SQL Editor: ejecuta `sql/09_primer_usuario.sql`. Debe mostrar tu fila con rol `creador`.
6. **Project Settings → API**: copia *Project URL* y la clave **anon public**.

## 2. Configurar la app
Edita `config.js` y pega la URL y la anon key (nunca la `service_role`).
Si `config.js` conserva los textos `TU-...`, la app funciona en modo local de prueba (datos en el navegador).

## 3. Publicar en GitHub Pages
1. Crea un repositorio nuevo (puede ser privado con plan Pro, o público: el código no contiene secretos; la anon key es pública por diseño).
2. Sube a la raíz: `index.html`, `config.js`, `.nojekyll`, `manifest.webmanifest`, `sw.js` y la carpeta `icons`.
3. **Settings → Pages → Deploy from a branch → main / (root)**.
4. En 1–2 min queda en `https://TU-USUARIO.github.io/TU-REPO/`.
5. En el celular: abrir el enlace → "Agregar a pantalla de inicio".

## 4. Primer uso
Ingresa con tu correo (peralta.m@live.com) y tu contraseña → **Administración → Panel de control → Usuarios** → crea al equipo
(contraseña mín. 6). Vincula cada usuario con su persona de Horarios. Carga el catálogo de Inventario con
el importador de Excel y las existencias iniciales con un ingreso/conteo.

- Cambiar tu contraseña: Usuarios → botón de contraseña en tu fila.
- Cambiar la de otra persona: `sql/10_cambiar_clave.sql`.
- Quitar a alguien: botón Quitar (queda desactivado, no se pierden sus registros).

## 5. Lista de pruebas de la marcha blanca
- [ ] Mateo ingresa; el chip dice *Sincronizado*.
- [ ] Crear un bartender y un invitado; cada uno ve solo sus módulos.
- [ ] Bartender hace un pedido en DIARIO desde su celular → Mateo lo ve en otro dispositivo en segundos.
- [ ] Bodega entrega y descuenta; el stock cambia en ambos dispositivos.
- [ ] Dos personas editan lo mismo a la vez: no se pierde ninguno de los cambios (si tocan el mismo campo, gana el último en guardar).
- [ ] Cortar el wifi: aparece *Sin conexión · reintentando*; al volver se guarda solo.
- [ ] Invitado no puede editar nada.
- [ ] Generar un reporte (PDF/Excel) con datos reales.
- [ ] Descargar un respaldo (Administración → datos) antes de empezar cada semana.

## Límites conocidos (honestos)
- Los datos se guardan por módulo como documentos completos; con mucho historial de movimientos puede volverse lento. Pasado el mes de prueba conviene separar pedidos/movimientos en tablas.
- Las reglas del servidor bloquean escritura según el rol y los permisos por módulo, pero **dentro de un módulo editable** una persona podría alterar datos con herramientas técnicas (p. ej. un bartender con DIARIO escribe el documento de inventario completo). Para marcha blanca con equipo de confianza es adecuado; endurecerlo es una fase posterior.
- Todos los usuarios activos pueden *leer* todos los datos (incluidos costos) vía API, aunque la app les oculte módulos.
- "Borrar todo" y "Restaurar respaldo" están desactivados en modo nube (para no pisar datos compartidos).
- Si crear un usuario falla a medias (existe en Authentication pero sin perfil), complétalo en SQL: `insert into perfiles (id,usuario,nombre,rol) select id,'bea','Bea Barra','bartender' from auth.users where email='bea@ecosistema.app';`
