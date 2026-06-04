# ARP Poisoning Lab

## Descripción

Esta práctica tiene como objetivo comprender el funcionamiento del protocolo ARP (Address Resolution Protocol) y demostrar cómo un atacante puede manipular las tablas ARP de los dispositivos de una red local mediante una técnica conocida como ARP Poisoning o ARP Spoofing.

La actividad se realizó en un entorno controlado con fines educativos y de investigación en seguridad informática.

---

## Objetivos

* Comprender el funcionamiento del protocolo ARP.
* Analizar el proceso de resolución de direcciones IP a direcciones MAC.
* Identificar cómo funciona un ataque ARP Poisoning.
* Observar el impacto del ataque sobre la comunicación de red.
* Conocer medidas de mitigación y detección.

---

## Herramientas Utilizadas

* Kali Linux
* Wireshark
* Máquina víctima
* Router/Gateway
* Red local de laboratorio

---

## Conceptos Previos

### ARP (Address Resolution Protocol)

ARP es un protocolo utilizado para asociar una dirección IP con una dirección MAC dentro de una red local.

Cuando un dispositivo necesita comunicarse con otro host de la misma red, envía una solicitud ARP para conocer la dirección MAC correspondiente a una dirección IP determinada.

---

## Escenario a replicar en el Laboratorio

| Dispositivo | Dirección IP |
| ----------- | ------------ |
| Atacante    | 192.168.1.X  |
| Víctima     | 192.168.1.X  |
| Gateway     | 192.168.1.1  |

El atacante se posiciona entre la víctima y el gateway mediante el envío de respuestas ARP falsas.

---

## Procedimiento

### 1. Identificación de Hosts

Se identificaron los dispositivos presentes en la red local.

### 2. Captura de Tráfico

Se inició una captura con Wireshark para observar solicitudes y respuestas ARP.

Filtro utilizado:

```text id="d35ehg"
arp
```

### 3. Ejecución del Ataque

Se enviaron respuestas ARP falsificadas para asociar la dirección IP del gateway con la dirección MAC del atacante.

Como resultado, la víctima actualizó su tabla ARP con información incorrecta.

### 4. Verificación

Se verificó que el tráfico de la víctima comenzó a pasar a través del equipo atacante antes de llegar al gateway.

---

## Impacto de Seguridad

Un ataque ARP Poisoning puede permitir:

* Intercepción de tráfico de red.
* Ataques Man-in-the-Middle (MITM).
* Robo de credenciales.
* Manipulación de datos transmitidos.
* Redirección de conexiones.
* Denegación de servicio parcial o total.

---

## Detección

Algunos indicadores de ARP Poisoning incluyen:

* Cambios inesperados en la tabla ARP.
* Múltiples direcciones IP asociadas a una misma MAC.
* Incremento inusual del tráfico ARP.
* Alertas generadas por IDS/IPS.

---

## Medidas de Mitigación

* Uso de entradas ARP estáticas.
* Segmentación mediante VLANs.
* Implementación de Dynamic ARP Inspection (DAI).
* Monitoreo continuo de tráfico ARP.
* Utilización de protocolos cifrados como HTTPS y SSH.
* Implementación de soluciones IDS/IPS.

---

## Conclusiones

El laboratorio permitió comprender cómo funciona el protocolo ARP y cómo puede ser explotado para realizar ataques de intermediario dentro de una red local.

ARP Poisoning representa una amenaza significativa en redes no protegidas, por lo que es fundamental implementar controles de monitoreo, segmentación y validación de tráfico para reducir la superficie de ataque.

---

## Conocimientos Aplicados

* ARP
* ARP Spoofing
* ARP Poisoning
* Man-in-the-Middle (MITM)
* Wireshark
* Network Security
* Packet Analysis
* Network Monitoring
* VLAN
* IDS/IPS

---

