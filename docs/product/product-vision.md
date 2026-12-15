# Visión del producto — Unnamed Blade (UB)

Estado: visión aprobada en sus decisiones DF-001 a DF-012. Versión documental 1.0.

## Propósito
Aplicación web pública de aventuras de rol para un jugador que controla inicialmente un personaje. Combina librojuego, exploración sandbox y resolución automática de reglas. La [transición a SRD 5.2.1](../rules/README.md) está pendiente de ejecución.

## Experiencia objetivo
Crear o seleccionar personaje, elegir aventura, explorar, leer escenas, decidir, resolver reglas, aplicar consecuencias y continuar o alcanzar un desenlace. La visión futura incluye campañas persistentes y contenido de usuarios.

## Principios
- El servidor es autoritativo sobre reglas, tiradas, estado y secretos.
- Separar contenido declarativo, reglas y coordinación narrativa; no exigir cambios de motor para cada aventura.
- Mantener definiciones versionadas separadas del estado de cada partida.
- Favorecer extensibilidad sin implementar anticipadamente todas las modalidades.
- No ejecutar código arbitrario de usuarios.
- Verificar fuentes, atribución y derechos de publicación antes de incorporar contenido de terceros.

## Contexto técnico acordado
Angular, NestJS, TypeScript y MongoDB en un monorepo Nx previsto. Consultar las [decisiones arquitectónicas](../architecture/architecture-decisions.md) antes de concretar contratos o detalles de implementación.

## Gobernanza
Codex y GitHub Copilot siguen el [flujo Kanban compartido](../agents/README.md). Todos los cambios requieren revisión humana. Los agentes no fusionan PR y necesitan autorización expresa para modificar recursos remotos. Las propuestas no sustituyen decisiones aprobadas ni especificaciones verificadas de reglas.

## Éxito inicial
Una experiencia completa de juego individual, desde registro y creación de personaje hasta desenlace y reanudación de partida. Véase `mvp-scope.md`.
