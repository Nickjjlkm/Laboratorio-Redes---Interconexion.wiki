Desarrollo de la Solución: Elementos de Red, el sistema se basa en un modelo Cliente-Servidor, donde los dispositivos finales solicitan recursos a un nodo centralizado [4].
<img width="673" height="355" alt="Screenshot 2026-02-21 010529" src="https://github.com/user-attachments/assets/9212ecb4-4813-4b80-943c-b9cf82284b17" />


-Dispositivos:
End devices: Clientes(Laptop, Smartphone,PC) que consumen servicios.

Wireless Router: Punto de acceso y gestión de IPs locales via DHCP. [5]
![configuracion_router](https://github.com/user-attachments/assets/4658bc8f-b48e-4290-aebc-a0c9b048472d)

Cloud (Internet): Simulación de infraestructura de transporte global.


Server (Disney): Host con IP estática 1.1.1.1 que provee servicios DNS y Web.[6]
![configuracion_servidores](https://github.com/user-attachments/assets/05689e72-892b-407d-8c86-74cd68af2a43)
Protocolos y Servicios
-DNS: Traduce la URL disneyplus.com a la IP 1.1.1.1. [6]
-HTTP: Entrega el contenido web solicitado por los navegadores de los clientes.[6]
-DHCP: Asigna dinámicamente las IPs 192.168.0.x a los dispositivos domésticos.[5]

Para poder desarrollar la solución se opto por usar el elemento Cloud-TP, que es el elemento de Cisco Packet Tracer para simular el internet. Esta nube esta conectada tanto al servidor en donde se almacena www.disneyplus.com, y el que se conecta el Cable Modem para darle internet a la casa de Pepito.
Aunque ya con esto todos los dispositivos reciben su respectiva dirección ip mediante DHCP. No pueden acceder al servidor. Para poder que los dispositivos se conecten al servidor, es necesario configurar el "wireless router" y el servidor para que pueda haber conexión. En el servidor, en vez que se creara una dirección IP mediante DHCP, se definió una estática, que es "1.1.1.1". Para el router en la casa, se definió de dirección IP estática "1.1.1.2".
Para que ya pueda haber comunicación entre el servidor y el router, y para que los dispositivos ya puedan acceder a www.disneyplus.com, se tiene que configurar tambien el Default Gateway. El Default Gateway sirve como la "salida" de la información para un dispositivo, entonces se configura que el Default Gateway del servidor sea el mismo que el del router, y viceversa. Con esto el router y el servidor ya tienen comunicación entre el internet.
Lo ultimo que falta para ya poder acceder a www.disneyplus.com es hacer una pequeña configuración en la nube Cloud-TP. Es requerido agregar en conexiones (en configuración, no lógica o fisicamente) que se conecta entre el cable coaxial y el de Ethernet hacia el servidor. Con este cambio, ya se puede acceder a www.disneyplus.com en cualquiera de los dispositivos, esto puede ser mediante una conexión Ethernet como sucede en el PC, o una conexión inalámbrica Wi-Fi como funciona en el celular y en la laptop.

![ping_a_1111](https://github.com/user-attachments/assets/35c2f3a9-a224-4e42-8cbc-7b123eaa6227)
