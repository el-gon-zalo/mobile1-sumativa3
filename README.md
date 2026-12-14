LA TIENDITA - Sumativa 3


DESCRIPCIÓN

Aplicación Android que simula una tienda de productos para mascotas. El usuario
se registra, revisa el catálogo, agrega productos a su pedido y finaliza la
compra. 


TECNOLOGÍAS

- Kotlin y Android Studio
- Jetpack Compose y Material 3
- Navigation Compose
- ViewModel
- Corrutinas
- Intents (comunicación entre activities)
- Content Provider
- Broadcast Receiver


FUNCIONALIDADES

- Registro de cliente con validación de nombre, apellido, RUT, correo,
  teléfono y clave.
- Catálogo de productos con precio, categoría, stock y promociones.
- Pedido tipo carrito, con control de stock, límite de productos y cálculo
  del total con descuentos.
- Exportación de pedidos finalizados mediante un Content Provider de solo
  lectura, protegido por un permiso propio.
  URI: content://com.latiendita.provider/pedidos
  Permiso: com.latiendita.permission.LEER_PEDIDOS
- Alerta al conectarse a una red Wi-Fi, que simula la sincronización de
  pedidos (funciona mientras la app está activa).


ESTRUCTURA

app    Activities (MainActivity y RegistroActivity), Content Provider,
       Broadcast Receiver y manifiesto
data   Entidades y repositorios
ui     Pantallas, navegación y ViewModel
utils  Validaciones, manejo de excepciones y formatos


EJECUCIÓN

1. Clonar el repositorio.
2. Abrir el proyecto en Android Studio y esperar la sincronización de Gradle.
3. Ejecutar el módulo app en un emulador o dispositivo Android.
