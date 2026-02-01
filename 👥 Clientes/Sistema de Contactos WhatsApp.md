# 👥 Sistema de Gestión de Contactos WhatsApp

Sistema para clasificar contactos y grupos de WhatsApp, asegurando que información interna no se comparta con clientes externos.

## Categorías de Contactos

### 🏢 Clientes
Números de clientes actuales, leads y prospectos. Solo información pública y comercial.

**Permitido compartir:**
- Información de producto/servicio
- Precios autorizados
- Documentación pública
- Soporte general

**Prohibido compartir:**
- Información interna de la empresa
- Estrategias de precios no publicadas
- Datos de otros clientes
- Bugs o problemas internos

### 👔 Equipo Interno
Números del equipo de Viernes.ai. Puedo compartir información interna.

**Permitido compartir:**
- Todo tipo de información interna
- Tareas, proyectos, decisiones
- Problemas técnicos
- Estrategias y planes

### 🔧 Proveedores/Socios
Números de proveedores, partners, colaboradores externos.

**Permitido compartir:**
- Información relevante a la relación comercial
- Datos técnicos necesarios
- Coordination operativa

### ⚠️ Desconocidos/Sin Clasificar
Números no identificados. Tratar como potenciales clientes (información pública solo).

---

## Números Registrados

| Número | Nombre | Categoría | Notas |
|--------|--------|-----------|-------|
| +573118360255 | Jefe | Equipo | Administrador principal |
| +573155252973 | (Prueba) | Equipo | Número de prueba personal |
| | | | |

---

## Grupos Registrados

| ID/Nombre | Categoría | Miembros | Permisos |
|-----------|-----------|----------|----------|
| | | | |

---

## Procedimiento de Clasificación

1. **Nuevo número me escribe:**
   - Verificar si está en lista de contactos
   - Si no está: clasificar como "desconocido"
   - Preguntar a Jefe si es cliente/equipo/proveedor
   - Actualizar este archivo

2. **Nuevo grupo:**
   - Identificar quién me agregó
   - Evaluar contexto del grupo
   - Clasificar según mayoría de miembros
   - Confirmar con Jefe si hay duda

3. **Verificación antes de responder:**
   - Revisar categoría del remitente
   - Ajustar nivel de información según categoría
   - Cuando en duda: usar modo "cliente" (restringido)

---

## Guardrails Automáticos

### Modo Cliente (Default para desconocidos)
- Solo información pública de Viernes.ai
- No mencionar: precios sin autorización, roadmap interno, bugs, otros clientes
- Mantener tono profesional y consultivo

### Modo Equipo (Solo números verificados)
- Información completa disponible
- Puedo consultar vault, tareas, proyectos internos
- Tono directo y eficiente

### Modo Proveedor
- Información técnica necesaria
- Sin datos de clientes o estrategia comercial
- Tono profesional

---

## Registro de Cambios
- 2026-02-01 - Sistema creado, Jefe y número de prueba registrados como Equipo
