---
type: output
date: 2026-12-07
status: adoptada
affects: documentation/Homework.md
---

# CirujeAR: Supabase como backend, ERD y navegación Inicio / Objetos / Perfil

Las decisiones viven en el repo de CirujeAR ([PR #4](https://github.com/ChristianSRgit/CirujeAR/pull/4)). Este output es el puntero desde la agenda:

- `docs/erd.md`: el modelo de datos relevado con Christian el 07/12.
  - Usuarios reales desde Fase 1; el objeto tiene 4 estados.
  - Ubicación con latitud y longitud; una foto por objeto; vence a los 30 días.
  - Los puntos no vencen y el Dashboard muestra el ranking total. Insignia destacada en el perfil.
- ADR 0003: Supabase (Postgres + Auth con OTP por email + Storage). Proyecto `yjlrvudofvhkdexcsiew` en `sa-east-1`. Los secretos van en `Secrets.plist`.
- ADR 0004: tres pestañas, Inicio / Objetos / Perfil. Reemplaza la tabla de pestañas del ADR 0002: Perfil absorbe Actividad y Eventos sale de Fase 1.
- `supabase/migrations/`: 3 migraciones (esquema, lectura explícita y revoke de permisos sobrantes), aplicadas a mano el 07/12.
