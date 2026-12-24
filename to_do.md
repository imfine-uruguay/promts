## 1.3. Fallos comunes en la interacción con LLMs

Los modelos de lenguaje presentan patrones de comportamiento que pueden afectar la calidad, consistencia y confiabilidad de sus respuestas. Reconocerlos permite diseñar mejores prompts y establecer mecanismos de control.

| **Fallo** | **Qué ocurre** | **Estrategia de mitigación** |
|:---|:---|:---|
| 🧩 **Lost in the Middle** | El modelo pierde relevancia de información ubicada en el centro de contextos extensos. | Colocar las instrucciones críticas al inicio y al final del contexto. Repetir las restricciones esenciales cuando sea necesario. |
| 🎭 **Sycophancy** | El modelo tiende a validar las opiniones del usuario en lugar de cuestionarlas objetivamente. | Solicitar contraargumentos, identificar supuestos débiles y exigir justificaciones basadas en evidencia. |
| 🌊 **Instruction Drift** | Las instrucciones iniciales pierden influencia a medida que la conversación se prolonga. | Reinyectar las reglas fundamentales y mantener un resumen actualizado del estado, objetivos y restricciones. |
| 🔮 **Alucinación de APIs** | El modelo inventa métodos, parámetros, funciones o propiedades que no existen. | Proporcionar documentación y ejemplos reales (Few-shot). Validar las respuestas contra esquemas, interfaces y código ejecutable. |
| 📢 **Verbosidad excesiva** | Genera respuestas demasiado extensas, repetitivas o con información irrelevante. | Establecer límites explícitos de extensión, formato y profundidad. Ejemplo: «Responde en un máximo de 3 frases». |
| 🛡️ **Prompt Injection** | Instrucciones maliciosas intentan alterar el comportamiento del modelo o sobrescribir sus reglas originales. | Separar instrucciones de datos, utilizar delimitadores, tratar el contenido externo como no confiable y validar las acciones antes de ejecutarlas. |

**Principio operativo:** no confiar únicamente en el comportamiento esperado del modelo. Las instrucciones deben complementarse con validaciones, restricciones y mecanismos de verificación externos.