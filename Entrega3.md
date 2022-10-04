## DIAGRAMA DE MODELO DE DATOS

* Django:

![image](https://user-images.githubusercontent.com/65318250/188783302-99b83607-26a8-4024-9603-ef91ec3b51f2.png)

* EnglishWebApp:

![image](https://user-images.githubusercontent.com/65318250/188783514-c8f2f626-55cc-403e-bc4c-cb98887a6892.png)

### Aclaración:

Lo dejamos en dos partes primero porque no entraba el recorte de la imagen, si lo haciamos en uno, se veia mal. Por otro lado, las cosas de nuestro modelo, es decir, de la EnglishWebApp, estaban "desconectadas" de lo que es el modelado de las cosas que nos provee django. Cabe aclarar que el modelo es uno solo por mas que lo hayamos separado.

## DIAGRAMA FLUJO DE ESTADOS DE USUARIO

![imagen](https://user-images.githubusercontent.com/65318250/193725874-e8a7b4e5-c446-4194-8272-dc45f12e72cd.png)

## DIAGRAMA FLUJO DE ESTADOS DE EJERCICIOS A CREAR

![imagen](https://user-images.githubusercontent.com/65318250/193726729-a8495738-f751-45bf-ae6f-3cd5c9e0afb3.png)


## DIAGRAMA FLUJO DE PAGINAS

![imagen](https://user-images.githubusercontent.com/65318250/193728951-bd0c8db0-9ebf-4ff1-a64e-24a809223077.png)


### Explicación:

Sin estar logueados, los usuarios comunes pueden ver previsualizaciones de los profesores que participan en la pagina. Para poder hablar o saber mas de ellos, deben loguearse.
Al estar logueado tocando en activities, podemos ir a las opciones que se ven en la imagen. Por el momento las unicas pestañas con funcionalidad son las de "Writing" (Posee ejercicios precargados de Gramatica y Vocabulario) y las de "Create Excercises" que solo la ven los usuarios profesores pertenecientes al staff, incorporados por los admin, los usuarios comunes no pueden crear ejercicios, solo verlos y resolverlos (Al crear un ejercicio nos lleva al homelogin), Create excercise permite la carga de archivos media.
