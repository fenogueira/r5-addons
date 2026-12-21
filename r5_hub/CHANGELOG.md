# Changelog

## 0.5.4

- La imagen pasa a Node 24 (`node:24-alpine`, fijada por digest), el mismo con el que se prueba.
- Home Assistant vigila el add-on: si deja de responder, el Supervisor lo reinicia solo.

## 0.5.3

- El ciclo del add-on pasa de cada 60 s a cada 180 s (3 minutos), para bajar las invocaciones que cada casa le genera a R5. Aplica a todo el ciclo: vaciar la cola, el latido, el snapshot del modo local y el inventario.
- Consecuencia sobre el snapshot del modo local: un cambio de permisos o de claves tarda hasta 3 minutos en llegar a la raspy (antes, hasta 1). Los eventos guardados durante un corte también pueden tardar hasta 3 minutos en reenviarse una vez que vuelve internet.
- La detección de casa caída no cambia: el umbral sigue en 20 minutos, así que hacen falta 6 latidos perdidos seguidos (18 minutos) o más para darla por caída. Los add-ons 0.5.2 o anteriores siguen funcionando a 60 s.

## 0.5.2

- El latido suma la versión de HA OS (de `/os/info` del Supervisor) y la del Supervisor, para que R5 detecte componentes desactualizados.
- El latido informa la edad, en segundos, del evento pendiente más viejo de la cola (`cola.edad_s`).
- El latido informa cuándo arrancó el proceso del Hub (`arranque_hub`), para distinguir un reinicio del Hub de uno del host.

## 0.5.1

- Corrige el cierre de las conexiones del modo local con pases de 30 días: el vencimiento se programa por tramos, porque Node convierte una espera mayor que unos 24,8 días en 1 ms y cortaba la conexión apenas se abría.

## 0.5.0

- Vinculación con un código de un solo uso: sin token, el add-on pide un código, lo muestra en su Registro y un superadmin lo reclama en el backoffice eligiendo la casa.
- El token que entrega la vinculación queda guardado en `/data/token-addon` (permiso 0600). El token pegado en la configuración sigue mandando si está completo.
- Ante un token rechazado (401) el add-on no se vuelve a vincular solo: hay que pegar un token o reinstalar R5 Hub.

Las versiones anteriores (0.1.0 a 0.4.0: latido, cola de eventos durante un corte, IP de LAN en el latido y modo local) están en el historial de git de `addons/r5-hub/`.
