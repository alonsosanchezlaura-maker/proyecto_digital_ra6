# 🚀 Proyecto de Transformación Digital (RA6)

## 🧑‍💼 1. Empresa
- Nombre de la empresa:
  SwiftRoute Logística S.L.
  
- Sector:
  Transporte y Mensajería (Última milla).
  
- Descripción breve:
  Gestión basada en procesos manuales. Los repartidores usan hojas de ruta en papel, la comunicación con el cliente     es telefónica y el almacén se gestiona con hojas de cálculo locales (Excel) sin sincronización en tiempo real.

---

## 🎯 2. Objetivos estratégicos (SMART)

### Objetivo 1
- Descripción:
  Implementar un sistema de pedidos autogestionados mediante códigos QR en las mesas para agilizar la rotación y        reducir el tiempo de atención.
- Métrica:
  Reducción del tiempo medio de espera (desde la llegada hasta el primer servicio) en un 25%.
- Plazo:
  3 meses tras la implementación.

### Objetivo 2
- Descripción:
  Digitalizar el control de almacén para minimizar el desperdicio de alimentos mediante un sistema de alertas de stock y caducidad.
- Métrica:
  Reducción del coste por desperdicio de materia prima (merma) en un 15%.
- Plazo:
  6 meses desde el inicio del proyecto.

### Objetivo 3
- Descripción:
  Crear un programa de fidelización digital para capturar datos de clientes y automatizar campañas de marketing personalizadas.
- Métrica:
  Registro del 40% de los clientes habituales en la base de datos y un aumento del 10% en la recurrencia mensual.
- Plazo:
  12 meses para completar el ciclo de fidelización.

---

## 🏢 3. Áreas de la empresa

| Área | Función | Sub-objetivo digital | Impacto esperado |
|------|--------|----------------------|------------------|
|sala  |Servicio directo al cliente y gestión de mesas.|cliente y gestión de mesas.	Implementar pedidos vía QR y pagos móviles integrados.|Reducción del tiempo de espera y mayor rotación de mesas.|
|Cocina|Elaboración de platos y gestión de comandas.|Sustituir tickets de papel por pantallas KDS inteligentes.       |Eliminación de errores en pedidos y mejor coordinación de tiempos.|
|Almacén|Control de existencias y recepción de pedidos.|Automatizar el control de stock mediante software ERP.        |Reducción del 15% en mermas y optimización de compras.                  |

---

## ⚙️ 4. Tecnologías habilitadoras digitales (THD)

- Tecnología 1:
  Cloud Computing (Computación en la Nube)
  - Uso en la empresa:
    Centralizar toda la información (ventas, stock, datos de clientes) en un servidor remoto. Esto permite que el dueño acceda a las métricas del restaurante en tiempo real desde cualquier dispositivo y asegura que Sala y Cocina estén siempre sincronizadas.
    
- Tecnología 2:
  Internet de las Cosas (IoT)
  - Uso en la empresa:
    Instalación de sensores inteligentes en cámaras frigoríficas para monitorizar la temperatura 24/7. Si hay una anomalía, el sistema envía una alerta al móvil para evitar la pérdida de género por rotura de la cadena de frío.
- Tecnología 3:
  Big Data y Analítica de Datos
  - Uso en la empresa:
    Procesar el histórico de ventas para identificar qué platos son los más rentables y cuáles no funcionan. También permite predecir cuántos clientes vendrán un martes frente a un sábado para ajustar los turnos del personal.
- Tecnología 4:
  Aplicaciones Web y Móviles (PWA)
  - Uso en la empresa:
    Desarrollo de la interfaz de autogestión para el cliente. A través de una Web App, el usuario escanea el QR, consulta la carta digital, realiza el pedido y paga, todo sin necesidad de descargar una app pesada de la tienda.
- Tecnología 5:
  Ciberseguridad (Sistemas de cifrado y firewalls)
  - Uso en la empresa:
    Implementar protocolos de seguridad para proteger las transacciones bancarias de los clientes y asegurar que la base de datos de fidelización cumpla con la normativa de protección de datos (RGPD), evitando accesos no autorizados.

---

## 📊 5. Datos y tratamiento de la información

- Tipos de datos que genera la empresa:
  * Transaccionales: Importe del ticket, platos consumidos, método de pago.

  * Operativos: Tiempos de preparación en cocina, niveles de stock, mermas registradas.

  * De Cliente: Email, frecuencia de visita, preferencias alimentarias (alérgenos) y valoraciones del servicio.

  * Logísticos: Horarios de entrega de proveedores y fluctuación de precios de compra.
    
- Cómo se capturan:
  A través de los dispositivos TPV (Terminal Punto de Venta) en sala, las cartas digitales QR, los registros de         entrada de mercancía en el software de gestión y las encuestas de satisfacción digitales enviadas tras el pago.
  
- Cómo se almacenan:
  Se centralizan en una base de datos relacional (SQL) alojada en un entorno de Cloud Computing. Se realizan copias     de seguridad automáticas diarias para garantizar la integridad de la información frente a posibles fallos locales.
  
