# Bingo de fiestas

Bingo de 90 bolas para jugar en grupo desde el móvil, hasta 20 jugadores. Un móvil lleva el bombo y los demás entran con su enlace o código.

Es una web estática instalable (PWA), sin compilación. Para publicarla: Settings, Pages, rama `main`, carpeta raíz.

El directo usa tres servidores MQTT públicos (EMQX, HiveMQ y Eclipse), sin cuenta. Por ellos pasan los nombres y las bolas, así que conviene usar solo nombres de pila o motes. Si no hay conexión, se puede seguir jugando con las bolas cantadas en voz alta.
