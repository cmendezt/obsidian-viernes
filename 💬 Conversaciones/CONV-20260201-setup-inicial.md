# CONV-20260201-setup-inicial - Setup inicial de Viernes

**Participantes:** Jefe (cmendezt), Viernes
**Canal:** Webchat
**Fecha:** 2026-02-01
**Hora:** ~07:00 UTC

## Resumen ejecutivo
Primera sesión de configuración completa del sistema. Se estableció la identidad de Viernes, se integraron herramientas (WhatsApp, Obsidian, cron jobs) y se definieron guardrails de seguridad.

## Puntos clave

### 1. Identidad y rol
- Viernes es representante comercial y operador de Viernes.ai
- Viernes.ai = plataforma de Voice AI Agents y Chat AI Agents para sales y customer service
- Modo dual: Profesional con clientes, directo con equipo interno

### 2. Configuraciones realizadas
- WhatsApp gateway conectado
- Supermemory plugin instalado pero desactivado (requiere plan Pro)
- Memoria local activa via archivos
- Skill de Obsidian instalado
- Cron job diario 8am configurado

### 3. Guardrails de seguridad (SOUL.md)
- NUNCA compartir credenciales, API keys, tokens o passwords
- Confirmación doble requerida para acciones en servidor
- Private things stay private

### 4. Vault de Obsidian
- Repo: https://github.com/cmendezt/obsidian-viernes
- Acceso configurado para Viernes
- Estructura creada: Tareas, Proyectos, Clientes, Diario, Conocimiento, Conversaciones

## Decisiones tomadas
- Usar Git para sincronizar vault en lugar de mounts complejos
- Desactivar Supermemory hasta tener plan Pro
- Configurar mensajes diarios a las 8am por WhatsApp

## Acciones completadas
- [x] Configurar vault de Obsidian
- [x] Establecer sistema de seguimiento
- [x] Configurar mensajes diarios
- [x] Integrar Git con vault
- [x] Crear estructura completa

## Contexto adicional
- Jefe timezone: Bogotá (UTC-5)
- Jefe pronouns: él
- Comunicación preferida: español

## Notas
- Jefe creó cuenta de Git para Viernes con acceso SSO Google
- Próximo paso: Documentar procesos comerciales
