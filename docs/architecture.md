## Modelo y presentación

orders.py define un pedido inmutable con número y estado, una muestra en memoria y una función que determina si está pendiente. Otra función genera una tabla HTML en español, escapa el número del pedido y muestra un mensaje para la lista vacía.

`orders.py`, `test_orders.py`
## Servicio y ejecución

Un servidor HTTP de la biblioteca estándar sirve la muestra renderizada en la ruta raíz y responde con 404 a otras rutas. [README.md](README.md) documenta cómo iniciar la aplicación y ejecutar las pruebas.

`orders.py`, `README.md`
## Guía independiente de etiquetas

La [guía de etiquetas](docs/etiquetas-pedidos.md) establece una clasificación documental independiente de las etiquetas de la lista. En particular, asigna «Pendiente» a Recibido, mientras que la lista muestra «Recibido» y una columna separada de pendiente.

`docs/etiquetas-pedidos.md`, `orders.py`

Diferencia en la etiqueta visible de los pedidos cancelados
orders.py muestra «Cancelado»; test_orders.py comprueba esa etiqueta.
