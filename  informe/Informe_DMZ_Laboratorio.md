# Informe de configuración de DMZ con Cisco Packet Tracer

**Autor:** Gonzalo Rodriguez
**Especialización en Ciberseguridad — 4Geeks Academy / UTEC**
**29 de junio de 2026**

---

## 1. Objetivo del laboratorio

El objetivo de este laboratorio fue construir y asegurar una Zona Desmilitarizada (DMZ) sobre una topología prearmada en Cisco Packet Tracer, partiendo de un escenario donde una organización necesita publicar un servidor web hacia Internet sin exponer su red interna. Para lograrlo configuré direccionamiento IP en las tres zonas, apliqué NAT estático para traducir la dirección privada del servidor a una dirección pública alcanzable desde el exterior, y diseñé listas de control de acceso que controlan qué tráfico puede circular entre cada segmento.

En concreto, el resultado buscado era doble: permitir únicamente tráfico HTTP desde Internet hacia la IP pública del servidor de la DMZ, y bloquear por completo cualquier conexión que se origine en la DMZ con destino a la red interna (LAN). Esa combinación es la que convierte a la DMZ en una zona de exposición controlada en lugar de un agujero hacia el resto de la infraestructura.

---

## 2. Topología implementada

La red se divide en tres segmentos independientes, todos conectados a un único router central que cumple el rol de firewall. El router Cisco ISR 2911, identificado como `Router_FW`, concentra las tres zonas y aplica sobre sus interfaces tanto el NAT como las ACLs.

**Composición de la red:**

- Cantidad de redes: tres (LAN interna, DMZ y red externa).
- Dispositivos: un router Cisco ISR 2911 (`Router_FW`), tres switches Cisco 2960 (`SW_Internal`, `SW_DMZ` y `SW_External`), un equipo de usuario interno (`PC_Internal`), un servidor web (`Web_DMZ`) y un equipo externo que simula Internet (`PC_External`).

**Función de cada zona:**

La LAN interna (`192.168.1.0/24`) representa a los usuarios de la organización y se considera la zona de confianza. La DMZ (`192.168.2.0/24`) aloja el servidor web: es una zona intermedia, expuesta de forma controlada hacia afuera pero aislada del resto. La red externa (`192.168.3.0/24`) simula Internet y se trata como zona no confiable. El `Router_FW` une los tres segmentos a través de sus interfaces `GigabitEthernet0/0` (LAN), `GigabitEthernet0/1` (DMZ) y `GigabitEthernet0/2` (externa), y es el único punto por donde puede pasar tráfico entre zonas, lo que lo vuelve el lugar natural para aplicar las reglas de seguridad.

![Topología del laboratorio en Cisco Packet Tracer](../evidencias/TOPOLOGIA.png)

*Figura 1. Topología del laboratorio en Cisco Packet Tracer, con las tres zonas conectadas al Router_FW.*

---

## 3. Plan de direccionamiento IP

El direccionamiento siguió el plan indicado en el enunciado, respetando exactamente las direcciones requeridas por la evaluación automática. Cada zona usa una subred /24 distinta, y la interfaz del router en cada segmento actúa como gateway de los dispositivos de esa zona.

| Dispositivo | IP | Máscara | Gateway |
|---|---|---|---|
| PC_Internal | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| Servidor Web (Web_DMZ) | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC_External | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |
| Router_FW Gi0/0 (LAN) | 192.168.1.1 | 255.255.255.0 | — |
| Router_FW Gi0/1 (DMZ) | 192.168.2.1 | 255.255.255.0 | — |
| Router_FW Gi0/2 (Ext) | 192.168.3.1 | 255.255.255.0 | — |

La IP `192.168.3.1` cumple un doble papel: es la dirección de la interfaz externa del router y, a la vez, la dirección pública con la que el servidor de la DMZ queda visible desde Internet gracias al NAT estático que se describe más adelante.

---

## 4. Configuración aplicada

Toda la configuración se realizó desde la CLI del `Router_FW`. El orden seguido fue: primero las interfaces, después el NAT y por último las ACLs, verificando la conectividad básica antes de aplicar cualquier regla de filtrado. Ese orden no es casual: aplicar las ACLs antes de comprobar que la red funciona dificulta mucho distinguir un error de direccionamiento de un bloqueo intencional.

### 4.1. Interfaces del router

Cada interfaz recibió la dirección correspondiente a su zona y se activó con `no shutdown`:

```
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface GigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
interface GigabitEthernet0/2
 ip address 192.168.3.1 255.255.255.0
 no shutdown
```

### 4.2. NAT estático

La interfaz de la DMZ se marcó como lado interno del NAT y la externa como lado externo, y se creó un mapeo uno a uno entre la dirección privada del servidor y la dirección pública:

