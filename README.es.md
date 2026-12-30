# Encuestas por voz

[English](README.md) | Español

**Un agente de IA que llama a los clientes, hace una encuesta y devuelve datos estructurados.**

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/voice-es-dark.svg"><img src="assets/voice-es-light.svg" width="100%" alt="Un agente de IA que llama a los clientes, hace una encuesta y devuelve datos estructurados"></picture>

> El código es privado. Esta página explica el proyecto sin datos de clientes ni detalles de infraestructura.

Este agente, hecho para un call center, llama a personas que pidieron una cotización y no compraron. Conversa con naturalidad en español, sigue el guion aprobado de la encuesta y se despide con cortesía. Después, la transcripción se convierte en 20 campos fijos que alimentan un panel de resultados.

## Cómo funciona

```mermaid
flowchart LR
    PH["Teléfono del cliente"] <--> PBX["Central telefónica (Asterisk)"]
    PBX <-->|audio en vivo| BR["Puente de voz"]
    BR <-->|audio en vivo| AI["Modelo de voz a voz"]
    BR -->|transcripción| EX["Extracción: 20 campos tipados"]
    EX --> DB["Panel de resultados"]
    BR -->|con consentimiento| HU["Operador humano"]
```

## Qué lo hace interesante

- **Entra voz y sale voz.** El audio va directo a un modelo de voz en tiempo real, sin un paso de transcripción en medio de la conversación.
- **El audio telefónico es difícil.** El modelo habla a 24 kHz y la línea transporta 8 kHz. Un filtro propio hace la conversión y conserva su estado en cada llamada para evitar chasquidos entre fragmentos.
- **Transferir exige un sí claro.** Una pequeña máquina de estados pasa la llamada a una persona solo si el cliente acepta. Si la respuesta no es clara, el agente vuelve a preguntar o cancela.
- **La llamada sobrevive a un corte.** Si se cae la conexión con el modelo, la sesión se retoma con su contexto.
- **Las respuestas deben ser coherentes.** La extracción aplica reglas entre campos: quien no compró no puede tener datos de compra.
- **Atacado cada noche.** Pruebas programadas intentan inyección de prompts, abuso de conexiones y acceso sin autenticación.

## Stack

TypeScript, Node.js, Express, WebSockets, Asterisk, Gemini Live, Next.js, SQLite, Prisma, GitHub Actions, Semgrep.

[Más proyectos de Andrey Gonzalez](https://github.com/vaskiax)
