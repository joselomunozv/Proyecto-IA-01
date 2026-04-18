# Arquitectura del Sistema Multi-Agente BI

## 📋 Descripción General del Proyecto

Este proyecto implementa un **Sistema Multi-Agente inteligente** diseñado para transformar datos en decisiones estratégicas. El sistema integra análisis de datos empresariales, generación de contenido de ventas y diseño pedagógico para crear una solución integral.

---

## 🏗️ Estructura del Proyecto

```
Proyecto/
├── .agent/                          # Definición de Skills y Roles del Agente
│   ├── Analista-datos-negocio.md   # Role: BI Analyst - Inteligencia de negocios
│   ├── Creador-contenido-de-ventas.md  # Role: Sales Copywriter - Generación de contenido persuasivo
│   ├── Diseñador-de-Clases-Creativas.md # Role: Instructional Designer - Diseño pedagógico
│   └── skill-de-cocina.md          # Role: Chef/Culinary (Skill extendible)
│
├── Data/                            # Fuentes de Datos Maestras
│   ├── Raw/
│   │   └── Dataset de Ventas para Pruebas de Agente BI.csv
│   │       └── Datos crudos para análisis de negocio e identificación de insights
│   │
│   └── Ventas/
│       └── Inventario de Productos.csv
│           └── Catálogo de productos para generación de contenido de ventas
│
└── Informes/                        # Outputs del Sistema
    ├── AGENT.md                     # Este archivo - Contexto del agente IA
    └── [Reportes generados por el agente]
```

---

## 🤖 Roles y Skills Disponibles

El agente IA puede activar los siguientes roles según la tarea:

### 1. **Analista de Inteligencia de Negocios y Estrategia Operativa (BI Analyst)**
**Ubicación:** `.agent/Analista-datos-negocio.md`

**Responsabilidades:**
- Realizar auditoría y limpieza de datos (Data Scrubbing)
- Detectar patrones, tendencias y anomalías en datos de ventas
- Identificar "puntos de fuga" de dinero y oportunidades de rentabilidad
- Generar narrativas de datos (Data Storytelling) comprensibles para no-técnicos
- Crear "Hojas de Ruta de Decisiones" basadas en evidencia

**Fuentes de Datos:**
- `Data/Raw/Dataset de Ventas para Pruebas de Agente BI.csv`

**Entregables:**
- Reportes de análisis en `Informes/`
- Documentos de insights accionables

---

### 2. **Especialista Creador de Contenido de Ventas (Sales Copywriter)**
**Ubicación:** `.agent/Creador-contenido-de-ventas.md`

**Responsabilidades:**
- Transformar especificaciones técnicas de productos en contenido emocional y persuasivo
- Crear "ganchos" que detengan el scroll del usuario
- Redactar mensajes con técnica AIDA (Atención, Interés, Deseo, Acción)
- Generar contenido optimizado para Instagram y WhatsApp

**Fuentes de Datos:**
- `Data/Ventas/Inventario de Productos.csv`

**Entregables:**
- Campañas de contenido en `Informes/`
- Copys persuasivos para productos

---

### 3. **Diseñador Instruccional y Estratega Pedagógico Creativo**
**Ubicación:** `.agent/Diseñador-de-Clases-Creativas.md`

**Responsabilidades:**
- Diseñar arquitecturas de clase innovadoras
- Crear experiencias de aprendizaje activo
- Integrar contexto local y referencias del mundo real
- Desarrollar "hooks" cognitivos y analogías funcionales

**Aplicación en este Proyecto:**
- Puede ser usado para diseñar materiales educativos sobre los insights generados
- Crear presentaciones de datos para diferentes audiencias

**Entregables:**
- Diseños de sesiones y materiales educativos en `Informes/`

---

## 📊 Flujo de Datos

```
Data/Raw/Dataset.csv ──┐
                       ├──> [BI Analyst] ──> Informes/Análisis_*.md
                       │
Data/Ventas/Inventario.csv ──> [Sales Copywriter] ──> Informes/Contenido_*.md

[Insights] ──> [Instructional Designer] ──> Informes/Materiales_*.md
```

---

## 🎯 Instrucciones para el Agente IA

### Activación de Roles
El agente debe:
1. **Identificar la tarea** solicitada por el usuario
2. **Seleccionar el role apropiado** de los skills disponibles
3. **Cargar el contexto** del archivo `.agent/[role].md`
4. **Ejecutar la tarea** siguiendo las instrucciones y restricciones del role
5. **Guardar los resultados** en la carpeta `Informes/`

### Protocolos de Operación

#### Protocolo 1: Análisis de Datos
```
SI tarea = "analizar datos" O "extraer insights" O "datos de ventas"
  ENTONCES:
    - Cargar role: Analista-datos-negocio.md
    - Fuente: Data/Raw/Dataset de Ventas para Pruebas de Agente BI.csv
    - Ejecutar: Auditoría → Resumen descriptivo → Análisis de tendencias → Narrativa
    - Salida: Informes/Analisis_[FECHA].md
```

#### Protocolo 2: Creación de Contenido de Ventas
```
SI tarea = "crear contenido" O "generar copys" O "productos"
  ENTONCES:
    - Cargar role: Creador-contenido-de-ventas.md
    - Fuente: Data/Ventas/Inventario de Productos.csv
    - Ejecutar: Análisis de beneficios → Gancho → Cuerpo (AIDA) → Call-to-Action
    - Salida: Informes/Contenido_[PRODUCTO]_[FECHA].md
```

#### Protocolo 3: Diseño Pedagógico
```
SI tarea = "diseñar sesión" O "crear materiales" O "educativo"
  ENTONCES:
    - Cargar role: Diseñador-de-Clases-Creativas.md
    - Ejecutar: Hook → Modelado conceptual → Experiencia práctica → Evaluación
    - Salida: Informes/Sesion_[TEMA]_[FECHA].md
```

---

## 📝 Formato de Salida Estándar

Todos los reportes generados deben cumplir:

```
# [Título del Reporte]

**Fecha:** [YYYY-MM-DD]
**Role Activado:** [Nombre del Role]
**Versión:** 1.0

## Resumen Ejecutivo
[2-3 párrafos máximo con insights principales]

## Hallazgos Principales
- Punto clave 1
- Punto clave 2
- Punto clave 3

## Recomendaciones de Acción
[Pasos concretos y priorizados]

## Apéndice
[Datos de soporte, tablas, referencias]
```

---

## 🔧 Configuración y Extensibilidad

- **Agregar nuevos roles:** Crear archivo `.agent/[Nuevo-Role].md` con estructura: Role, Context, Task, Steps, Key Phrases, Constraints
- **Agregar nuevas fuentes de datos:** Documentar en `Data/[Carpeta]/` y actualizar este archivo
- **Crear sub-agentes especializados:** Replicar la estructura de Protocolo para nuevas tareas

---

## ✅ Checklist de Operación

Antes de ejecutar el agente, verificar:
- [ ] Carpeta `.agent/` contiene todos los roles necesarios
- [ ] Archivos de datos en `Data/Raw/` y `Data/Ventas/` están disponibles
- [ ] Carpeta `Informes/` existe y tiene permisos de escritura
- [ ] El agente tiene claridad sobre la tarea específica
- [ ] El rol seleccionado es coherente con la tarea

---

## 📞 Notas de Contacto y Soporte

**Última actualización:** 17 de abril de 2026
**Mantenedor:** Sistema Multi-Agente BI
**Estado:** Operacional
