La subscripción es uno de los pilares de La Tribu. Un usuario a no ser que disponga de una subscripción podrá acceder solamente a un número limitado de elementos dentro de tu gimnasio.

Hay dos fases a la hora de manejar subscripciones dentro de La Tribu:

- Definir los planes de subscripción dentro de tu instalación. [¿Cómo creo un plan de subscripción?](Definir-Productos#cómo-creo-un-plan-de-subscripción)
- Vender los planes de subscripción a los usuarios.

# Estados de una subscripción
Una subscripción puede tener los siguientes estados:

- **Activa**: La subscripción está activa y el usuario puede acceder a las actividades en las que esté vinculada su membresía.
- **Pendiente de pago**: La subscripción está pendiente de pago. El usuario podrá acceder hasta el día 10 del inicio de la subscripción.
- **Finalizada**: La subscripción ha terminado.
- **Cancelada**: La subscripción ha sido cancelada.
- **Futura**: La subscripción está programada para comenzar en una fecha futura.

# Renovación automática - Subscripción futura a una subscripción

Es importante conocer lo que es una subscripción futura a una subscripción y cómo funciona el sistema de renovación automática. Esta representa un vínculo entre dos subscripciones.

        Decimos que una subscripción se renueva automáticamente cuando 
        tiene una subscripción futura vinculada a ella

Es decir, cuando una subscripción finaliza, esta se renueva automáticamente si tiene una subscripción futura vinculada a ella.
En el momento en que se renueva, TAMBIÉN, se crea una nueva subscripción futura.

# ¿Cómo creo una subscripción a un usuario?

1. Para poder crearle una subscripción a un usuario primero accederemos a una instalación. ([¿Cómo accedo a las instalaciones?](Instalaciones#cómo-accedo-a-las-instalaciones))
2. Una vez dentro, accederemos al apartado de usuarios.
3. Seleccionaremos el usuario al que queremos crearle una subscripción.
![Entrar en el apartado de usuarios y seleccionar usuario](https://github.com/alejomaf/latribu/wiki/subscriptions/assets/enter_to_facility_users_and_click_on_user.png)
4. Dentro del perfil del usuario veremos un apartado llamado **Subscripciones activas** y debajo un botón que pone **Crear nueva subscripción**. Pulsaremos en dicho botón. 
![Crear nueva subscripción](https://github.com/alejomaf/latribu/wiki/subscriptions/assets/click_on_create_new_subscription_button.png)

## Proceso para crear una subscripción

1. Accederemos al formulario para crear una nueva subscripción. En la parte superior se seleccionará automáticamente la primera subscripción configurada en la instalación. Si no se ha configurado ninguna subscripción, no se podrá crear ninguna subscripción ([¿Cómo creo un plan de subscripción?](Definir-Productos#cómo-creo-un-plan-de-subscripción)).

2. Se seleccionará automáticamente, además, la fecha de inicio actual y se calculará (en base a la duración de la subscripción seleccionada) la fecha de fin de la subscripción.

3. Hay que seleccionar el método de pago que se utilizará para la subscripción.

4. Además, hay que seleccionar si la renovación es automática, es decir, si se creará una subscripción futura a la subscripción que estamos creando. [Renovación automática - Subscripción futura a una subscripción](#renovación-automática---subscripción-futura-a-una-subscripción)
   - En dicho caso, habrá que seleccionar el método de pago que se utilizará para la subscripción futura.

5. Se establecerá el precio de la subscripción, descuento en caso de ser necesario y se marcará la casilla de repetir descuento si se desea que el descuento se aplique en las siguientes renovaciones.

6. Por último se marcará el estado del pedido y en caso de querer enviar una factura al cliente, se marcará la casilla de "Notificar por correo electrónico".

# ¿Cómo renovar o cancelar una subscripción?

## Renovar o cancelar una subscripción desde la vista de usuario

1. Seguiremos los pasos de [¿Cómo creo una subscripción a un usuario?](#cómo-creo-una-subscripción-a-un-usuario) hasta llegar al apartado de **Subscripciones activas**.
2. En ese recuadro, en el caso de que un usuario tenga subscripciones activas aparecerán dos botones:

- **Dar de baja todas las subscripciones**. Este botón cancelará todas las subscripciones activas del usuario y sus subscripciones futuras. ([¿Qué es una subscripción futura a una subscripción?](#renovación-automática---subscripción-futura-a-una-subscripción))
- **Renovar todas las subscripciones**. Este botón renovará todas las subscripciones activas del usuario y creará una nueva subscripción futura a cada una de ellas, en el caso de que tenga una subscripción futura vinculada a ella.

![Renovar o cancelar todas las subscripciones de un usuario](https://github.com/alejomaf/latribu/wiki/subscriptions/assets/renew_or_cancel_user_subscriptions.png)

## Renovar una subscripción domiciliada

1. Para iniciar el proceso de renovación de una subscripción domiciliada nos dirigiremos a la vista de instalación y pulsaremos en la barra lateral izquierda donde pone: **Subscripciones**.
2. En la parte superior izquierda veremos un único botón con el símbolo de "Recargar". Pulsaremos en dicho botón.
3. Al pulsar sobre este botón veremos todas las subscripciones domiciliadas que están pendientes de pago. Pulsaremos en el recuadro izquierdo al lado de cada nombre para seleccionar las subscripciones que queremos renovar.
4. Pulsaremos en el botón con la flecha hacia la derecha para desplazar todas esas subscripciones al recuadro de la derecha.
5. **Importante**. Aquí podremos generar un Excel con todas las cuentas domiciliadas que hemos seleccionado. Para ello pulsaremos en el botón superior del recuadro donde se encuentran que pone "Generar excel de domiciliación".
6. Por último, pulsaremos en el botón de "Renovar subscripciones". 
7. Adicionalmente, podemos generar un excel global con todas las domiciliaciones renovadas este mes. Para ello pulsaremos abajo del todo donde pone "Generar excel mensual de domiciliación".

