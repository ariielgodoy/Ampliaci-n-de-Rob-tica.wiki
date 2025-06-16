# Práctica 2: Implementación y simulación del modelo dinámico del robot.

## Lanzamiento del modelo dinámico.

### Vídeo 1

La simulación 1 tiene como parámetros:

uma_arm_dynamics:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.0

    l2: 0.6

    b1: 5.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]


https://github.com/user-attachments/assets/98cc39b4-6b8e-48f2-950c-239806db3db2

### Vídeo 2

La simulación 2 tiene como parámetros:

uma_arm_dynamics:

  ros__parameters:

    frequency: 1000.0

    m1: 15.0

    m2: 2.0

    l1: 1.0

    l2: 0.6

    b1: 5.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]

[VideoM1.webm](https://github.com/user-attachments/assets/0ae9aa55-ddaf-4a36-943c-ab27f0cb7196)


### Vídeo 3

La simulación 3 tiene como parámetros:

uma_arm_dynamics:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 10.0

    l1: 1.0

    l2: 0.6

    b1: 5.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]

[VideoM2.webm](https://github.com/user-attachments/assets/dc8a9c86-6c25-408e-9632-bc83bcc4a69e)


### Vídeo 4

La simulación 4 tiene como parámetros:

uma_arm_dynamics:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.0

    l2: 0.6

    b1: 15.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]

