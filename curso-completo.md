# OMS, FIX y conexión a bolsa

> La tecnología que lleva una orden desde la pantalla del cliente hasta el motor de la bolsa: el sistema de gestión de órdenes (OMS) y el de ejecución (EMS), los controles previos, el protocolo FIX en su capa de sesión y de aplicación, los *gateways* de la bolsa, el acceso directo al mercado, la latencia y las pruebas de certificación.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/oms-y-fix/

---

# Tabla de contenido

*Los 13 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/oms-y-fix/temario.html.

## Parte 1 · La ruta de la orden

Por dónde pasa una orden dentro de la casa de bolsa y qué sistema la recibe, la ejecuta y la detiene si algo está mal.

### 01. La ruta de la orden de punta a punta

Todos los sistemas por los que pasa una orden, de la app a la bolsa y de vuelta, y qué hace cada uno en una frase.

- La analogía del pedido en un restaurante: el mesero, la comanda, la cocina y la cuenta
- El mapa en una página: canal, OMS, controles, EMS, motor FIX, *gateway*, bolsa (el mapa completo está en Sociedades de corretaje)
- El camino de vuelta: confirmaciones, ejecuciones parciales y la copia para riesgo y *back office*
- Dentro de la casa y fuera de ella: qué sistemas son propios, de proveedor o de la bolsa
- Los tres idiomas: el del canal, el interno y el de la bolsa
- La casa de bolsa ficticia y su proyecto: conectar una bolsa nueva y dar acceso directo a un cliente

**Laboratorios**

- Sigue la orden: toca «comprar» y mira la orden atravesar cada sistema con su hora; abre cada caja y lee qué le agregó

**Lo que te llevas:** Una orden no es un mensaje sino un viaje: cada sistema le agrega algo, la puede detener y debe poder decir dónde está.

### 02. El OMS por dentro: el registro que no puede perder una orden

Cómo modela el OMS una orden, su máquina de estados, las órdenes madre e hijas, las asignaciones y la auditoría.

- La analogía del libro de comandas de la cocina: cada pedido con número, estado y hora
- El modelo de la orden: identificadores, lado, cantidad, precio, vigencia, cuenta
- La máquina de estados: nueva, aceptada, parcial, ejecutada, cancelada, rechazada, y las transiciones que no se permiten
- Órdenes madre e hijas: partir una orden grande en pedazos
- Órdenes de bloque y asignación: una orden por varias cuentas de clientes
- Persistir y recuperar: qué pasa con las órdenes vivas si el OMS se reinicia
- Pista de auditoría: quién hizo qué, cuándo y desde dónde

**Laboratorios**

- Máquina de estados: aplica eventos a una orden (aceptación, ejecución parcial, cancelación, rechazo) y mira qué transiciones acepta y cuáles rechaza el OMS
- Madre e hijas: parte una orden de diez mil acciones en hijas, ejecuta algunas y mira cómo se recalcula la madre

**Lo que te llevas:** El OMS es la fuente de verdad del estado de cada orden: si él no lo sabe, nadie lo sabe.

### 03. El EMS y el enrutamiento: ejecutar en el mercado

Qué hace el sistema de gestión de ejecución, cómo se decide a qué mercado va cada orden y dónde termina el OMS y empieza el EMS.

- La analogía del despachador de taxis: el pedido ya está, falta elegir el carro y la ruta
- La pantalla del operador: órdenes del cliente, órdenes al mercado, libro y ejecuciones
- Enrutamiento: a qué mercado, a qué *broker* o a qué algoritmo va cada orden
- Enrutamiento inteligente (*smart order routing*) explicado sin fórmulas (los algoritmos de ejecución están en Análisis técnico y *trading* algorítmico)
- OMS, EMS u OEMS: cuándo conviene uno, otro o los dos en uno
- Ejemplos del mercado: plataformas de proveedor frente a desarrollos propios

**Laboratorios**

- Despachador: envía órdenes de distinto tamaño a dos mercados simulados con precios y profundidad distintos y mira cuál ruta da mejor precio promedio
- ¿OMS o EMS?: reparte veinte funciones entre los dos sistemas y mira qué se rompe cuando una queda en el lugar equivocado

**Lo que te llevas:** El OMS decide qué se compra y para quién; el EMS decide dónde y cómo se ejecuta.