- Cómo se procesan:
  El sistema utiliza algoritmos de ETL (Extracción, Transformación y Carga) que limpian los datos duplicados y los      clasifican por categorías (ventas, inventario, clientes) para que sean legibles por las diferentes áreas del          restaurante.
  
- Cómo se analizan:
  Mediante un panel de Business Intelligence (BI) que visualiza KPIs (indicadores clave) en gráficos. Se analizan       tendencias como el "índice de popularidad de platos" vs "margen de beneficio" (ingeniería de menús) y la              recurrencia de clientes por franjas horarias.
  
- Uso en la toma de decisiones:
  Los datos permiten decidir qué platos eliminar o promocionar de la carta, cuándo realizar pedidos a proveedores       para evitar roturas de stock sin sobrecostes y ajustar el número de camareros necesarios según la previsión de        afluencia, optimizando así los costes de personal.

---

## 🔐 6. Seguridad y riesgos

### Riesgos identificados
1.Ataques de Ransomware: Bloqueo del sistema de gestión que impida operar en cocina y sala, paralizando el restaurante.

2.Fuga de datos de clientes: Acceso no autorizado a la base de datos de fidelización (emails y preferencias), vulnerando el RGPD.

3.Interrupción de conectividad: Fallo del servicio de internet que desconecte las cartas QR y las pasarelas de pago.

### Medidas de protección
1.Cifrado SSL/TLS y cortafuegos: Protección de todas las comunicaciones de red y transacciones bancarias.

2.Copias de seguridad automatizadas (Backups): Almacenamiento diario cifrado en una ubicación física distinta o en una nube secundaria.

3.Autenticación de doble factor (2FA): Obligatorio para cualquier acceso administrativo al ERP o CRM del restaurante.

---

## 👨‍💻 7. Recursos humanos

- Nuevos perfiles necesarios:
  Un Gestor de Contenidos Digitales (a tiempo parcial) para actualizar la carta y promociones, y un Analista de         Datos/BI externo para informes mensuales.
  
- Formación requerida:
  Capacitación del personal de sala en el uso del nuevo TPV táctil y protocolos de ciberseguridad básica (gestión de    contraseñas y detección de phishing).

- Cambios organizativos:
  El personal de sala pasa de ser "tomadores de pedidos" a "anfitriones de experiencia", delegando la tarea             administrativa a la tecnología.

---

## 🔗 8. Integración de sistemas

- ERP utilizado o propuesto:
  Microsoft Dynamics 365 Business Central (módulo restauración) o Odoo, para gestionar compras, stock y contabilidad.
  
- CRM utilizado o propuesto:
  Salesforce Essentials o HubSpot, integrado con el sistema de reservas para personalizar la atención al cliente.
  
- BPM / automatización:
  Uso de Zapier para conectar el TPV con el CRM; por ejemplo, al cerrar un ticket, se añade automáticamente la visita   al perfil del cliente.
  
- Integración entre sistemas:
  Sincronización total mediante APIs rest; el stock se descuenta en el ERP cuando el TPV registra una venta, y el CRM   lanza promociones basadas en ese inventario sobrante.

---

## 💡 9. Valor del proyecto

- Beneficios económicos:
  Reducción del 10% en costes de materia prima por mejor control de stock y aumento del ticket medio mediante           sugerencias automáticas en la carta QR.
  
- Mejora operativa:
  Eliminación de errores en comandas y reducción del tráfico innecesario de camareros entre sala y cocina.
  
- Ventaja competitiva:
  Diferenciación por agilidad tecnológica y capacidad de ofrecer un servicio personalizado basado en los gustos         reales del cliente.
  
- Riesgos de no digitalizar:
  Pérdida de relevancia frente a competidores "nativos digitales", incapacidad para gestionar costes en épocas de       inflación y estancamiento en la captación de público joven.

---

## 📐 10. Modelado UML (OBLIGATORIO)

### Casos de uso
- Actores:
  Cliente, Camarero, Cocinero, Administrador.
- Funcionalidades principales:
  * Cliente: Escanear QR, Realizar Pedido, Pagar Cuenta.

  * Cocinero: Consultar Comanda, Marcar Plato Preparado.

  * Administrador: Gestionar Inventario, Consultar Reporte de Ventas.

### Diagrama de clases
- Entidades principales:
  Cliente, Pedido, Plato, Ingrediente, Mesa.
  
- Relaciones:
  * Un Pedido contiene uno o muchos Platos (1..*).

  * Un Plato se compone de varios Ingredientes (Agregación).

  * Un Cliente puede realizar múltiples Pedidos a lo largo del tiempo (1..N).

### Diagrama de secuencia (opcional)
- Caso representado:
  Proceso de pedido desde QR.

  Cliente -> Interfaz Web: Selecciona plato.

  Interfaz Web -> Servidor: Valida stock en base de datos.

  Servidor -> Pantalla Cocina: Notifica nueva comanda.

  Servidor -> Cliente: Confirma pedido recibido.

---
11 Conclusión
La transformación digital de TechEat Solutions no es un lujo, sino la base de una operativa eficiente en 2026. La integración de sistemas en la nube y el análisis de datos permitirán que el restaurante crezca de forma inteligente, optimizando recursos y ofreciendo una experiencia moderna y sin fricciones para el cliente.
