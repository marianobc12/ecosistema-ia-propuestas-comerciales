# Ecosistema IA - Propuestas Comerciales

Sistema autónomo de generación, evaluación, aprobación y envío de propuestas
comerciales mediante Inteligencia Artificial.

## Objetivo

Automatizar de extremo a extremo el proceso de recepción de solicitudes
comerciales, análisis mediante IA, generación de propuestas, validación humana
y envío al cliente.

## Tecnologías

- n8n
- Airtable
- OpenAI
- Gmail

## Flujo general

Formulario
→ Validación
→ Gestión del cliente
→ Consulta de servicios en Airtable
→ Procesamiento con OpenAI
→ Generación de propuesta
→ Human in the Loop (HITL)
→ Aprobación / Rechazo
→ Envío mediante Gmail
→ Actualización y trazabilidad

## Características principales

- Formulario como trigger inteligente
- Validación de datos
- Prevención de clientes duplicados
- Base de datos relacional en Airtable
- Consulta dinámica del catálogo de servicios
- Generación de propuestas mediante IA
- Respuesta estructurada en JSON
- Human in the Loop (HITL)
- Aprobación obligatoria antes del envío
- Gestión y registro de errores
- Trazabilidad mediante Thread ID

## Arquitectura

Ver: `arquitectura/diagrama-arquitectura.png`

## Documentación

Ver: `docs/Entrega-Final-Ecosistema-IA.pdf`

## Workflow n8n

El workflow exportado se encuentra en:

`workflow/Ecosistema-IA-Propuestas-Comerciales.json`

## Base de datos

Airtable - enlace en modo lectura:

https://airtable.com/app9ZvYN62BnVPaCS/shrwFLBcZIer5vKym

## Evidencias

Las capturas de funcionamiento se encuentran en la carpeta `evidencias/`.

## Autor

Mariano Flores