### 04. Controles previos: lo que detiene una orden antes de que salga

Los límites de crédito, de tamaño y de precio, el botón para apagarlo todo y por qué estos controles son una obligación y no un lujo.

- La analogía del cajero que no te deja retirar más de lo que tienes
- Controles de cliente: saldo, crédito, posición, perfil e instrumentos permitidos
- Controles de orden: dedo gordo (*fat finger*), tamaño máximo, bandas de precio y duplicados
- Controles de flujo: órdenes por segundo, exposición acumulada y concentración
- El interruptor de emergencia (*kill switch*): apagar a un cliente, a una mesa o a todo
- Dónde viven los controles: en el OMS, en un servidor aparte o en el *hardware*, y cuánto tiempo cuestan
- La obligación: la regla de acceso al mercado de la SEC (15c3-5) como ejemplo público
- Knight Capital, 2012: lo que pasa cuando un error sale sin control

**Laboratorios**

- Controles en vivo: ajusta los límites y lanza veinte órdenes con errores; mira cuáles detiene cada control y cuáles llegan al mercado
- Interruptor de emergencia: un algoritmo se desboca y envía órdenes sin parar; decide en qué segundo apretas el botón y mira la pérdida

**Lo que te llevas:** Ningún control previo es opcional: un error sin freno se multiplica a la velocidad del mercado.

## Parte 2 · El protocolo FIX

El idioma común de los mercados: cómo se escribe un mensaje, cómo se mantiene viva la conversación y qué se dice en ella.

### 05. Anatomía de un mensaje FIX: etiqueta, valor y suma de verificación

Cómo está escrito un mensaje FIX campo por campo, qué lleva el encabezado y el final, y cómo se comprueba que llegó entero.

- La analogía del formulario universal: cada casilla con un número y un significado
- Etiqueta=valor y el separador invisible
- El encabezado: versión, largo del cuerpo, tipo de mensaje, remitente, destinatario, secuencia y hora
- El cuerpo: los campos de la orden y los grupos que se repiten
- El final: la suma de verificación (etiqueta 10) y cómo se calcula
- El diccionario: tipos de dato, campos obligatorios y valores permitidos
- Leer un registro FIX a ojo: el oficio del soporte de la mesa

**Laboratorios**

- Decodificador FIX: pega un mensaje y mira cada etiqueta traducida; cambia un campo y mira cómo cambian el largo y la suma de verificación
- Armador de mensajes: arma una orden de compra limitada campo por campo y mira qué te rechaza el validador si falta un obligatorio

**Lo que te llevas:** Un mensaje FIX es un formulario de campos numerados con su largo y su suma de verificación: se puede leer, validar y reconstruir.

### 06. La capa de sesión: la conversación que no pierde mensajes

Cómo se abre, se mantiene y se cierra una sesión FIX, y cómo los números de secuencia recuperan lo perdido cuando se corta la línea.

- La analogía de la llamada por radio: «¿me copias?», «cambio» y repetir lo que no se oyó
- Inicio de sesión (*logon*): quién es quién y desde qué número sigue
- Latidos (*heartbeats*) y solicitud de prueba: saber que el otro sigue ahí
- Números de secuencia: entrantes y salientes, y por qué nunca se saltan
- Pedir reenvío y rellenar huecos (*resend request*, *gap fill*): recuperar lo perdido sin repetir órdenes
- Reinicio de secuencias, fin de sesión y el día FIX
- Sesión y aplicación separadas: FIXT y por qué la sesión no sabe nada de órdenes

**Laboratorios**

- Conversación FIX: abre una sesión, envía tres órdenes, corta la conexión a mitad de camino, reconecta y mira cómo se piden y se reenvían los mensajes perdidos
- Secuencias desfasadas: reinicia un lado sin avisar al otro y mira qué pasa al reconectar; arréglalo con el mensaje correcto

**Lo que te llevas:** La sesión garantiza que cada mensaje llegue una vez y en orden; por eso una orden sobrevive a un corte de línea.

### 07. La capa de aplicación: órdenes, ejecuciones y cancelaciones

Los mensajes de negocio que más se usan, cómo se encadenan los identificadores y cómo se lee un reporte de ejecución.

