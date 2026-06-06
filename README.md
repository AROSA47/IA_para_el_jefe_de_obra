🤖 IA para el Jefe de Obra – De la nube a la obra

## 🎯 ¿Para quién es esto?

Para el jefe de obra que ha oído hablar de ChatGPT, Copilot y DeepSeek, pero no sabe por dónde empezar. Que quiere **bajar la inteligencia artificial al barro**, al casco, a la caseta de obra.

No necesitas ser informático. Solo tener curiosidad y ganas de probar.

---

## 📡 ¿Qué es esto de la IA? En dos minutos

La inteligencia artificial es un programa que **entiende lenguaje natural** y puede:

- Responder preguntas
- Resumir documentos
- Escribir correos, informes o listas
- Extraer datos de tablas o PDFs
- Ayudarte a tomar decisiones

La gran diferencia que verás en este repositorio es entre **IA en la web** e **IA en local**:

|     | IA en la Web | IA en Local |
| --- | --- | --- |
| **Ejemplos** | ChatGPT, Copilot, DeepSeek | Ollama, LLama, CodeLlama |
| **Dónde funciona** | En servidores de terceros | En tu propio ordenador |
| **Privacidad** | Tus datos se envían a la nube | Todo se queda en tu máquina |
| **¿Necesitas internet?** | Sí  | No  |
| **¿Es gratis?** | Mayormente sí (versiones básicas) | Sí, 100% |
| **Para qué sirve en obra** | Consultas rápidas, borradores | Documentación sensible, planos, ofertas, partes diarios |

> 🔐 **Regla de oro en obra:** Si hablas de precios, plazos reales, ofertas de subcontratas o litigios → **usa IA local**. Si es algo genérico o de formación → IA web.

---

## 🧭 ¿Por dónde empiezo? Tu hoja de ruta

1. **Nivel Básico** – Abre el móvil o el portátil, ve a una web y empieza a preguntar. Cero instalación.
2. **Nivel Intermedio** – Instala Ollama en tu ordenador. Tus datos no salen de la caseta.
3. **Nivel Avanzado** – Conecta la IA local a tus propios datos (partes, mediciones, plazos) y crea asistentes a medida.

Cada nivel incluye **casos prácticos reales de obra**.

---

## 🟢 NIVEL BÁSICO – IA en la web

> **Qué necesitas:** Navegador web (Chrome, Edge, Firefox) y conexión a internet.  
> **Curva de aprendizaje:** Muy baja. Saber escribir preguntas claras.  
> **Privacidad:** ⚠️ Baja – No subas documentos con datos reales de obra (precios, nombres de clientes, ofertas).

### Herramientas recomendadas

| Herramienta | Web | Precio (básico) | Buena para... |
| --- | --- | --- | --- |
| **ChatGPT** | chat.openai.com | Gratis | Explicaciones, redacción, resúmenes |
| **Copilot** | copilot.microsoft.com | Gratis | Integrado con Office (Word, Excel) |
| **DeepSeek** | deepseek.com | Gratis | Documentos largos (hasta 1M tokens) |

### 🧪 Casos prácticos – Nivel Básico

#### Caso 1: Redactar una oferta o un correo

#### Caso 2: Extraer datos de un PDF de pliego

Subes el PDF de un pliego (anónimo) a DeepSeek y preguntas:

> ⚠️ Recuerda: en este nivel **nunca** subas documentos con datos reales de obra (precios cerrados, nombres de proveedores, planos con cotas exactas).

---

## 🟡 NIVEL INTERMEDIO – IA en local (privacidad total)

> **Qué necesitas:** Un ordenador (Windows/Linux/Mac) con al menos 8 GB RAM (recomendado 16 GB).  
> **Curva de aprendizaje:** Media – Instalar un programa y usar terminal básica.  
> **Privacidad:** 🔒 Máxima – Todo se procesa en tu máquina. Ideal para ofertas, pliegos reales, partes con precios.

### Herramienta principal: Ollama

