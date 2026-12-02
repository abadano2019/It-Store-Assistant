# Tt Store Assistant
## Proyecto final de integración workflow n8n

### Definición del Caso de Negocio
#### 1.	Caso de uso:

El caso de estudio se centrará en el desarrollo de la automatización de la atención de clientes por canales digitales de la empresa IT Store, empresa de venta de artículos de tecnología, la cual recibe consultas por múltiples canales ya definidos y no se descarta agregar nuevos en un futuro cercano. El principal punto de dolor que presenta hoy en día la empresa es una alta carga de consultas sobre todo en horas en que la empresa está cerrada. Se solicita desarrollar un agente que responda preguntas de todo tipo, además deberá enviar el catálogo actualizado de los productos de la empresa a los clientes registrados. Se requiere que el servicio sea en horario extendido para cubrir la alta demanda de consulta fuera de hora con lo cual se está pensando en un servicio 7 x 24.

#### 2.	ROI

Actualmente, IT Store opera con un equipo de 2 personas de atención al cliente en turnos de 8 horas (16 horas-hombre diarias). Este esquema cubre únicamente un tercio del día (el horario comercial), dejando descubiertas 16 horas diarias y los fines de semana.
Principal punto de dolor. Acumulación de consultas fuera de horario, pérdida de intención de compra por demoras en respuestas, falta de acceso inmediato al catálogo actualizado de productos.
Solución propuesta. Generar un flujo de automatización, con un Agente de IA conectado a los canales digitales actuales capaz de resolver dudas técnicas o comerciales en tiempo real, enviar el catálogo de forma dinámica  a clientes registrados las 24 horas, los 7 días de la semana.

Detalle de costos:

<img width="740" height="294" alt="image" src="https://github.com/user-attachments/assets/3d69c8d0-7112-49ef-b8d0-25c771e8cdae" />

Estructura de Costos de la Solución
Inversión Inicial (Desarrollo e Integración): USD 2.500 (pago único). Incluye diseño del flujo en plataforma de automatización (ej. n8n), base de conocimiento RAG con especificaciones de productos, conexión con base de clientes registrados e integración multicanal.
Costo Operativo Mensual (Mantenimiento): USD 120 / mes. Incluye infraestructura en la nube, consumo de tokens de IA (LLM), APIs de mensajería y soporte técnico menor.

Cálculo del Impacto Económico Mensual

a)	Ahorro Operativo (Eficiencia del Equipo)
Consultas automatizadas al mes: 1.920 (80 % de 2.400).
Consulta automatizadas al mes de las horas hombre hábiles: 1320
Horas – hombre liberadas: 1320 x 6min/prod = 132 horas mes (equivalente a liberar el 38 % de la capacidad operativa del equipo actual para que se enfoquen en ventas complejas, postventa o gestión de pedidos).
Horas-hombre liberadas: 132 horas/ Ahorro económico directo en tiempo: USD 1.124.64 / mes.(132h x usd 8.52/h)

b)	Fuera de horario
Ventas recuperadas fuera de horario: 86,4 ventas/mes (8 % de conversión sobre las 1.080 consultas nocturnas/fines de semana que antes se enfriaban).
Facturación adicional bruta: USD 7.344 / mes.
Ganancia neta adicional (25 % margen): USD 1.836,00 / mes.

c)	Balance Neto Mensual
Beneficio\ Neto\ Mensual = USD 1.124.64 + USD 1.836,00 – USD 120,00 = USD 2840.64

d)	Proyección de Retorno (12 Meses)

<img width="649" height="185" alt="image" src="https://github.com/user-attachments/assets/ae3512ae-516e-46c1-bdee-bd01b0515b88" />

e)	Beneficios Cualitativos y Escalabilidad
Escalabilidad sin aumento de plantilla. Permite incorporar nuevos canales digitales conectándolos al mismo motor central sin necesidad de contratar personal para turnos nocturnos.
Envío dinámico de catálogo. Al vincular el agente con la bd de la empresa, los clientes registrados reciben siempre precios y disponibilidad reales.
Reducción de costos ocultos. Evita el pago de horas extras o recargos nocturnos (que suelen encarecer la hora-hombre entre un 30 % y un 100 %).


En el escenario actual de IT Store (hoy con 2 personas en turnos de 8 horas), escalar de forma manual tiene techos operativos y financieros muy rígidos:

<img width="889" height="246" alt="image" src="https://github.com/user-attachments/assets/af097386-ec61-4609-8ef5-8d0ba9383342" />

#### 3.	¿En qué punto deja de tener sentido automatizar?
   
La automatización no es rentable en el 100 % de los escenarios. El retorno de inversión pierde sentido cuando se cruza alguno de estos cuatro umbrales críticos:
a) Volumen de consultas demasiado bajo (Umbral de masa crítica)
Si IT Store recibiera muy pocas consultas (por ejemplo, menos de 15 o 20 por día) y casi todas ocurrieran en horario comercial, el equipo actual de 2 personas tendría capacidad ociosa para absorberlas.
Efecto en el ROI: El ahorro en horas-hombre sería marginal y el Payback se estiraría a más de 18 o 24 meses, volviendo innecesaria la inversión inicial (CAPEX) de USD 2.500.

b) Complejidad técnica extrema y baja repetitividad (La regla del 80/20 invertida)
El ROI del informe asume que el 80 % de las consultas son repetitivas (precios, stock, envío de catálogo, compatibilidades básicas).
Cuándo falla: Si el negocio mutara hacia proyectos corporativos a medida donde cada consulta requiere diseño de arquitectura, cotización personalizada o negociación caso por caso, la tasa de automatización caería por debajo del 25 % – 30 %. El agente terminaría derivando casi todo a los humanos, sumando un paso burocrático sin ahorrar tiempo.

c) Datos maestros desactualizados (Costo de mantenimiento oculto)
Un agente que envía catálogos y precios necesita una fuente de verdad limpia (ERP, planilla sincronizada o base de datos).
Cuándo falla: Si IT Store cambia precios o stock manualmente diez veces al día sin integrarlo a un sistema, mantener sincronizada la base de conocimiento del agente costaría más horas-hombre de administración que responder las consultas directamente.

d) Sobredimensionamiento tecnológico (Sobreingeniería)
Cuando el costo mensual de infraestructura, licencias empresariales o consumo de modelos de IA súper pesados (OPEX) supera el ahorro generado.

Punto de quiebre financiero: Si el OPEX mensual subiera por encima de los USD 1.100 – USD 1.300 (por ejemplo, usando herramientas con cobro alto por conversación sumado a bajo ticket promedio), el margen neto de las ventas recuperadas no alcanzaría a cubrir el mantenimiento del sistema.
Resumen ejecutivo para tu presentación
"El modelo manual escala sumando sueldos; el modelo automatizado escala sumando capacidad de cómputo. Mientras el volumen supere las 25 consultas diarias y al menos el 60 % sean preguntas frecuentes o solicitud de catálogo, la automatización mantiene un ROI positivo y protege los márgenes de la empresa frente a picos de demanda."
