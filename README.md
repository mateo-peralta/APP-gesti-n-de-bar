# Ecosistema Digital · marcha blanca

App web (`index.html`) + base de datos Supabase + hosting GitHub Pages. Arranca limpia, sin catálogo.

## Archivos que se suben a GitHub (raíz del repositorio)
`index.html`, `config.js`, `.nojekyll`, `manifest.webmanifest`, `sw.js`, carpeta `icons/` y carpeta `vendor/`.
(La carpeta `sql/` NO se sube: se ejecuta en el editor SQL de Supabase. Tampoco subas datos personales.)

## 1. Supabase (una vez)
1. **Authentication → Sign In / Providers → Email**: Email activo, **"Confirm email" desactivado**, **largo mínimo de contraseña 8 o más**.
2. **SQL Editor**: ejecutar en orden `sql/08_base_nube.sql` → (crear tu usuario en Authentication → Users → Add user, con *Auto Confirm User*) → `sql/09_primer_usuario.sql` (con TU correo) → `sql/11_endurecer.sql` → `sql/12_preferencias.sql` (guarda el color/tema de cada usuario) → `sql/13_fotos_recetas.sql` (fotos de las recetas).
3. **Project Settings → API**: copiar *Project URL* y la clave *publishable/anon* a `config.js`. Nunca la `secret` ni la `service_role`.
4. **Authentication → URL Configuration**: *Site URL* = la dirección de tu GitHub Pages.

## 2. Publicar
Subir los archivos a GitHub y activar **Settings → Pages → Deploy from a branch → main / (root)**.
En el teléfono: abrir el enlace en Chrome → Instalar app (iPhone: Safari → Compartir → Agregar a inicio).

## 3. Seguridad: lista de cuidado (importante)
- [ ] **Activa verificación en dos pasos (2FA) en tu cuenta de GitHub y en la de Supabase.** Quien controle tu GitHub controla el código de la app; quien controle tu Supabase controla los datos.
- [ ] **Registro cerrado**: cuando termines de crear al equipo, desactiva *Authentication → Sign In / Providers → "Allow new users to sign up"*. Para agregar a alguien, actívalo, crea el usuario en la app y vuelve a desactivarlo.
- [ ] Contraseñas de mínimo 8 caracteres; la tuya (Desarrollador) larga y única (14+).
- [ ] No pegues claves `secret`/`service_role` en ningún archivo ni en el chat.
- [ ] Revisa cada mes **Authentication → Users** y quita cuentas que no reconozcas; en la app, quita a quien ya no trabaje contigo (queda desactivado).
- [ ] Descarga un respaldo desde Administración al menos una vez por semana.
- [ ] Si alguien altera o borra datos: `sql/11_endurecer.sql` guarda versiones anteriores; ver instrucciones al final de ese archivo.

## 4. Uso
Entras con tu correo (Desarrollador) o con tu usuario simple (resto del equipo). Crea al equipo en Administración → Panel de control → Usuarios. Cambiar la contraseña de otra persona: `sql/10_cambiar_clave.sql`.

## 5. Lista de pruebas
- [ ] Ingreso y chip *Sincronizado*. [ ] Bartender y Invitado ven solo lo suyo.
- [ ] Pedido en DIARIO desde el celular, visible en otro dispositivo. [ ] Bodega entrega y el stock baja en ambos.
- [ ] Dos personas editando a la vez no pierden cambios. [ ] Sin wifi: *Sin conexión · reintentando* y luego se guarda solo.
- [ ] Un reporte PDF/Excel con datos reales.

## Límites conocidos
- Dentro de un módulo editable, una persona con herramientas técnicas podría alterar datos de ese módulo (el historial permite recuperarlos).
- Todos los usuarios activos pueden leer todos los datos por la API, aunque la app les oculte módulos.
- GitHub Pages no permite cabeceras de seguridad (anti-clickjacking). Si la app crece, conviene un hosting que las permita.
- Los datos se guardan por documentos completos; con mucho historial conviene separar en tablas.
- Lector de Excel (SheetJS 0.18.5) con avisos públicos de seguridad al abrir archivos manipulados: importa solo Excel propios.