[Ollama](https://ollama.com) es un programa que te permite ejecutar modelos de IA en tu ordenador como si fueran aplicaciones normales.

**Instalación en 3 pasos:**

1. Descarga Ollama desde ollama.com
2. Instálalo como cualquier programa
3. Abre terminal y escribe: `ollama run llama3.2` (o `deepseek-coder`)

Ya estás hablando con una IA en local.

### Modelos recomendados para obra

| Modelo | Tamaño | Memoria RAM | Bueno para... |
| --- | --- | --- | --- |
| **Llama 3.2** (3B) | 3 GB | 8 GB | Consultas rápidas, resúmenes cortos |
| **DeepSeek Coder** (7B) | 4 GB | 12 GB | Extraer datos de tablas, generar SQL |
| **Llama 3.1** (8B) | 5 GB | 16 GB | Lo más equilibrado (calidad/requisitos) |

### 🧪 Casos prácticos – Nivel Intermedio

#### Caso 1: Analizar una oferta real de subcontrata (sin subirla a la nube)

Tienes un PDF con precios reales de un contratista. Lo conviertes a texto (con `pdftotext` o copiando manualmente) y se lo pasas a Ollama:

#### Caso 2: Generar un parte diario desde notas sueltas

Tus notas del día: "14:30 llegó bomba hormigón, 15:00 empezado vertido, 17:45 acabado, 23 m³. Problemas con acceso de camión, 20 min de retraso."

#### Caso 3: Resumir un pliego de condiciones real sin filtraciones

Subes el texto (copiado, sin conexión a internet):

#### Caso 4: Convertir una tabla de Excel (CSV) en consultas SQL

Le das a Ollama una fila de ejemplo de tu CSV de partes de obra:

> 💡 **Ventaja real:** Puedes usar OLLAMA con documentos reales de obra: ofertas de competidores, pliegos confidenciales, partes con nombres de proveedores, porque **nunca salen de tu ordenador**.

---

## 🔴 NIVEL AVANZADO – Integración de IA local en Streamlit

> **Qué necesitas:** Conocimientos básicos de Python (instalar librerías, escribir scripts simples).  
> **Curva de aprendizaje:** Alta – Pero el resultado es una herramienta hecha a tu medida.  
> **Privacidad:** 🔒 Máxima + Automatización.

### ¿Qué conseguimos?

Crear un **asistente IA local** conectado a tus propios datos (partes diarios, mediciones, plazos) que puede:

- Responder preguntas sobre la marcha de la obra
- Generar informes automáticos
- Detectar anomalías (retrasos, sobrecostes)
- Charlar con el jefe de obra en lenguaje natural

### Arquitectura básica

## 🧪 Casos prácticos – Nivel Avanzado

#### Caso 1: Chat con tu base de datos de partes de obra

Tienes una tabla SQLite con partes diarios (fecha, partida, metros ejecutados, incidencias). Creas un chat en Streamlit que consulta esa tabla usando IA.

#### Caso 3: Asistente virtual para normativa técnica

Cargas en local un manual de construcción (PDF) y la IA lo indexa (p.ej. con LlamaIndex o chromadb). Luego puedes preguntar:

- "¿Qué separación máxima entre juntas de hormigón según EHE?"
  
- "¿Es válida esta dosificación de mortero para enfoscado exterior?"
  

#### Caso 4: Generación automática de partes para la propiedad

Al final de cada semana, la IA:

1. Extrae los datos de tu base de datos SQLite
  
2. Redacta un informe profesional
  
3. Incluye gráficos de avance (curva S) con matplotlib
  
4. Guarda el PDF automáticamente
  

## 🚀 Visión futurista (pero ya posible)

Imagina una caseta de obra con un **ordenador local de gama media** (32 GB RAM + GPU) ejecutando un LLM como Llama 3.1 70B cuantizado.

Ese ordenador podría:

- **Escuchar conversaciones** de las reuniones de obra (con permiso) y generar actas automáticas.
  
- **Leer partes diarios** escritos a mano o en fotos mediante OCR local.
  
- **Alertar en tiempo real**: "La subcontrata de ferralla lleva 3 días de retraso, ya está afectando al plazo de encofrado."
  
- **Responder en voz alta** al jefe de obra: "¿Cuánto hormigón queda por pedir para la cimentación?" → "Faltan 84 m³ según la última cubicación."
  

Todo ello **sin internet, sin enviar datos sensibles a nadie, sin suscripciones**.

## 🧰 Comparativa rápida de niveles

|     | Web (Básico) | Local (Intermedio) | Integrado (Avanzado) |
| --- | --- | --- | --- |
| **Privacidad** | Baja | Alta | Máxima |
| **Requiere internet** | Sí  | No  | No  |
| **Instalación** | Navegador | Ollama | Python + Streamlit |
| **Tus datos reales** | ❌ No | ✅ Sí | ✅ Sí |
| **Automatización** | Manual | Manual | Programable |
| **Casos prácticos** | Oficios, correos, tablas | Ofertas, partes reales, pliegos | Dashboards, alertas, informes automáticos |

## 📚 Enlaces útiles

- [Ollama](https://ollama.com) – IA local en dos minutos
  
- [DeepSeek](https://deepseek.com) – IA web para documentos largos
  
- [ChatGPT](https://chat.openai.com) – La más conocida
  
- [Microsoft Copilot](https://copilot.microsoft.com) – Integrada con Office
  
- [Streamlit](https://streamlit.io) – Para crear apps web en Python
  
- [Llamafile](https://github.com/Mozilla-Ocho/llamafile) – Alternativa a Ollama (un solo archivo)
  

## 🧠 ¿Por dónde empiezo HOY?

1. **Hoy mismo:** Abre DeepSeek web y pídele que redacte un correo o parte de incidencia.
  
2. **Esta semana:** Instala Ollama y prueba a preguntar algo sin internet.
  
3. **Este mes:** Convierte tu parte diario de Excel a SQLite y conéctalo con Streamlit + Ollama.
  

> La IA no te va a quitar el trabajo. Te va a quitar el trabajo aburrido. El resto del tiempo, tú sigues siendo el jefe de obra.