- La analogía del pedido, la confirmación y el cambio de pedido en el restaurante
- Nueva orden (35=D): los campos que no pueden faltar
- Reporte de ejecución (35=8): tipo de ejecución, estado de la orden, cantidad ejecutada y pendiente
- Cancelar y reemplazar (35=F y 35=G): la cadena de identificadores de orden del cliente
- Rechazos: de sesión, de negocio y de cancelación
- Asignaciones y confirmaciones: repartir la ejecución entre cuentas
- La copia de ejecuciones (*drop copy*): lo que reciben riesgo y *back office*

**Laboratorios**

- Ciclo de una orden: envía una orden, recibe ejecuciones parciales, reemplaza el precio y cancela el resto; mira cada reporte y cómo cambian los identificadores
- Reporte de ejecución: lee diez reportes y reconstruye el estado de la orden en cada momento; luego encuentra el que no cuadra

**Lo que te llevas:** Cada orden tiene una cadena de identificadores y cada reporte dice cuánto se ejecutó y cuánto falta: con eso se reconstruye su historia completa.

### 08. Motores FIX, dialectos y variantes

El programa que habla FIX por la casa de bolsa, las reglas propias de cada contraparte y los parientes binarios para baja latencia.

- La analogía del idioma con acentos: todos hablan español, cada país con sus palabras
- El motor FIX: sesiones, almacén de mensajes, registros y diccionarios (ejemplos públicos: QuickFIX/J, QuickFIX/n)
- Las reglas de la contraparte (*rules of engagement*): campos propios y valores permitidos
- Versiones: FIX 4.2, 4.4 y 5.0, y por qué conviven todas
- Parientes: FIXML, los formatos binarios SBE y FAST, y FIXatdl para describir algoritmos
- Traducir entre dialectos: el motor en medio de dos contrapartes

**Laboratorios**

- Dialectos: envía la misma orden a tres contrapartes simuladas con reglas distintas y mira qué campo rechaza cada una; ajusta el diccionario hasta que las tres acepten
- Texto o binario: compara el mismo mensaje en FIX de texto y en SBE, y mira el tamaño y el tiempo de lectura de cada uno

**Lo que te llevas:** FIX es un estándar con dialectos: conectarse a una contraparte es aprender sus reglas y escribirlas en el diccionario.

## Parte 3 · La conexión a la bolsa

La puerta de la bolsa, sus reglas técnicas y la responsabilidad de dejar que un cliente entre directo por ella.

### 09. *Gateways* de la bolsa: la puerta y sus reglas

Por dónde entra la casa de bolsa al mercado, con qué protocolos y sesiones, qué límites impone la bolsa y qué pasa cuando el enlace se cae.

- La analogía de la ventanilla de un banco con turnos y horario
- *Gateways* de órdenes y de datos: qué entra por cada uno (los datos de mercado a fondo están en Sociedades de corretaje)
- Protocolos de la bolsa: FIX y protocolos nativos binarios (OUCH de Nasdaq como ejemplo público)
- Sesiones, identificadores de participante y permisos
- Límites de mensajes (*throttling*) y cancelación al desconectarse
- Redundancia: enlaces dobles, sitios alternos y conmutación (las redes a fondo están en Redes de computadoras)
- El horario de la bolsa: preapertura, subasta, continuo, cierre y lo que acepta el *gateway* en cada fase

**Laboratorios**

- Límite de mensajes: sube el ritmo de órdenes por segundo y mira cuándo el *gateway* empieza a rechazar y qué hace el OMS con la cola
- Corte del enlace: corta el enlace principal, mira la cancelación automática y la conmutación al alterno, y decide qué órdenes reenviar

**Lo que te llevas:** Conectarse a una bolsa es aceptar sus reglas técnicas: protocolo, límites, horarios y un plan para cuando el enlace se cae.

### 10. Acceso directo al mercado y acceso patrocinado

Cómo un cliente institucional envía sus órdenes a la bolsa por la casa de bolsa, quién responde por ellas y qué controles no se pueden delegar.

- La analogía de prestar el carro: el cliente maneja, pero el seguro es tuyo
- Acceso directo (DMA): el cliente envía por los sistemas de la casa de bolsa
- Acceso patrocinado: el cliente entra con el código de la casa de bolsa por su propia conexión
- Quién responde: la casa de bolsa frente a la bolsa y al regulador
- Controles que no se delegan: crédito, límites e interruptor de emergencia sobre el flujo del cliente
- Conectar al cliente: su sesión FIX, sus reglas, su certificación y su contrato

