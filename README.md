# Configuraci-n-OSPFv2-de-rea-nica-punto-a-punto
Guía técnica de OSPFv2 (Área 0) para enlaces P2P. Implementa precisión con máscaras $0.0.0.0$ , estabilidad vía Router IDs y seguridad con passive-interface en LANs. Optimiza recursos y garantiza la sincronización exacta de la LSDB.

Configuración OSPFv2 de Área Única Punto a PuntoEste proyecto documenta la configuración paso a paso de OSPFv2 (Open Shortest Path First versión 2) en una red de área única (Área 0). 
El objetivo es establecer adyacencias eficientes entre routers y garantizar que las redes LAN sean anunciadas de forma segura y optimizada.

🚀 Objetivos de la Configuración
Adyacencia Precisa: Uso de máscaras wildcard $0.0.0.0$ para activar OSPF en interfaces específicas.
Identidad Estable: Definición manual de Router IDs para evitar cambios inesperados en la topología.
Higiene de Red: Implementación de passive-interface en redes LAN y Loopbacks.
Propagación de Rutas: Configuración de rutas por defecto desde el router de borde.

🛠️ Conceptos Fundamentales Aplicados
1.El Método de Precisión ($0.0.0.0$)A diferencia de las máscaras de red tradicionales, el uso de la máscara de cuádruple cero obliga al router a buscar una coincidencia exacta con la 
dirección IP configurada en la interfaz física. Esto previene la activación accidental de OSPF en subredes no deseadas.
2. Interfaces PasivasLas interfaces que conectan con usuarios finales (LANs) o interfaces virtuales (Loopbacks) se configuran como pasivas. 
Esto permite:
Seguridad: Evita que usuarios malintencionados inyecten rutas falsas.
Eficiencia: Se deja de enviar paquetes Hello innecesarios, ahorrando ciclos de CPU y ancho de banda.
Anuncio Intacto: OSPF sigue incluyendo estas redes en sus actualizaciones (LSU) para que toda el área conozca los destinos.
3. Sincronización de la LSDBLa Link State Database (LSDB) es el "mapa" común que todos los routers de un área deben compartir de forma idéntica. 
Esta se construye mediante el intercambio de paquetes DBD, LSR y LSU una vez establecida la adyacencia inicial.

💻 Resumen de Comandos Clave
AcciónComandoMotivo TécnicoDefinir IDrouter-id 1.1.1.1
Proporciona estabilidad y jerarquía en la elección de DR/BDR.
Activar OSPFnetwork 10.1.1.1 0.0.0.0 area 0
Garantiza que OSPF solo corra en la interfaz con esa IP exacta.
Red Pasivapassive-interface g0/0/0
Detiene el tráfico de control hacia la LAN sin dejar de anunciar la red.
Ruta de Bordedefault-information originateComparte la salida a internet con el resto de los routers internos.

🔍 VerificaciónPara asegurar el correcto funcionamiento, se deben validar los siguientes estados:
Vecindad: show ip ospf neighbor (Verificar estados FULL).
Base de Datos: show ip ospf database (Sincronización de la LSDB).
Interfaces: show ip ospf interface (Confirmar interfaces pasivas y tipos de red).
