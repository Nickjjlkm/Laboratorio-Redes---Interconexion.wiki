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



![ping_a_1111](https://github.com/user-attachments/assets/35c2f3a9-a224-4e42-8cbc-7b123eaa6227)
