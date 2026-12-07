# Homework — próxima sesión

Actualizado el 2026-12-07, después de la sesión con Juan. Objetivo de la semana (hasta la próxima sesión): **CirujeAR leyendo datos reales de Supabase**. Si no cuesta demasiado, sumar **usuarios: auth y perfil**.

La historia de las sesiones anteriores ya no vive acá. Está en `agenda/daily/` y en el historial de git del repo CirujeAR.

## 🥇 Prioridad 1 — CirujeAR

Repo: [`ChristianSRgit/CirujeAR`](https://github.com/ChristianSRgit/CirujeAR). Scope de pantallas en [`docs/FEATURES.md`](https://github.com/ChristianSRgit/CirujeAR/blob/main/docs/FEATURES.md). Decisiones en [ADR 0001 — VIP](https://github.com/ChristianSRgit/CirujeAR/blob/main/docs/adr/0001-vip-architecture-dashboard.md) y [ADR 0002 — navegación](https://github.com/ChristianSRgit/CirujeAR/blob/main/docs/adr/0002-navegacion-tab-bar.md). Christian tipea el código; Claude explica y hace sólo lo mecánico.

### Lo que pidió Juan el 07/12

- **Base de datos en Supabase.** Proyecto `CirujeAR` en la org "Swift" (plan Free), región `sa-east-1` (São Paulo), ref `yjlrvudofvhkdexcsiew`. Esquema inicial aplicado el 07/12. Guías: [tutorial con Swift](https://supabase.com/docs/guides/getting-started/tutorials/with-swift#set-up-the-database-schema) y [post de supabase-swift](https://supabase.com/blog/supabase-swift).
- **ERD (diagrama entidad-relación) antes de crear tablas.** Relevar todo lo que la app va a guardar, para no tener que rearmar las relaciones después.
- **Todo el código en inglés:** tipos, variables, enums, assets.
- **`User` como struct `Decodable`.**
- **`NSCameraUsageDescription` en el Info.plist** para usar la cámara. Leer la doc oficial de Apple.
- **Tokens y datos sensibles en un `.plist`** que no se commitea.
- **Navigation bar** para ir a Objetos (y al Mapa más adelante), Inicio y Perfil. Perfil queda en duda.

### Orden para la semana

1. ✅ **Relevamiento del ERD cerrado el 07/12.** El ERD, el ADR 0003 (Supabase), el ADR 0004 (pestañas) y la migración SQL están en [PR #4](https://github.com/ChristianSRgit/CirujeAR/pull/4): leerlo y mergear.
   - ✅ Proyecto recreado en `sa-east-1` con la migración inicial aplicada y verificada (07/12).
   - ✅ Segunda migración (`…130000_explicit_api_grants.sql`, lectura explícita) aplicada el 07/12.
   - ✅ Tercera (`…140000_revoke_unused_privileges.sql`) aplicada el 07/12: anon y authenticated quedan sólo con SELECT.
   - ⬜ **Arrancar por acá la próxima sesión:** apagar "Grant API access to new tables automatically" (Settings → API del proyecto). Desde el ADR 0003, cada migración declara sus permisos.
2. ⬜ ([issue #5](https://github.com/ChristianSRgit/CirujeAR/issues/5)) **Compilar en la VM y mergear [PR #3](https://github.com/ChristianSRgit/CirujeAR/pull/3):** el `Objeto` de Juan, adaptado para que compile, más el formato del Presenter y el permiso de cámara.
3. ⬜ **Pasar el código a inglés** (`Cirujano` → `User`, `Objeto` → `Item`, colores del Asset Catalog, etc.). Alinear el `Objeto` de Juan con el ERD: `Item`, `enum ItemStatus` en camelCase, `latitude`/`longitude` en vez de `location`.
4. ⬜ **Instalar supabase-swift con Swift Package Manager.** URL y anon key en `Secrets.plist`, que va al `.gitignore`. Un solo `SupabaseClient` compartido.
5. ⬜ **Crear las tablas del ERD en Supabase** (SQL en una migración versionada en el repo), con RLS y datos de ejemplo que reemplacen a `dashboard_mock.json`.
6. ⬜ **El Worker del Dashboard lee de Supabase en vez del mock.** Por el ADR 0001 sólo cambia el Worker; Interactor, Presenter y View no se tocan.
7. ⬜ **Tab bar con Inicio / Objetos / Perfil** ([ADR 0004](https://github.com/ChristianSRgit/CirujeAR/blob/docs/erd-supabase/docs/adr/0004-navegacion-inicio-objetos-perfil.md)) **y pantalla Objetos:** listado con nav bar.
8. ⬜ **Si da el tiempo: auth y perfil.** Login con OTP por email de Supabase (antes: poner `{{ .Token }}` en el template "Magic Link" para que llegue un código y no un link); pantalla Perfil con username, avatar, insignia destacada, puntos y recolecciones. La tabla `profiles` ya está en el esquema.

### Backlog (sin fecha)

- Alto del leaderboard según la cantidad de filas (hoy está fijo en 180).
- Que la fila del leaderboard no quede seleccionada (gris) al tocarla. Más adelante, tocarla abre el perfil de ese usuario.
- Pasar el `#F9F3E1` del splash a un color del Asset Catalog.
- Tarjeta de objeto con foto, nombre y banda diagonal Malo / Bueno / Excelente.
- Subir la foto de un objeto con la cámara (para eso es el permiso del Info.plist).
- Pase visual: fuentes de la marca.

### Convenciones vigentes

- **AutoLayout (Juan):** valores redondos (5/10/15/20), orden top → leading → trailing → bottom, un atributo por línea.
- **Imágenes (Juan):** las estáticas en el bundle, las de usuario en Supabase Storage, SF Symbols para los íconos comunes. Para descargar: una clase `async`/`await` que mira primero la caché.
- **Loaders (Juan):** menos de 300 ms, skeleton; entre 300 ms y 1,5 s, spinner; más de unos 10 s, barra de progreso.
- **Datos:** el Worker trae los datos crudos y el Presenter los formatea.
- **Proceso de estudio:** un archivo por vez. Antes de cada cambio, leer el código real de la VM y explicar el concepto. La teoría nueva va a `ApuntesTeoria.md`.
- **Git:** una rama y un PR por tarea; Claude puede correr git. Juan prefiere el squash merge (es sugerencia, no regla).
- **Idioma:** el código en inglés; lo que ve el usuario, en español (String Catalog).
- **Xcode:** si avisa *"has been modified by another application"*, elegir **Use Version on Disk**.

## 🥈 Prioridad 2 — práctica UIKit en paralelo

- [ ] Avanzar el curso UIKit en las partes que elija Juan.
- [ ] Ejercicio "vistas con API": `UIImage` cargada desde una URL, un label de descripción y un botón que trae un ítem al azar.
- [ ] Curso complementario: [iOS 13 App Development Bootcamp (Udemy)](https://nisum.udemy.com/course/ios-13-app-development-bootcamp/) — AutoLayout y patrones de diseño iOS.

## 🥉 Prioridad 3 — contenido de referencia

["Curso UIKit en Swift para Principiantes"](https://www.youtube.com/watch?v=y1qkDJFxaLU&list=PLeTOFRUxkMcoVxB1Dkt1Nh_N83XQtqYXQ&index=19) (unas 5,5 h). Resumen y checklist en `ApuntesUIKit-Curso.md`.

## 💡 Ideas futuras — sin empezar

- **Juego de memoria con skills de L2.** La mecánica principal no está cerrada; no arrancar hasta definirla.
- **dropsim:** pendientes en sus issues ([#6](https://github.com/ChristianSRgit/dropsim/issues/6), [#7](https://github.com/ChristianSRgit/dropsim/issues/7), [#8](https://github.com/ChristianSRgit/dropsim/issues/8)). Prioridad baja.
