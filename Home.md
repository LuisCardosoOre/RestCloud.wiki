Welcome to the RestCloud wiki!

Restful de Cloud Message para android

Este proyecto fue desarrollado para entender como funciona el cloud message de google.

El proyecto es un servio Rest que se usa para registrar el gcm que el dispositivo android manda y también es un servlet donde se envía las notificaciones al dispositivo por su gcm ya registrado previamente.

Este proyecto hace uso de un BD en MYSQL:

CREATE TABLE `dispositivo` (
  `iddispositivo` int(11) NOT NULL AUTO_INCREMENT ,
  `usuario` varchar(255) DEFAULT NULL,
  `codigo_gcm` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`iddispositivo`)
);