```
interface GigabitEthernet0/1
 ip nat inside
interface GigabitEthernet0/2
 ip nat outside
ip nat inside source static 192.168.2.10 192.168.3.1
```

Con esto, cualquier petición que llegue desde Internet hacia `192.168.3.1` se traduce y se reenvía al servidor real en `192.168.2.10`. El cliente externo nunca conoce la dirección privada, y el servidor nunca ve la dirección de origen real: el router hace de intermediario en ambos sentidos.

### 4.3. Listas de control de acceso

Se aplicaron dos ACLs extendidas con propósitos distintos. La primera, sobre la interfaz externa en sentido entrante, deja pasar solamente tráfico HTTP hacia la IP pública del servidor; todo lo demás que venga de Internet queda bloqueado por la denegación implícita, incluido el ICMP:

```
access-list 101 permit tcp any host 192.168.3.1 eq 80
interface GigabitEthernet0/2
 ip access-group 101 in
```

La segunda ACL es la que protege la red interna. Su núcleo es una regla que deniega cualquier tráfico originado en la DMZ con destino a la LAN. El detalle importante está en la primera línea:

```
access-list 100 permit tcp 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255 established
access-list 100 deny ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
access-list 100 permit ip any any
interface GigabitEthernet0/1
 ip access-group 100 in
```

#### 4.3.1. Por qué fue necesaria la palabra clave `established`

La primera versión de esta ACL contenía solo la denegación DMZ hacia LAN seguida de un `permit ip any any`. Esa configuración rompía el acceso web legítimo de los usuarios internos al servidor. La causa es que el filtrado de una ACL extendida estándar es sin estado: evalúa cada paquete de forma aislada, sin recordar que pertenece a una conexión ya iniciada.

Cuando `PC_Internal` abre el navegador hacia el servidor, la ida (de la LAN a la DMZ) entra por la interfaz de la LAN y nunca toca la ACL de la DMZ. Pero la respuesta del servidor viaja de la DMZ hacia la LAN, entra por `GigabitEthernet0/1` y coincide con la regla de denegación, porque su origen es `192.168.2.0/24` y su destino `192.168.1.0/24`. Resultado: la respuesta se descarta, el handshake TCP no se completa y el navegador queda en blanco.

La palabra clave `established` resuelve esto permitiendo únicamente los paquetes TCP que ya son respuesta a una conexión existente (los que llevan activado el bit ACK), y manteniendo bloqueada cualquier conexión nueva iniciada desde la DMZ. Así el tráfico de retorno del servidor hacia los usuarios internos pasa, pero un atacante que comprometiera el servidor seguiría sin poder abrir conexiones hacia la red interna. Es importante notar que `established` solo cubre TCP: por eso un ping (ICMP) desde la LAN hacia la DMZ sigue fallando, lo cual es correcto porque el laboratorio solo exige acceso HTTP, no ICMP, entre esas zonas.

---

## 5. Verificaciones realizadas

Las pruebas se organizaron en tres etapas, siguiendo la lógica de validar primero la conectividad, luego el NAT y por último la seguridad. Todas las salidas se documentan en la sección de evidencias.

### 5.1. Conectividad básica

Antes de aplicar NAT y ACLs, cada dispositivo final hizo ping a su gateway. Los tres respondieron con el 100% de los paquetes, confirmando que el direccionamiento y el estado de las interfaces eran correctos (Figuras 2 a 4).

### 5.2. Funcionamiento del NAT, antes de las ACLs

Con el NAT configurado y el servicio HTTP activo en el servidor, se comprobó el acceso web desde dos puntos. `PC_External` cargó la página escribiendo la IP pública `192.168.3.1`, lo que valida la traducción del NAT, y `PC_Internal` cargó la misma página accediendo directamente a `192.168.2.10` (Figuras 5 y 6). Esto confirmó que la publicación del servicio funcionaba antes de endurecer la red.

### 5.3. Verificación final de seguridad

Una vez aplicadas las ACLs se repitieron y ampliaron las pruebas. El acceso HTTP desde Internet hacia la IP pública siguió funcionando (Figura 7), mientras que el ping desde `PC_External` hacia esa misma dirección pasó a fallar con el 100% de pérdida, porque la ACL externa solo permite HTTP y descarta el ICMP (Figura 8). Desde la LAN, el acceso web al servidor se mantuvo operativo gracias a la regla `established` (Figura 9).

La prueba de seguridad crítica fue el intento de conexión desde la DMZ hacia la LAN: el ping de `Web_DMZ` a `PC_Internal` devolvió `Destination host unreachable` con respuesta del propio gateway de la DMZ (`192.168.2.1`), lo que demuestra que no se trata de un paquete perdido sino de un rechazo activo del router al aplicar la denegación de la ACL (Figura 10). Finalmente, el estado del router confirmó el mapeo de NAT activo y los contadores de coincidencias de ambas ACLs, incluyendo aciertos tanto en la regla `established` como en la de denegación DMZ hacia LAN (Figura 11).

