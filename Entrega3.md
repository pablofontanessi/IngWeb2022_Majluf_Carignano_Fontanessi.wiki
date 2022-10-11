## DIAGRAMA DE MODELO DE DATOS

* Django:

![image](https://user-images.githubusercontent.com/65318250/188783302-99b83607-26a8-4024-9603-ef91ec3b51f2.png)

* EnglishWebApp:

![image](https://user-images.githubusercontent.com/65318250/188783514-c8f2f626-55cc-403e-bc4c-cb98887a6892.png)

### Aclaración:

Lo dejamos en dos partes primero porque no entraba el recorte de la imagen, si lo haciamos en uno, se veia mal. Por otro lado, las cosas de nuestro modelo, es decir, de la EnglishWebApp, estaban "desconectadas" de lo que es el modelado de las cosas que nos provee django. Cabe aclarar que el modelo es uno solo por mas que lo hayamos separado.

## DIAGRAMA FLUJO DE ESTADOS DE USUARIO

![imagen](https://user-images.githubusercontent.com/65318250/193725874-e8a7b4e5-c446-4194-8272-dc45f12e72cd.png)

## DIAGRAMA FLUJO DE ESTADOS DE EJERCICIOS A CREAR (Contenido del sitio)

![imagen](https://user-images.githubusercontent.com/65318250/194981535-46a98a5c-0d19-421e-8658-79683132f796.png)


## DIAGRAMA FLUJO DE PAGINAS PARA USUARIOS NO PROFESORES

![imagen](https://user-images.githubusercontent.com/65318250/194981193-49c13b2c-9788-46a4-b246-d1e1e4213c73.png)

## DIAGRAMA FLUJO DE PAGINAS PARA USUARIOS PROFESORES - CREACION EJERCICIOS

![imagen](https://user-images.githubusercontent.com/65318250/194981005-c69a3b70-704b-40f4-8c8d-a6b6fbb395b4.png)



### Explicación:

Sin estar logueados, los usuarios comunes pueden ver previsualizaciones de los profesores que participan en la pagina. Para poder hablar o saber mas de ellos, deben loguearse.

Al estar logueado tocando en activities, podemos ir a las opciones que se ven en la imagen. Falta un apartado "Create Excercises" que solo la ven los usuarios profesores pertenecientes al staff, incorporados por los admin, los usuarios comunes no pueden crear ejercicios, solo verlos y resolverlos (Al crear un ejercicio nos lleva al homelogin). Create excercise permite la carga de archivos media.

El usuario profesor puede ver todas las opciones de activities, solamente que incluye al final la creacion de ejercicios por categoria o multiple opcion como adicional.

