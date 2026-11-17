# ADR-0001: Dos aplicaciones móviles (cliente y barbero) en un monorepo

- **Estado:** Aprobada
- **Fecha:** 2026-11-17
- **Decisores:** Product Owner (Armando), Principal Architect (Claude)

## Contexto

La plataforma tiene dos tipos de usuario con necesidades muy distintas:

- **Cliente**: busca barberías y barberos, reserva, solicita BLACK y paga.
- **Barbero**: administra su agenda, se pone en línea, recibe solicitudes y comparte su ubicación en camino durante BLACK.

Ambos usan React Native + Expo con TypeScript. La pregunta es si se entregan como una sola app con roles o como dos apps.

## Decisión

Construir **dos aplicaciones móviles** (`apps/client` y `apps/partner`) dentro de un **monorepo**, compartiendo código mediante paquetes internos (`packages/ui`, `packages/api-client`, `packages/contracts`).

## Justificación

1. **Permisos mínimos por app.** Sólo el barbero necesita ubicación en segundo plano. Si el cliente no la solicita, la revisión de App Store y de Google Play es más simple y el riesgo de rechazo es menor.
2. **Fichas de tienda y marca distintas.** El cliente reserva; el barbero recibe solicitudes y gestiona ingresos.
3. **Ciclos de release independientes.** Un cambio en la app del barbero no obliga a publicar la del cliente.
4. **Reglas de negocio separadas en la UI.** La agenda y el estado en línea son propios del barbero; no deben convivir con la navegación del cliente.
5. **El código compartido no se duplica** porque vive en `packages/*`.

## Alternativas consideradas

| Alternativa | Motivo de descarte |
|---|---|
| Una app con roles | Ubicación en segundo plano para todos los usuarios, revisión de tiendas más estricta, navegación y permisos mezclados. |
| Dos apps sin monorepo | Duplicación de componentes, tipos y cliente de API; deriva entre ambas. |
| Flutter | Introduce Dart en un equipo y backend TypeScript. |
| Apps nativas (Kotlin + Swift) | Duplica el trabajo y el testing; inviable con ~10 h/semana. |

## Consecuencias

- **Positivas:** permisos y revisiones más simples, releases independientes, responsabilidades claras.
- **Negativas:** dos fichas de tienda, dos pipelines de EAS Build y EAS Submit, y dos suites de E2E (Maestro o Detox).
- **Mitigación:** toda la lógica y los componentes van a `packages/*`; las apps son cascarones de navegación y composición. Un solo pipeline de CI con matriz por app.
- **Costos:** Apple Developer Program (99 USD/año) y Google Play Console (25 USD, pago único), necesarios una vez por cuenta, no por app.

## Relacionadas

- Pendientes de decisión: retiro del esqueleto Hello World, arquitectura del backend, proveedor de mapas, proveedor de pagos, plataforma de cómputo, emparejamiento automático en BLACK.
