<div align="center">

<img src="src/assets/image/logo1.png" alt="Logo de GestHabit" width="110" />

# GestHabit

**Aplicación web para crear hábitos saludables, organizar tu día y seguir tu progreso.**

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-12-FFCA28?logo=firebase&logoColor=black)
![React Router](https://img.shields.io/badge/React_Router-7-CA4245?logo=reactrouter&logoColor=white)

[Capturas](#capturas) · [Funcionalidades](#funcionalidades) · [Instalación](#instalación) · [Estructura](#estructura-del-proyecto) · [Pendientes](#pendientes)

</div>

---

## Sobre el proyecto

GestHabit ayuda a estudiantes a cuidar su bienestar mientras llevan el ritmo de clases, trabajos y exámenes. Reúne en un solo lugar el registro diario de hábitos (hidratación, descanso, ejercicio, meditación), una agenda de actividades, estadísticas y un sistema de logros.

La interfaz está pensada primero para el móvil y los datos se guardan en Firebase.

## Capturas

| Inicio de sesión | Registro | Inicio | Actividades |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/login.png" alt="Pantalla de inicio de sesión" width="200" /> | <img src="docs/screenshots/registro.png" alt="Pantalla de registro" width="200" /> | <img src="docs/screenshots/inicio.png" alt="Pantalla de inicio con el progreso del día" width="200" /> | <img src="docs/screenshots/actividades.png" alt="Calendario y lista de actividades" width="200" /> |

| Estadísticas | Logros | Perfil | Asistente |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/estadisticas.png" alt="Gráficos de estadísticas" width="200" /> | <img src="docs/screenshots/logros.png" alt="Medallas y puntos obtenidos" width="200" /> | <img src="docs/screenshots/perfil.png" alt="Perfil del usuario" width="200" /> | <img src="docs/screenshots/chatbot.png" alt="Conversación con el asistente" width="200" /> |

<sub>Las capturas usan datos de demostración.</sub>

## Funcionalidades

- **Cuentas de usuario:** registro e inicio de sesión con correo y contraseña o con Google.
- **Configuración inicial:** tras registrarte con correo, la app pregunta tu género, edad, dificultades y metas.
- **Seguimiento diario:** suma avances de hidratación, descanso, cardio, fuerza, meditación, respiración y pasos con un toque.
- **Consejos de bienestar:** carrusel con recomendaciones e ilustraciones según tu perfil.
- **Agenda de actividades:** calendario mensual con hora, categoría y prioridad para cada actividad.
- **Estadísticas:** metas cumplidas en los últimos 15 días, progreso semanal y reparto de actividades por categoría.
- **Logros:** catálogo de 10 medallas con puntos y niveles de rareza.
- **Perfil editable:** datos personales y foto.
- **Asistente:** chat con respuestas predefinidas sobre hidratación, meditación, ejercicio y sueño.

## Tecnologías

| Área | Herramienta |
| --- | --- |
| Interfaz | React 19, CSS Modules, Font Awesome |
| Navegación | React Router 7 (`HashRouter`) |
| Autenticación | Firebase Authentication |
| Base de datos | Cloud Firestore |
| Compilación | Vite 7 |
| Calidad de código | ESLint 9 |
| Despliegue | GitHub Pages (`gh-pages`) |

## Instalación

Necesitas [Node.js](https://nodejs.org/) 20.19 o superior (o 22.12 o superior) y un proyecto de [Firebase](https://console.firebase.google.com/).

1. Clona el repositorio e instala las dependencias:

   ```bash
   git clone https://github.com/Guillermocr221/gesthabit.git
   cd gesthabit
   npm install
   ```

2. En la consola de Firebase, activa **Authentication** (proveedores *Correo electrónico/contraseña* y *Google*) y crea una base de datos de **Cloud Firestore**.

3. Reemplaza el objeto `firebaseConfig` de `src/firebase/firebaseConfig.js` con los datos de tu proyecto:

   ```js
   const firebaseConfig = {
     apiKey: "TU_API_KEY",
     authDomain: "tu-proyecto.firebaseapp.com",
     projectId: "tu-proyecto",
     storageBucket: "tu-proyecto.firebasestorage.app",
     messagingSenderId: "TU_SENDER_ID",
     appId: "TU_APP_ID"
   };
   ```

4. Inicia el servidor de desarrollo y abre <http://localhost:5173/gesthabit/>:

   ```bash
   npm run dev
   ```

> [!IMPORTANT]
> Configura las reglas de seguridad de Firestore para que cada usuario solo pueda leer y modificar sus propios datos. El repositorio no incluye un archivo de reglas.

### Scripts disponibles

| Comando | Descripción |
| --- | --- |
| `npm run dev` | Inicia el servidor de desarrollo |
| `npm run build` | Genera la versión de producción en `dist/` |
| `npm run preview` | Sirve localmente la versión de producción |
| `npm run lint` | Revisa el código con ESLint |
| `npm run deploy` | Publica `dist/` en la rama `gh-pages` (ejecuta antes `npm run build`) |

## Estructura del proyecto

```text
gesthabit/
├── docs/screenshots/     # Capturas de este README
├── public/               # Archivos estáticos
└── src/
    ├── assets/           # Imágenes e iconos
    ├── components/       # Componentes agrupados por módulo
    │   ├── Achievements/
    │   ├── Actividad/
    │   ├── Inicio/
    │   ├── Profile/
    │   ├── Stats/
    │   └── Welcome/
    ├── firebase/         # Configuración, autenticación y acceso a Firestore
    ├── pages/            # Login, registro, recuperación, bienvenida y home
    ├── routers/          # Definición de rutas
    └── views/            # Vistas internas de la aplicación
```

### Colecciones de Firestore

| Colección | Contenido |
| --- | --- |
| `usuarios` | Datos del perfil, dificultades y metas |
| `progreso_diario` | Avance de cada hábito por usuario y fecha |
| `actividades_usuarios` | Actividades programadas en el calendario |
| `logros` | Catálogo de medallas (se crea al abrir la vista de logros por primera vez) |
| `user_logros` | Medallas, progreso y puntos de cada usuario |
| `consejos` | Consejos del carrusel (opcional, hay textos por defecto) |
| `actividades` | Tarjetas de la pantalla de inicio (opcional, hay valores por defecto) |

## Pendientes

- [ ] Enviar el correo de recuperación de contraseña (hoy solo existe la pantalla).
- [ ] Exigir sesión iniciada en las rutas privadas.
- [ ] Evaluar automáticamente todos los logros (hoy se evalúan hidratación, cardio y actividades programadas).
- [ ] Mostrar una notificación al desbloquear un logro fuera de la vista de logros.
- [ ] Conectar el asistente a un servicio de IA.

## Contribuir

Las sugerencias y mejoras son bienvenidas. Abre un [issue](https://github.com/Guillermocr221/gesthabit/issues) para comentar tu idea, o haz un fork y envía un pull request.

## Autor

Desarrollado por [@Guillermocr221](https://github.com/Guillermocr221).
