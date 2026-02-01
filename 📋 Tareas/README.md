# 📋 Sistema de Tareas

## Tareas Activas

```dataview
TABLE status, priority, due, project
FROM "Tareas"
WHERE status != "completed" AND status != "archived"
SORT priority DESC, due ASC
```

## Tareas por Prioridad

### 🔴 Alta Prioridad
- [ ] 

### 🟡 Media Prioridad
- [ ] 

### 🟢 Baja Prioridad
- [ ] 

---

## Plantilla de Nueva Tarea

**Título:** T-YYYYMMDD-NN - [Descripción breve]

**Status:** `#status/pending`
**Prioridad:** `#priority/medium`
**Proyecto:** [Nombre del proyecto]
**Asignado a:** [Persona]
**Creado:** YYYY-MM-DD
**Due date:** YYYY-MM-DD

### Descripción
[Descripción detallada de la tarea]

### Criterios de éxito
- [ ] Criterio 1
- [ ] Criterio 2

### Notas
[Notas adicionales]

### Historial
- YYYY-MM-DD - Creado por [nombre]
