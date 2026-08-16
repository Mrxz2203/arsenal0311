# Arsenal FC Fan Club — Frontend

Aplicación web tipo "fan club" del Arsenal FC, construida en **React**. Incluye registro e inicio de sesión, y una sección principal con noticias, plantilla del equipo e información del club.

Este proyecto nació como un fork de un repositorio original que dependía de un backend en **FastAPI**. Fue migrado para funcionar **100% en el navegador**, sin servidor, usando `localStorage` como capa de persistencia — pensado para desplegarse como sitio estático (Vercel).

---

## Stack técnico

| Capa | Tecnología |
|---|---|
| Librería UI | React (Create React App) |
| Enrutamiento | `react-router-dom` |
| Estilos | CSS por componente (sin framework), fuentes `Oswald` / `Arsenal` vía Google Fonts |
| Persistencia | `localStorage` del navegador (sin backend) |
| Despliegue objetivo | Vercel (sitio estático) |

---

## Estructura del proyecto

```
src/
├── assets/                  # Imágenes (logo, fotos de equipo, fondos)
├── components/
│   ├── Welcome.js / .css    # Landing / página principal pública
│   ├── Login.js / .css      # Inicio de sesión (auth vía localStorage)
│   └── Register.js / .css   # Registro de usuario (auth vía localStorage)
├── PageAr/
│   ├── PrincipalAr.js / .css # Layout de la zona "logueada" (navbar + secciones)
│   ├── Newcome.js            # Sección de bienvenida dentro del club
│   ├── Team.js / .css        # Plantilla del equipo (datos estáticos)
│   ├── News.js / .css        # Noticias (datos estáticos)
│   └── About.js / .css       # Información del club (datos estáticos)
├── App.js / App.css          # Enrutador principal
└── index.js / index.css      # Punto de entrada
```

---

## Rutas

| Ruta | Componente | Acceso |
|---|---|---|
| `/` | `Welcome` | Pública |
| `/register` | `Register` | Pública |
| `/login` | `Login` | Pública |
| `/club` | `PrincipalAr` | Protegida (requiere `token` en `localStorage`) |

`PrincipalAr` redirige automáticamente a `/login` si no encuentra un `token` guardado.

---

## Autenticación (sin backend)

La autenticación original dependía de `POST /api/login` y `POST /api/register` sobre FastAPI. Se reemplazó por un esquema simulado enteramente en el cliente:

### Almacenamiento

- **`arsenal_users`**: array JSON con todos los usuarios registrados en ese navegador.
  ```json
  [
    { "nombre": "Mikel", "apellido": "Arteta", "email": "...", "usuario": "...", "password": "..." }
  ]
  ```
- **`token`**: cadena generada localmente (`btoa(usuario-timestamp)`) al iniciar sesión con éxito. Su sola presencia habilita el acceso a `/club`.
- **`usuario_nombre`** / **`usuario_apellido`**: datos mostrados en la navbar de `PrincipalAr`.

### Flujo de registro (`Register.js`)

1. Valida los campos (nombre, apellido, email con `@`, usuario, contraseña ≥ 6 caracteres, confirmación coincidente).
2. Verifica que `usuario` y `email` no existan ya en `arsenal_users`.
3. Si todo es válido, añade el nuevo usuario al array y lo persiste en `localStorage`.
4. Redirige a `/login`.

### Flujo de login (`Login.js`)

1. Valida que los campos no estén vacíos.
2. Busca en `arsenal_users` un registro con `usuario` y `password` coincidentes.
3. Si hay coincidencia, genera un `token` local y guarda nombre/apellido.
4. Redirige a `/club`.

### Cierre de sesión

`PrincipalAr.js` limpia `token`, `usuario_nombre` y `usuario_apellido` de `localStorage` al hacer logout.

---

## Limitaciones conocidas (por diseño)

- **No es multiusuario real**: los datos viven en el `localStorage` de cada navegador/dispositivo. Un usuario registrado en Chrome no podrá iniciar sesión desde Firefox u otra computadora.
- **Sin cifrado de contraseñas**: las contraseñas se guardan en texto plano dentro de `localStorage`. Aceptable para una demo/portafolio, **no apto para producción con datos reales**.
- **Sin validación de email real**: solo se comprueba que contenga `@`.
- **Manipulable desde consola**: cualquiera puede editar o borrar `arsenal_users` desde las DevTools del navegador.

Si en el futuro se requiere autenticación real y multiusuario, el siguiente paso natural sería reintroducir un backend (o un servicio como Firebase Auth / Supabase) y sustituir las funciones de `Login.js` / `Register.js` por llamadas HTTP reales, conservando el resto de la interfaz sin cambios.

---

## Cómo correr el proyecto localmente

```bash
npm install
npm start
```

Abre [http://localhost:3000](http://localhost:3000).

## Build de producción

```bash
npm run build
```

Genera la carpeta `build/`, lista para desplegar como sitio estático.

## Despliegue en Vercel

1. Conecta el repositorio de GitHub en Vercel.
2. Framework detectado: **Create React App**.
3. Build command: `npm run build` — Output directory: `build`.
4. No se requieren variables de entorno (no hay backend).

---

## Historial de cambios relevantes

- Migración de `Login.js` y `Register.js` de `fetch` a FastAPI → lógica basada en `localStorage`.
- Ajuste de placeholder en `Login.js`: "Código institucional" → "Nombre de usuario" (ya no aplica un login institucional).
- Botón "Cancelar" en `Login.js` renombrado a "Volver al inicio" para mayor claridad.
- Añadido enlace "← Volver al inicio" en `Register.js` (antes solo el logo permitía volver, de forma poco evidente).