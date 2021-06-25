Maqueta para Workshop

Esta maqueta simula una infraestructura corporativa, la cual únicamente tendrá expuesto su servicio de HTTP hosteando la página: http://vulnuni.local/ 
El esquema que se plantea es el siguiente:
1)	El “Cliente”. Quien llevará acabó el ataque y posterior prueba de penetración 

2)	El Servidor Central. Es un equipo Ubuntu Server versión 20.04, el cual fungirá como nuestro Firewall; el servidor de Log Management, default Gateway para la red Itnet, así como nuestro proxy de navegación

3)	Servidor Web. Otro servidor Ubuntu Linux 20.04, el cual será la víctima


 
![](![workshop](https://user-images.githubusercontent.com/59263218/123467249-e7d19100-d5b5-11eb-9350-45b903181219.jpg))



Requerimientos Globales:

1)	El equipo de cómputo debe contar con al menos 16 GB de memoria RAM, ya que se levantarán tres máquinas virtuales simultáneamente
2)	Tener instalado Oracle VM VirtaulBox. Si no se tiene descargado, se puede obtener de la siguiente liga: https://www.virtualbox.org/wiki/Downloads. Se recomienda tener la versión más reciente instalada
Nota: Los .OVA que se tienen en este repositorio fueron creados y probados en la versión 6.1 de VB.
3)	Tener instalado un agente de SSH para realizar algún tipo de troubleshooting. Se recomienda PuTTy, el cual se puede descargar de la siguiente liga: https://www.putty.org/

Una vez instalado Oracle VM VirtualBox es necesario crear la red “itnet”. Para este paso se requiere ir a File  Preference  Network, hacer clic en el botón de agregar y posteriormente configurar la red con los siguientes parámetros:
 
![itnet](https://user-images.githubusercontent.com/59263218/123468240-20259f00-d5b7-11eb-95f2-25ccd32556cb.png)

Attacker client:

Para este ejercicio, se recomienda utilizar Kali Linux. El diestro se puede descargar de la siguiente liga:

https://www.kali.org/docs/introduction/download-official-kali-linux-images/

Si necesitas ayuda con la instalación de este diestro, te puedes apoyar de la siguiente liga:

https://www.kali.org/docs/virtualization/install-virtualbox-guest-vm/

Requerimientos:
 1)	Configurar la máquina con al menos 4 u 8 GB de RAM
 2)	Verificar que contenga los siguientes paquetes instalados:
          a.	Gobuster
          b.	Nmap
          c.	Netcat
          d.	BurpSuite
          e.	WPscan

Una vez instalado, el cliente, el único requerimiento será que la interfaz de red se conecte directamente a la red “Host-only Adapter”. VirtualBox asignará un direccionamiento 192.168.56.0/24.

![hostadapter](https://user-images.githubusercontent.com/59263218/123468404-55ca8800-d5b7-11eb-92c2-9f95bad40bbe.png)

Cyber Security Center server:

En el siguiente link encontraras el archivo .OVA, sólo despliega la máquina virtual en VirtualBox. Se recomienda que la máquina virtual tenga asignado por lo menos 4 GB de memoria RAM, así como asignado por lo menos un procesador. 

https://drive.google.com/file/d/1-whJ8dRBjBfCmALF4HmihgBBzpjE43fS/view?usp=sharing

La máquina por default tiene:

      1)	Tres interfaces de red:
              a.	Eth0, que servirá para conectarnos por SSH al equipo y poder administrarlo
              b.	ETh1, la interfaz que se conecta a la red itnet. La cual es nuestra DMZ y sirve para aislar nuestro servidor de “Internet”
              c.	ETh2, es la interfaz que da la cara a la red Host-only Adapter, nuestro Internet
              d.	Eth2:1, la interfaz por la cual estará en escucha nuestra página web

       2)	La configuración por default para la interfaz eth2:1 es 192.168.56.20, en caso de que tu VirtaulBox asigne otro direccionamiento a tu red 
                de Host-only Adapter, deberás de modificar la configuración de esta interfaz; así como, el archivo firewall.sh que está en 
                /home/centralserver, para que se pueda levantar el Firewall de manera correcta y puedas registrar los hits del Firewall en Splunk

Las credenciales para poder entran a este equipo son:

Usuario: centralserver
Password: c3ntr4ls3rv3r
Tiene habilitado sudo por si es necesario.

El acceso a Splunk es por la IP asignada a tu interfaz eth2 y por el puerto TCP 8000, en mi caso sería: http://192.168.56.10:8000/en-US/account/login?return_to=%2Fen-US%2F

Las credenciales por default para Splunk son:

User: centralserver
Password: c3ntr4ls3rv3r
Nota: La versión instalada de Splunk es de prueba por 60 días, la cual vence en agosto del 2021.


Target server:

Dentro del siguiente link encontraras el archivo .OVA, sólo despliega la máquina virtual en VirtaulBox. Se recomienda que el equipo por lo menos cuente con 2 GB de memoria RAM, así como asignado por lo menos un procesador.

https://drive.google.com/file/d/16iy40qP3iiFLue0ZkF-CtpvzODHehqJE/view?usp=sharing
  
Esta máquina por default está configurada para escuchar en la IP 10.10.10.10’24, default GW 10.10.10.1. Es necesario que al momento de su despliegue o previo a su encendido, la interfaz asignada este configurada en el segmento de red itnet.

![ineterface2](https://user-images.githubusercontent.com/59263218/123468463-6975ee80-d5b7-11eb-84ee-7a97477f8d63.png)

Si requieres hacer algún tipo de arreglo a la máquina, su credencial root es c3ntr4ls3rv3r.

Buena suerte configurando tu maqueta. ¡Nos vemos en la expo!

