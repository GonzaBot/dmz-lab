# Diseño y aseguramiento de una DMZ en Cisco Packet Tracer

Proyecto de seguridad de redes que implementa una arquitectura de Zona Desmilitarizada (DMZ) para publicar un servicio web hacia Internet manteniendo aislada la red interna. El escenario reproduce un caso real de segmentación de red y control de tráfico mediante firewall sobre un router Cisco ISR.

## Competencias aplicadas

- Segmentación de red en zonas de confianza diferenciadas (LAN, DMZ y red externa).
- Publicación controlada de servicios internos mediante NAT estático.
- Control de tráfico entre zonas con listas de control de acceso (ACLs) aplicadas por interfaz y sentido.
- Filtrado del tráfico de retorno con la palabra clave `established`, distinguiendo respuestas de conexiones legítimas de intentos de conexión nuevos.
- Validación funcional y de seguridad de toda la configuración.

## Arquitectura

Tres segmentos conectados a un router central que actúa como firewall (`Router_FW`, Cisco ISR 2911):

| Zona | Red | Interfaz | Rol |
|---|---|---|---|
| LAN interna | `192.168.1.0/24` | `Gi0/0` | Zona de confianza (usuarios internos) |
| DMZ | `192.168.2.0/24` | `Gi0/1` | Servidor web expuesto de forma controlada |
| Red externa | `192.168.3.0/24` | `Gi0/2` | Red no confiable (simula Internet) |

El servidor de la DMZ se publica hacia el exterior mediante NAT estático, exponiendo únicamente HTTP. Cualquier conexión iniciada desde la DMZ hacia la red interna queda bloqueada, de modo que un servidor comprometido no pueda usarse como pivote hacia los activos sensibles.

## Contenido del repositorio

```
.
├── DMZ_PROJECT.pka                     # Proyecto de Cisco Packet Tracer
├── informe/
│   └── Informe_DMZ_Laboratorio.md      # Informe técnico completo
├── evidencias/                         # Capturas de las pruebas de validación
└── README.md
```

El informe documenta el objetivo, la topología, el plan de direccionamiento, la configuración aplicada (interfaces, NAT y ACLs), las verificaciones realizadas y las conclusiones, con sus respectivas evidencias.

## Herramientas

Cisco Packet Tracer · Cisco IOS (router ISR 2911, switches Catalyst 2960)

## Autor

**Gonzalo Rodriguez** · [GitHub](https://github.com/GonzaBot) · [LinkedIn](https://www.linkedin.com/in/gonzardem)