---

## 6. Conclusiones y recomendaciones

El laboratorio cumplió su objetivo: el servidor de la DMZ quedó publicado hacia Internet de forma controlada mediante NAT estático, expuesto únicamente por HTTP, y la red interna quedó protegida frente a cualquier conexión iniciada desde la DMZ. La lógica de fondo es la que da sentido a una DMZ: se expone lo mínimo imprescindible al exterior y se aísla esa zona de lo que realmente importa proteger, de modo que un servidor comprometido no se convierta en trampolín hacia la red interna.

El aprendizaje más valioso fue entender en la práctica que una ACL extendida estándar filtra sin estado y que, por lo tanto, bloquear un sentido del tráfico también afecta a las respuestas legítimas del sentido contrario. La palabra clave `established` permite distinguir el tráfico de retorno de una conexión nueva y resolver ese problema sin abrir la puerta a la DMZ. También quedó claro que ese mecanismo aplica solo a TCP, lo que explica que el ICMP entre zonas siga bloqueado aun cuando el HTTP funcione.

Como recomendación de método, conviene verificar siempre la conectividad básica y el funcionamiento del NAT antes de aplicar reglas de filtrado, porque mezclar ambos pasos hace muy difícil saber si un fallo viene de un error de direccionamiento o de un bloqueo intencional. De cara a un entorno real, el filtrado por `established` es una solución correcta pero limitada: lo natural sería sustituirlo por un firewall con estado, como una política basada en zonas (Zone-Based Policy Firewall), que mantiene una tabla de conexiones y gestiona el tráfico de retorno de forma automática. Del mismo modo, en producción se aplicarían controles también sobre la interfaz de la LAN, se publicaría el servicio por HTTPS además de HTTP, y se reforzaría el registro y monitoreo del tráfico que cruza el router.

---

## 7. Capturas de evidencia

Las siguientes capturas documentan cada prueba descrita en la sección 5, en el mismo orden en que se realizaron.

### 7.1. Conectividad básica

![Ping desde PC_Internal a su gateway](../evidencias/1_ping_192_168_1_1.png)

*Figura 2. Ping desde PC_Internal a su gateway (192.168.1.1): respuesta correcta, 0% de pérdida.*

![Ping desde Web_DMZ a su gateway](../evidencias/2_ping_192_168_2_1.png)

*Figura 3. Ping desde Web_DMZ a su gateway (192.168.2.1): respuesta correcta, 0% de pérdida.*

![Ping desde PC_External a su gateway](../evidencias/3_ping_192_168_3_1.png)

*Figura 4. Ping desde PC_External a su gateway (192.168.3.1): respuesta correcta, 0% de pérdida.*

### 7.2. Acceso web antes de aplicar las ACLs

![PC_External accede al servidor por la IP pública](../evidencias/4_buscar_192_168_3_1_en_external.png)

*Figura 5. PC_External accede al servidor por la IP pública 192.168.3.1 a través del NAT.*

![PC_Internal accede al servidor directamente](../evidencias/5_buscar_192_168_2_10_en_pc_internal.png)

*Figura 6. PC_Internal accede al servidor directamente por 192.168.2.10.*

### 7.3. Verificación final de seguridad y funcionalidad

![Acceso HTTP desde PC_External sigue funcionando](../evidencias/6_external_a_192_168_3_1.png)

*Figura 7. Tras aplicar las ACLs, el acceso HTTP desde PC_External a 192.168.3.1 sigue funcionando.*

![El ping desde PC_External falla](../evidencias/7_ping_external_a_ip_192_168_3_1.png)

*Figura 8. El ping desde PC_External a 192.168.3.1 falla: la ACL externa solo permite HTTP y bloquea el ICMP.*

![PC_Internal mantiene el acceso web](../evidencias/8_conexion_web_desde_internal_a_192_168_2_10.png)

*Figura 9. PC_Internal mantiene el acceso web al servidor gracias a la regla TCP established.*

![El ping desde Web_DMZ a la LAN es rechazado](../evidencias/10_Ping_desde_Web_DMZ_a_la_LAN.png)

*Figura 10. El ping desde Web_DMZ a la LAN es rechazado activamente por el router (Destination host unreachable).*

![Estado del NAT y de las ACLs en el Router_FW](../evidencias/9_Estado_del_NAT_y_las_ACLs_en_el_router_.png)

*Figura 11. Estado del NAT y de las ACLs en el Router_FW, con el mapeo activo y los contadores de coincidencias.*
