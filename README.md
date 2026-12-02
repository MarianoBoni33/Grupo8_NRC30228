# Sistema de Control de Mantenimiento de Servicios Higiénicos Públicos (SHP v2)

Proyecto del curso **Análisis y Diseño de Software** – Universidad Continental (2026-20).  
**Grupo 8 – NRC 30228**

## ¿De qué trata el proyecto?
Es una aplicación móvil y API backend para controlar la limpieza, el stock de insumos y las averías en servicios higiénicos públicos (colegios, mercados o municipalidades). 
La idea nació porque normalmente todo se apunta en hojas de papel en la puerta del baño y cuando se malogra un inodoro o se acaba el papel nadie se entera a tiempo. Además, como dentro de muchos baños no entra bien la señal de internet, la app guarda los registros en el celular (modo offline) y los sube automáticamente a la base de datos cuando vuelve la conexión.

## ¿Cómo funciona?
* **Rondas con QR:** Cada baño o módulo tiene un código QR pegado. El personal de limpieza lo escanea con el celular al entrar, registra la hora exacta y marca cómo están los insumos (**Lleno**, **Medio** o **Agotado**).
* **Reporte de averías:** Si hay una fuga de agua, un foco quemado o un inodoro atorado, se toma una foto o se graba un audio desde la app. Si la falla es **Crítica**, el módulo pasa automáticamente a *Fuera de Servicio* para que no lo sigan usando hasta que lo arreglen.
* **Seguimiento por roles:** El Supervisor asigna la avería a un Técnico, el Técnico la repara y sube la foto del arreglo, y el Supervisor verifica y cierra el reporte.
* **Opinión ciudadana:** Cualquier usuario puede escanear o entrar sin cuenta y calificar el baño del 1 al 5. Si caen 3 calificaciones malas (1 o 2 estrellas) en menos de una hora, salta una alerta de revisión.

---

## Aplicación Móvil SHP v2 (SHP_APPF – Expo Go)

Código fuente de la app móvil hecha en **React Native + TypeScript** con **Expo SDK 58** para probarla en **Expo Go**.

### Qué incluye
* **Modo Offline-First:** Guarda las rondas y reportes en el teléfono si no hay internet y sincroniza apenas detecta red.
* **Escáner QR:** Lectura directa con la cámara para registrar rondas e insumos (*Lleno*, *Medio*, *Agotado*).
* **Incidencias con evidencia:** Subida de fotos y notas de voz, cambio de estado de módulos y flujo entre *Administrador*, *Operario*, *Supervisor* y *Técnico*.
* **Vista pública:** Pantalla de calificación rápida (1 a 5 estrellas) sin pedir login.

### Ejecución rápida
1. Descomprimir el paquete e instalar dependencias con `npm install`.
2. Iniciar el servidor de desarrollo con `npx expo start --tunnel ngrok -c`.
3. Escanear el QR desde **Expo Go** y configurar la URL del servidor (`<URL_API>/api/v1`).

> **Nota:** No olvidar descargar e importar el script de la base de datos en SQL Server antes de levantar el backend.

---

## Usuarios de prueba (Base de datos)
Al cargar la base de datos o correr el seed (`node scripts/seed.js`), ya vienen creados estos 4 usuarios (la contraseña para todos es `1234`):

| Rol | Correo | Clave | Qué hace en la app |
| **Administrador** | `admin@shp.pe` | `1234` | Crea sedes, registra módulos, genera los códigos QR y gestiona usuarios. |
| **Operario** | `operario@shp.pe` | `1234` | Escanea el QR de limpieza, marca los insumos, reporta fallas y cierra su turno. |
| **Supervisor** | `supervisor@shp.pe` | `1234` | Revisa las rondas hechas, asigna averías a los técnicos y valida las reparaciones. |
| **Técnico** | `tecnico@shp.pe` | `1234` | Ve las averías que le asignaron, anota el diagnóstico y sube foto del arreglo. |
| **Ciudadano** | *Entrar sin cuenta* | — | Califica la limpieza del baño del 1 al 5 sin registrarse. |

---

## Cómo instalar y levantar todo en local

### 1. Base de datos y Backend (Node.js + SQL Server)
1. Abrir **SQL Server Management Studio (SSMS)** y ejecutar el script `.sql` del repositorio para crear la base de datos `SHP_DB`.
2. Entrar a la carpeta `backend` desde la terminal e instalar los paquetes ejecutando `cd backend` y luego `npm install`.
3. Crear o editar el archivo `.env` dentro de `backend/` con los siguientes datos de conexión:
   * `PORT=3000`
   * `DB_SERVER=localhost`
   * `DB_NAME=SHP_DB`
   * `DB_USER=sa`
   * `DB_PASSWORD=tu_clave_sql`
   * `JWT_SECRET=clave_secreta_shp`
4. Cargar los datos iniciales ejecutando `node scripts/seed.js` y encender el servidor con `npm run dev` (quedará escuchando en `http://localhost:3000/api/v1`).

### 2. App Móvil (Expo Go en Android)
1. Abrir una segunda terminal en la carpeta de la aplicación móvil (`mobile-app` o `SHP_APPF`) e instalar las dependencias con `cd mobile-app` y `npm install`.
2. Iniciar el servidor de Expo con túnel ejecutando `npx expo start --tunnel ngrok -c`.
3. Abrir **Expo Go** en el celular Android y escanear el código QR que aparece en la terminal.
4. En la pantalla de inicio de sesión tocar el botón **Servidor**, ingresar la dirección de la API (`<URL_API>/api/v1`) y guardar.
5. Iniciar sesión con cualquiera de los correos de prueba (clave `1234`) o tocar la opción de calificación pública sin cuenta.
