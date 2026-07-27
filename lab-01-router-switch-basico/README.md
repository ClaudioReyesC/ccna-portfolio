# Lab 01 — Configuración básica de Router y Switch

## 🎯 Objetivos

- Conectar y configurar el acceso a un router mediante cable de consola.
- Configurar el acceso seguro al router (contraseñas de línea y de modo privilegiado).
- Activar y direccionar las interfaces del router (Fa0/0 y Fa0/1).
- Configurar los equipos finales (PCs) para lograr conectividad IP a través del router.
- Verificar la comunicación entre los dispositivos con `ping`.

> **Nota:** en esta práctica no se configuraron VLANs; el switch trabaja con la VLAN 1 por defecto. Es un punto pendiente para un laboratorio futuro.

## 🖧 Topología

![Topología de red](./images/topologia.jpg)

| Dispositivo | Tipo | Interfaz conectada a |
|---|---|---|
| PC4 | Equipo final | Router3 (Fa0/0) |
| Router3 | Router 2811 | PC4 (Fa0/0) y Switch3 (Fa0/1) |
| Switch3 | Switch 2960-24TT | Router3 y PC3 |
| PC3 | Equipo final | Switch3 |

## 🌐 Direccionamiento IP

| Segmento | Red | Dispositivo | IP | Máscara |
|---|---|---|---|---|
| Fa0/0 (Router–PC4) | 192.168.1.0/24 | Router3 (Fa0/0) | 192.168.1.1 | 255.255.255.0 |
| Fa0/0 (Router–PC4) | 192.168.1.0/24 | PC4 | 192.168.1.2 | 255.255.255.0 |
| Fa0/1 (Router–Switch–PC3) | 192.168.2.0/24 | Router3 (Fa0/1) | 192.168.2.1 | 255.255.255.0 |
| Fa0/1 (Router–Switch–PC3) | 192.168.2.0/24 | Switch3 (VLAN 1) | 192.168.2.2 | 255.255.255.0 |
| Fa0/1 (Router–Switch–PC3) | 192.168.2.0/24 | PC3 | 192.168.2.3 | 255.255.255.0 |

## ⚙️ Configuración paso a paso

### 1. Acceso al router por consola

Se conecta el cable de consola desde el PC (PC4) al puerto **Console** del Router3, y se abre una sesión de terminal desde el PC.

### 2. Acceso a los modos de configuración

```bash
Router> enable
Router# configure terminal
```

- `enable`: pasa del modo usuario al **modo privilegiado**, donde se puede ver toda la información del equipo.
- `configure terminal`: entra al **modo de configuración global**, desde donde se modifica la configuración del dispositivo.

### 3. Configuración básica y seguridad de acceso

```bash
Router3(config)# hostname Router3
Router3(config)# line console 0
Router3(config-line)# password cisco
Router3(config-line)# login
Router3(config-line)# exit
Router3(config)# enable secret cisco
```

- `hostname`: identifica el equipo con un nombre propio.
- `line console 0`: entra a la configuración de la línea física de consola.
- `password` + `login`: define y activa la solicitud de contraseña para el acceso por consola.
- `enable secret`: define, de forma encriptada, la contraseña para entrar al modo privilegiado.

### 4. Configuración de las interfaces del router

```bash
Router3(config)# interface fastEthernet 0/0
Router3(config-if)# ip address 192.168.1.1 255.255.255.0
Router3(config-if)# no shutdown
Router3(config-if)# exit

Router3(config)# interface fastEthernet 0/1
Router3(config-if)# ip address 192.168.2.1 255.255.255.0
Router3(config-if)# no shutdown
Router3(config-if)# exit
```

- Cada interfaz recibe una IP que actúa como **gateway** de su red.
- `no shutdown` activa la interfaz (por defecto vienen apagadas).

### 5. Configuración del switch (gestión, VLAN 1)

```bash
Switch3(config)# interface vlan 1
Switch3(config-if)# ip address 192.168.2.2 255.255.255.0
Switch3(config-if)# no shutdown
Switch3(config-if)# exit
Switch3(config)# ip default-gateway 192.168.2.1
```

- El switch no necesita IP para reenviar tráfico (opera en capa 2), pero se le asigna una para poder administrarlo (ping, Telnet/SSH).

### 6. Configuración de los PCs

En **PC4**:
- IP: `192.168.1.2` / Máscara: `255.255.255.0` / Gateway: `192.168.1.1`

En **PC3**:
- IP: `192.168.2.3` / Máscara: `255.255.255.0` / Gateway: `192.168.2.1`

## ✅ Verificación

Comandos de verificación en el router:

```bash
Router3# show ip interface brief
```

Prueba de conectividad desde los PCs (símbolo del sistema):

```bash
C:\> ping 192.168.2.3    ! desde PC4 hacia PC3
C:\> ping 192.168.1.2    ! desde PC3 hacia PC4
```

**Resultado:** el ping fue exitoso entre ambos extremos de la red, confirmando que el router está enrutando correctamente el tráfico entre las dos subredes.

## 📝 Conclusiones

- Un router separa/enruta el tráfico entre redes distintas; sin `no shutdown` las interfaces permanecen inactivas por defecto.
- El switch puede funcionar sin IP (capa 2), pero una IP de gestión permite administrarlo remotamente.
- Cada equipo final necesita coincidir su máscara de subred con la del router y apuntar su *default gateway* a la interfaz correspondiente del router para tener conectividad fuera de su propia red.
- Pendiente para próximas prácticas: segmentar el switch con **VLANs** y explorar el enrutamiento entre ellas (Router-on-a-Stick).

## 📎 Recursos

![Guía de la actividad](./images/guia-original.jpg)
