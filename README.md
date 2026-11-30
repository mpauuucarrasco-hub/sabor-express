# Sabor Express — App de pedidos para restaurante (MVP)

**Metodología:** Modelo de Prototipos
**Escenario:** Aplicación móvil de pedidos para un restaurante de comida rápida.

## 1. Necesidad empresarial
El restaurante recibe pedidos por teléfono y WhatsApp, lo que genera errores en las órdenes,
tiempos de espera largos y nula visibilidad del estado del pedido para el cliente.
**Solución:** una app móvil donde el cliente consulta el menú, arma su carrito, confirma su pedido
y da seguimiento a su estado; y el restaurante administra sus productos desde la misma app.

## 2. Instalación en celulares (Android y iOS)
La app es una **PWA (Progressive Web App)**: una sola base de código que se instala en Android y
en iPhone, aparece con su ícono en la pantalla de inicio, abre a pantalla completa (sin barra del
navegador) y funciona **sin internet** gracias a su *service worker*.

### Paso 1 — Publicarla (una sola vez, gratis)
Para instalarse, la app debe estar en una dirección `https://`. Opción recomendada, **GitHub Pages**:
1. Crear una cuenta en github.com y un repositorio nuevo, por ejemplo `sabor-express`.
2. *Add file → Upload files* y subir: `index.html`, `manifest.json`, `sw.js` y la carpeta `icons/`.
3. *Settings → Pages → Branch: main → Save*.
4. En 1–2 minutos queda en `https://TU-USUARIO.github.io/sabor-express/`.

Alternativa: **Netlify Drop** (app.netlify.com/drop) — arrastrar la carpeta y listo.

### Paso 2 — Instalar en el teléfono
| Android (Chrome) | iPhone / iPad (Safari) |
|---|---|
| Abrir el enlace → aparece **“Instalar app”** (o menú ⋮ → *Instalar app*) → *Instalar* | Abrir el enlace en **Safari** → botón **Compartir** ⬆️ → **“Agregar a pantalla de inicio”** → *Agregar* |

La propia app tiene un botón **Instalar** (en Inicio y en Perfil) que lanza la instalación en
Android o muestra estas instrucciones en iPhone.

### ¿Y un APK o la App Store?
- **APK para Android (opcional):** en **pwabuilder.com** se pega el enlace publicado y se descarga
  un paquete Android (APK/AAB) instalable o subible a Google Play.
- **iOS nativo (App Store):** exige una Mac con Xcode y la cuenta de desarrollador de Apple
  (US$99/año). Por eso, para un MVP, la PWA es la vía estándar de instalación en iPhone.

### Prueba local en la computadora
Abrir `index.html` con doble clic funciona para revisar pantallas; la instalación y el modo sin
conexión solo se activan cuando se sirve por `https://` (o `localhost`).
Para volver a los datos iniciales: **Perfil → Restablecer datos de demostración**.

## 3. Requisitos cubiertos

| Requisito | Pantalla / función |
|---|---|
| Pantalla de inicio | **Inicio**: bienvenida, pedido en curso, accesos rápidos, recomendados, horario |
| Menú de navegación | Barra inferior (5 pestañas) + menú lateral ☰ con todas las secciones |
| Gestión de productos | **Menú**: búsqueda, filtro por categoría, detalle con cantidad y notas · **Gestión de productos**: alta, edición, ocultar/activar y eliminación |
| Perfil de usuario | **Perfil**: datos personales editables, estadísticas de pedidos |
| Contacto / soporte | **Contacto y soporte**: teléfono, correo, horario, preguntas frecuentes y formulario de mensajes |
| Carrito / pedidos | **Carrito** (cantidades, subtotal, envío) → **Confirmar pedido** (domicilio o recoger, pago) → **Mis pedidos** (estado, historial, cancelar, volver a pedir) |

## 4. Aplicación del modelo de Prototipos

El modelo de prototipos construye versiones rápidas y parciales del sistema, las muestra al
cliente, recoge su retroalimentación y las refina hasta llegar al producto aceptado.

| Fase | Qué se hizo en este proyecto |
|---|---|
| **1. Recolección de requisitos** | Entrevista con el dueño del restaurante (simulada): necesita menú digital, carrito, pedidos a domicilio y para llevar, seguimiento y contacto. |
| **2. Diseño rápido** | Bocetos de 6 pantallas y el flujo Menú → Carrito → Confirmar → Pedidos. |
| **3. Construcción del prototipo** | **Prototipo 1:** navegación entre pantallas y menú estático. |
| **4. Evaluación del cliente** | Observaciones: “quiero que el cliente pueda dejar notas (sin cebolla)”, “que vea en qué va su pedido”, “necesito cambiar precios sin programador”. |
| **5. Refinamiento** | **Prototipo 2:** carrito con notas, pago y tipo de entrega, seguimiento por estados. **Prototipo 3:** gestión de productos, perfil, soporte con FAQ y “volver a pedir”. |
| **6. Producto (MVP)** | Versión actual, aceptada como base para la siguiente etapa. |

### Registro de iteraciones
| Versión | Cambios | Retroalimentación recibida |
|---|---|---|
| v0.1 | Pantallas base y navegación | Faltan categorías y búsqueda |
| v0.2 | Categorías, búsqueda, carrito, checkout | Agregar notas por platillo y opción “recoger” |
| v0.3 | Notas, domicilio/recoger, estados del pedido | El negocio necesita editar su menú |
| v1.0 | Gestión de productos, perfil, soporte, reordenar | Debe instalarse en Android y iOS |
| v1.1 (MVP) | App instalable (PWA), ícono propio, uso sin conexión | Aprobado |

> Ajusta este registro con la retroalimentación real que obtengas al mostrar la app a tus usuarios.

## 5. Limitaciones del MVP y siguientes pasos
- Los datos viven en el dispositivo; la siguiente versión conectaría un backend (p. ej. Firebase)
  para que el restaurante vea los pedidos en tiempo real.
- El avance del pedido se simula con el botón “Simular avance”.
- Pagos en línea, inicio de sesión y notificaciones quedan fuera del alcance del MVP.

## 6. Tecnología
HTML5, CSS3 y JavaScript sin librerías (una sola página, enrutamiento por `#hash`),
diseño *mobile-first* y almacenamiento local con `localStorage`.
PWA multiplataforma: `manifest.json` (nombre, ícono, colores, modo pantalla completa),
`sw.js` (service worker con caché para uso sin conexión) e íconos en `icons/`.

| Archivo | Función |
|---|---|
| `index.html` | Interfaz y lógica de la app |
| `manifest.json` | Hace la app instalable (Android/iOS) |
| `sw.js` | Funcionamiento sin internet |
| `icons/` | Íconos de la pantalla de inicio (180, 192, 512 px) |
