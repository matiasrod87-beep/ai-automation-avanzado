# Proyecto integrador – AI Automation Avanzado (Coderhouse)

Agente de **calificación de leads** construido en n8n. Este repositorio crece módulo a módulo hasta el Proyecto Final.

## Checkpoint 1 – Agente base y motor de razonamiento

Archivo: `checkpoint1_matias_rodriguez.json`

| Componente | Implementación |
|---|---|
| Trigger | Chat Trigger (`Chat de entrada`) |
| Cerebro | AI Agent en modo **Tools Agent** + Google Gemini Chat Model (`gemini-3.5-flash-lite`) |
| Guardrail | Máximo **8 iteraciones** (Options → Max Iterations) |
| System Prompt | Modular: Rol → Ámbito → Objetivo → Reglas → Acciones no permitidas → Escalamiento |
| Herramienta | Google Sheets Tool (append) conectada lateralmente al agente, con descripción semántica de cuándo usarla y cuándo no |
| Observabilidad | Gmail con el execution log (`intermediateSteps`), si se usó la herramienta y la respuesta final |

### Flujo

```
Chat de entrada → Agente Calificador de Leads → Log de Supervisión (Gmail) → Respuesta al chat
                         ├─ Gemini (modelo)
                         └─ Registrar Lead en Google Sheets (tool)
```

### Planilla "Leads" (encabezados de la fila 1)

`Fecha | Session_ID | Nombre | Contacto | Empresa_Rubro | Necesidad | Presupuesto | Urgencia | Score | Categoria | Proximo_Paso`

### Prueba realizada

Prompt de prueba: *"Hola, soy Laura Gómez de Panadería La Espiga. Quiero una tienda online para vender por internet, tengo unos USD 1.500 y me gustaría arrancar este mes. Mi mail es laura@laespiga.com"*

Resultado (ejecución del 08/12/2026, flujo completo en verde):
- El agente decidió usar la herramienta y registró la fila: Laura Gómez · laura@laespiga.com · Panadería La Espiga · Tienda online · USD 1.500 · Este mes · **Score 100 · CALIENTE**.
- El nodo de Gmail envió el log de supervisión con los `intermediateSteps`.
- Respuesta al usuario: confirmación y aviso de que un asesor lo contacta en menos de 24 h hábiles.

![Ejecución de prueba](prueba-ejecucion-checkpoint1.jpg)

> Las credenciales (Gemini, Google Sheets, Gmail) no se incluyen en el .json: se configuran en cada instancia de n8n.

## Hoja de ruta

- [x] M1 – Agente base y motor de razonamiento
- [ ] M2 – Orquestación multi-agente
- [ ] M3 – Memoria persistente (Airtable, Session_ID)
- [ ] M4 – Herramientas e integraciones
- [ ] M5 – RAG / base documental
- [ ] M6 – Voz
- [ ] M11 – Proyecto Final Integrador