**Laboratorios**

- Prestar el carro: dale acceso directo al gestor del ejemplo, configura sus límites y mira qué pasa cuando su algoritmo envía una orden con un error de tamaño

**Lo que te llevas:** El cliente puede llegar directo al mercado, pero la responsabilidad no se transfiere: los controles de la casa de bolsa van siempre en el medio.

## Parte 4 · Rápido, probado y en operación

Medir el tiempo, pasar las pruebas de la bolsa y operar la conexión cada día sin sorpresas.

### 11. Latencia: dónde se va cada microsegundo

Cómo se mide el tiempo de una orden de punta a punta, en qué pieza se gasta y por qué el promedio engaña.

- La analogía de la carrera de relevos: el tiempo total es la suma de cada tramo y cada entrega
- Medir: marcas de tiempo en cada salto y relojes sincronizados (NTP y PTP)
- El presupuesto de latencia: canal, controles, motor FIX, red y *gateway*
- Percentiles y colas: por qué importa el peor uno por ciento y no el promedio
- Lo que la sube: colas, registros, recolección de basura y controles mal ubicados
- Cuánto importa para cada negocio: el inversionista de la app frente a la mesa institucional (colocación y alta frecuencia a fondo en Análisis técnico y *trading* algorítmico)

**Laboratorios**

- Relevos: mira la latencia de una orden tramo por tramo, cambia de lugar los controles y el registro, y mira cómo se mueve el total
- El promedio engaña: compara dos sistemas con el mismo promedio y percentiles distintos, y mira cuál pierde más órdenes en un día agitado

**Lo que te llevas:** La latencia se mide salto por salto y en percentiles; el promedio esconde justo los momentos que importan.

### 12. Pruebas de certificación: antes de la primera orden real

Qué pruebas pide la bolsa o la contraparte, cómo se preparan los ambientes y qué se revisa el día de salida a producción.

- La analogía del examen de manejo: no basta con saber, hay que demostrarlo frente al examinador
- Ambientes: desarrollo, pruebas de la bolsa, certificación y producción
- El guion de certificación: sesión, órdenes, cancelaciones, rechazos y recuperación
- Pruebas de recuperación: cortes, reinicios, secuencias desfasadas y conmutación al sitio alterno
- Pruebas de controles y de carga: demostrar que el freno funciona y que el sistema aguanta
- El día de salida: lista de verificación, órdenes de prueba en producción y vuelta atrás

**Laboratorios**

- Examen de certificación: corre el guion de la bolsa ficticia contra tu sesión simulada, falla un escenario y corrígelo hasta aprobar
- Lista de salida: ordena los pasos del día de salida a producción y mira qué pasa si te saltas uno

**Lo que te llevas:** Nada llega a producción sin un guion de pruebas aprobado por la contraparte, incluida la prueba de qué pasa cuando todo falla.

### 13. Operar las conexiones cada día: monitoreo, conciliación e incidentes

El día de la mesa de soporte: abrir las sesiones, vigilarlas, conciliar las ejecuciones y responder cuando algo se rompe en pleno mercado.

- La analogía de la torre de control del aeropuerto
- El inicio del día: sesiones, secuencias, parámetros y listas de instrumentos
- Monitorear sesiones: estados, latidos, latencia, rechazos y colas (el monitoreo en general está en DevOps)
- Conciliar: las ejecuciones del OMS contra la copia de ejecuciones y contra la bolsa
- Incidentes en pleno mercado: órdenes huérfanas, sesiones caídas y ejecuciones que no llegaron
- Manuales de respuesta y revisión después del incidente
- El cierre del día y el traspaso al *back office* (la compensación y la liquidación están en Sociedades de corretaje)

**Laboratorios**

- Torre de control: vigila un tablero de diez sesiones durante una mañana simulada, detecta la que se degrada y actúa antes de que se caiga
- Conciliación: cruza las ejecuciones del OMS con la copia de la bolsa, encuentra la que falta y decide qué hacer con la posición del cliente

**Lo que te llevas:** Una conexión se opera todos los días: se abre, se vigila, se concilia y se cierra, con un manual para cuando algo falla.
