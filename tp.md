

Víctima
192.168.1.53 
Router 
192.168.1.1
Atacante
192.168.1.34

En este tp se uso ettercap. El primer paso fue escanear los host de la red. El segundo paso
es seleccionar arp poisoning en la herramienta. El tercer paso es ver los host, seleccionar
como primer objetivo la ip de la víctima y como segundo objetivo la ip del router. El ultimo
paso fue usar arp -a en la víctima y atacante para comprobar el éxito del ataque y
finalmente utilizar wireshark como última comprobación ya que se pudo ver los paquetes
salientes de la víctima.

Víctima
<img width="755" height="638" alt="image" src="https://github.com/user-attachments/assets/be706b3e-9557-4d07-aca6-02f3ae602b75" />

Atacante
<img width="752" height="578" alt="image" src="https://github.com/user-attachments/assets/6109ec96-5de3-4e47-b2b1-820d445c2c91" />

Victima
<img width="758" height="549" alt="image" src="https://github.com/user-attachments/assets/8ede8601-d34c-4b07-84f1-d8b494ebf344" />

Atacante
<img width="655" height="176" alt="image" src="https://github.com/user-attachments/assets/c663cdd9-fee9-4020-b783-2e64a073ee22" />
<img width="1683" height="91" alt="image" src="https://github.com/user-attachments/assets/62573f11-2809-49b2-b7bf-8fda7778cfa7" />


Se puede ver un cambio en la MAC del router que fue cambiado por la MAC del atacante.
Podemos concluir que este ataque es efectivo para recolectar información luego de un
acceso a la red de la víctima, junto con wireshark podemos analizar los paquetes que salen
y quizás encontrar credenciales o información útil para otro tipo de ataque.
1) El objetivo de este ataque es asociar la dirección MAC del atacante como la
dirección ip del router o servidor para que este envíe paquetes hacia el atacante
2) Al hacer un monitoreo de red se puede ver en wireshark una ip duplicada dando
indicio del ataque
3) En entornos críticos este tipo de ataques pueden derivar en filtración de información
confidencial o robo de credenciales de usuario que podrían comprometer el sistema
4) El evitar protocolos inseguros como http, uso de vpn o incluso el monitoreo de la red
son medidas que pueden prevenir y detectar este tipo de ataques