[VideoB1.webm](https://github.com/user-attachments/assets/e33772b5-0274-46a8-94e1-91f173e8347c)


### Vídeo 5

La simulación 5 tiene como parámetros:

uma_arm_dynamics:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.0

    l2: 0.6

    b1: 5.0

    b2: 15.0

    g: 9.81

    q0: [0.785398, -0.785398]

[VideoB2.webm](https://github.com/user-attachments/assets/9a0eb4c5-3695-4c45-a3be-997936197389)


### Vídeo 6

La simulación 6 tiene como parámetros:

uma_arm_dynamics:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.0

    l2: 0.6

    b1: 5.0

    b2: 5.0

    g: 3.81

    q0: [0.785398, -0.785398]

[VideoG.webm](https://github.com/user-attachments/assets/15f69449-6587-4d20-94e1-3883ac730076)


# Práctica 3: Control de Dinámicas Inversas

## Compensación de la gravedad, simulación.

[gravity_compensation.webm](https://github.com/user-attachments/assets/47fcdbc4-0689-4e5a-869a-c6d288874f2c)


## Linealización por control dinámico inverso, implementación y lanzamiento.

[TrayectoriaCubicaP3.webm](https://github.com/user-attachments/assets/7d3bc969-f01e-45cc-9ce1-2e8926969641)


## Experimentos

### gravity_compensation

#### Vídeo 1

En este vídeo no se modifican los valores

Los parámetros son:

gravity_compensation:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.0

    l2: 0.6

    b1: 5.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]

[gravity_compensation.webm](https://github.com/user-attachments/assets/2643d3e8-96d8-4e0c-9030-e8b5a2eec26a)


#### Vídeo 2

En este vídeo se ha modificado m1

Los parámetros son:

gravity_compensation:

  ros__parameters:

    frequency: 1000.0

    m1: 3.5

    m2: 2.0

    l1: 1.0

    l2: 0.6

    b1: 5.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]

[GravityM1.webm](https://github.com/user-attachments/assets/e9813fae-1af2-4b11-87b8-ce35e164fec6)


#### Vídeo 3

En este vídeo se ha modificado m2.
Los parámetros son:

gravity_compensation:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.5

    l1: 1.0

    l2: 0.6

    b1: 5.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]

[GravityM2.webm](https://github.com/user-attachments/assets/dc8c9abb-3bf9-48cb-80af-587be887b139)


#### Vídeo 4

En este vídeo se ha modificado l1

Los parámetros son:

gravity_compensation:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.2

    l2: 0.6

    b1: 5.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]

[GravityL1.webm](https://github.com/user-attachments/assets/8cf5f2ab-3fe0-4514-b58c-045e418b446a)


#### Vídeo 5

En este vídeo se ha modificado l2

Los parámetros son:

gravity_compensation:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.0

    l2: 0.8

    b1: 5.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]

[GravityL2.webm](https://github.com/user-attachments/assets/1457ae35-f480-4478-9ec1-a3d718058c1c)


### dynamics_cancellation

#### Vídeo 1

En este vídeo no se modifican los valores

Los parámetros son:

dynamics_cancellation:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.0

    l2: 0.6

    b1: 5.8

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]

[TrayectoriaCubicaP3.webm](https://github.com/user-attachments/assets/50ac9591-ca6c-41c6-a9c7-7f4624f76960)


#### Vídeo 2

En este vídeo se ha modificado m1

Los parámetros son:

dynamics_cancellation:

  ros__parameters:

    frequency: 1000.0

    m1: 3.5

    m2: 2.0

    l1: 1.0

    l2: 0.6

    b1: 5.0

    b2: 5.8

    g: 9.81

    q0: [0.785398, -0.785398]


[DynamicM1.webm](https://github.com/user-attachments/assets/a6459e50-a8b4-4d68-b5b9-0e09172cf536)


#### Vídeo 3

En este vídeo se ha modificado m2.
Los parámetros son:

dynamics_cancellation:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.5

    l1: 1.0

    l2: 0.6

    b1: 5.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]


[DynamicM2.webm](https://github.com/user-attachments/assets/b35d868c-70f7-4e5d-bbef-9bd308fb8b42)


#### Vídeo 4

En este vídeo se ha modificado l1

Los parámetros son:

dynamics_cancellation:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.2

    l2: 0.6

    b1: 5.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]

[DynamicL1.webm](https://github.com/user-attachments/assets/fd1df737-3a50-4f8c-bda8-06e338c21e76)


#### Vídeo 5

En este vídeo se ha modificado l2

Los parámetros son:

dynamics_cancellation:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.0

    l2: 0.8

    b1: 5.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]

[DynamicL2.webm](https://github.com/user-attachments/assets/f80a80ee-4c79-468b-a334-09b0e1c449d0)



#### Vídeo 6

En este vídeo se ha modificado b1

Los parámetros son:

dynamics_cancellation:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.0

    l2: 0.6

    b1: 5.7

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]


[DynamicB1.webm](https://github.com/user-attachments/assets/db5655c4-a263-4c03-be88-ccb7950b089a)


#### Vídeo 7

En este vídeo se ha modificado b2

Los parámetros son:

dynamics_cancellation:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.0

    l2: 0.6

    b1: 5.0

    b2: 5.7

    g: 9.81

    q0: [0.785398, -0.785398]

[DynamicB2.webm](https://github.com/user-attachments/assets/d5c693ce-76a8-41f7-91e2-a87976c954e8)


### Fuerzas externas

[FuerzasExternasP3.webm](https://github.com/user-attachments/assets/25ca5a77-7e41-4562-9ee8-d7e97681d3f7)



# Práctica 4. Control de Impedancia.

## Aplicación de fuerzas virtuales al robot.

### Efecto del cambio de los parámetros

#### Vídeo 1.

No se ha modificado el fichero.

impedance_controller:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.0

    l2: 0.6

    b1: 5.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]

    M: [1.0, 0.0, 0.0, 1.0]

    B: [100.0, 0.0, 0.0, 100.0]

    K: [250.0, 0.0, 0.0, 250.0]

[video1_efectoCambioParametro_Practica4.webm](https://github.com/user-attachments/assets/f930883d-d7d2-4cd7-9af5-65cdaf42ff58)

#### Vídeo 2.

Se ha modificado la matriz M.

impedance_controller:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.0

    l2: 0.6

    b1: 5.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]

    M: [5.0, 0.0, 0.0, 5.0]

    B: [100.0, 0.0, 0.0, 100.0]

    K: [250.0, 0.0, 0.0, 250.0]

[video2_efectoCambioParametroM_Practica4.webm](https://github.com/user-attachments/assets/2c05ad1e-adef-4905-b658-2d2e78e1f51f)

#### Vídeo 3.

Se ha modificado la matriz B.

impedance_controller:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.0

    l2: 0.6

    b1: 5.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]

    M: [1.0, 0.0, 0.0, 1.0]

    B: [500.0, 0.0, 0.0, 500.0]

    K: [250.0, 0.0, 0.0, 250.0]

[video3efectoCambioParametroB.webm](https://github.com/user-attachments/assets/ddc1c36e-d876-407d-9171-3c10f793a78e)

#### Vídeo 4.

Se ha modificado la matriz K

impedance_controller:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.0

    l2: 0.6

    b1: 5.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]

    M: [1.0, 0.0, 0.0, 1.0]

    B: [100.0, 0.0, 0.0, 100.0]

    K: [1250.0, 0.0, 0.0, 1250.0]

[video4efectoCambioParametroPractica4.webm](https://github.com/user-attachments/assets/e495cb74-aede-4f90-9d05-5027fd217dd4)

### Visualización cambio de impedancias en ejes X e Y

#### Vídeo 1.

Alta impedancia en X e Y

impedance_controller:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.0

    l2: 0.6

    b1: 5.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]

    M: [2.0, 0.0, 0.0, 2.0]

    B: [100.0, 0.0, 0.0, 100.0]

    K: [300.0, 0.0, 0.0, 300.0]

[video1HIXeY.webm](https://github.com/user-attachments/assets/0fa3fdf9-815d-422b-bb73-420444367ec1)

#### Vídeo 2.

Baja impedancia en X e Y

impedance_controller:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.0

    l2: 0.6

    b1: 5.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]

    M: [0.2, 0.0, 0.0, 0.2]

    B: [10.0, 0.0, 0.0, 10.0]

    K: [20.0, 0.0, 0.0, 20.0]

[video2LIXeY.webm](https://github.com/user-attachments/assets/7e97500e-9c48-4790-8a4e-5245eea92e6b)


#### Vídeo 3.

Alta impedancia en Y y baja impedancia en el eje X

impedance_controller:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.0

    l2: 0.6

    b1: 5.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]

    M: [0.2, 0.0, 0.0, 2.0]

    B: [10.0, 0.0, 0.0, 100.0]

    K: [30.0, 0.0, 0.0, 300.0]

[video3HIYLIX.webm](https://github.com/user-attachments/assets/1a668dee-9da0-4487-8a84-00114c6aeb03)


#### Vídeo 4.

Alta impedancia en X y baja impedancia en Y

impedance_controller:

  ros__parameters:

    frequency: 1000.0

    m1: 3.0

    m2: 2.0

    l1: 1.0

    l2: 0.6

    b1: 5.0

    b2: 5.0

    g: 9.81

    q0: [0.785398, -0.785398]

    M: [2.0, 0.0, 0.0, 0.2]

    B: [100.0, 0.0, 0.0, 10.0]

    K: [300.0, 0.0, 0.0, 30.0]

[video4LIYHIX.webm](https://github.com/user-attachments/assets/f9cb07a8-079d-4c6b-a117-482c59ad5d04)


## Cambio en el punto de equilibrio

### Vídeo 1

x=1.3071,y=0.701

https://github.com/user-attachments/assets/a8fda1e6-c8e2-4300-8e55-060633494476


### Vídeo 2

x=1.6,y=1.402

https://github.com/user-attachments/assets/512bb7c1-c653-4aa1-a66f-44a07afd87d1


### Vídeo 3

x=-1.3071,y=-0.701


https://github.com/user-attachments/assets/80a09a58-d6e5-4824-9ee9-7f70e62e425f

