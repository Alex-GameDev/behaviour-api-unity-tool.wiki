# Guía de uso

## Uso básico

Es posible usar la API en cualquier script de Unity, pero para poder usar todas las funciones de la herramienta de Unity se deben seguir una serie de pasos.

- Para **crear un sistema de comportamiento por código**, el script debe heredar de la clase `CodeBehaviourRunner` y sobreescribir el método `CreateGraph`, devolviendo el grafo principal.
- Para **crear un sistema de comportamiento con el editor**, el script debe heredar de la clase `VisualBehaviourRunner`.

> Los scripts no deben implementar los métodos `Awake`, `Start` y `Update` directamente, ya que están implementados en la clase base. En su lugar, deben sobrescribirse los métodos protegidos `OnAwake`, `OnStart` y `OnUpdate`, incluyendo siempre la llamada al método base.

## Editar sistemas de comportamiento 

Hay dos formas de crear y editar sistemas de comportamiento

- Asignarlo directamente a un script de tipo `VisualBehaviourRunner`, pulsando el botón "_Bind new System_" y después el botón "_Edit System_".
- Crear un nuevo asset haciendo click derecho en los archivos del proyecto y después *Create > Behaviour API > BehaviourSystem*. Después, seleccionar el asset y pulsar "_Edit System_".

### Interfaz del editor
![ventana](https://user-images.githubusercontent.com/61313542/218259077-bff8d095-6e4d-48fb-b6ed-01a456437a55.png)

> 1. Menú para seleccionar el grafo a editar.
> 2. Ruta del sistema actual.
> 3. Cambia el grafo principal al grafo seleccionado actualmente.
> 4. Crea un nuevo grafo del tipo seleccionado.
> 5. Borra todos los nodos del grafo.
> 6. Elimina el grafo actual.
> 7. Genera un script con el código del sistema actual.
> 8. Guarda la escena/asset actual con los cambios aplicados al sistema.
> 9. Inspector para editar las variables del nodo seleccionado.
> 10. Cambia el inspector de la derecha entre grafo, percepciones pull y percepciones push.
> 11. Inspector para editar las variables del grafo seleccionado.
> 12. Inspector para crear y editar percepciones pull.
> 13. Inspector para crear y editar percepciones push.

### Crear y editar nodos
El primer paso es pulsar el botón (+) en la barra de herramientas y seleccionar el tipo de grafo que queremos crear. Se añadirá un nuevo grafo de ese tipo al sistema.

Para añadir nodos al grafo, se debe hacer click derecho en el editor de grafos y seleccionar la opción "_Create Node_". Aparecerá una ventana que permite buscar entre los tipos de nodo disponibles en el grafo actual. También puede abrirse directamente pulsando la tecla espacio.

![image](https://user-images.githubusercontent.com/61313542/218162969-a3405254-252f-4d8e-a6e5-57c431a6c0c1.png)

Al hacer click sobre el nodo creado se abrirá el inspector de nodos de la izquierda, para editar las variables del nodo. También sirve para editar las acciones si las tiene.

![image](https://user-images.githubusercontent.com/61313542/218163719-5d52567b-4179-4360-953b-734e29395b6e.png)

### Conectar nodos

Los nodos creados pueden tener uno o varios “puertos” de entrada y de salida dependiendo de su tipo. Para crear una conexión entre dos nodos se debe hacer click sobre un puerto (de entrada, o de salida) y arrastrar hacia otro de tipo contrario. 

En una conexión el nodo con el puerto de salida es el nodo “padre” y el nodo con el puerto de entrada es el nodo “hijo”. Los puertos con el lado curvo hacia fuera son puertos de salida, y los que tienen el lado curvo hacia dentro del nodo son puertos de entrada.

![image](https://user-images.githubusercontent.com/61313542/218164806-d5b3619b-9734-4be6-a74b-59975d718f30.png)

> Importante: Los nodos solo pueden conectarse con otros nodos compatibles. Por ejemplo, un nodo de tipo “State” solo puede conectarse con nodos de tipo “Transition” y viceversa. Además si el nodo solo puede tener una conexión de entrada o salida y se crea una nueva, se borrará la anterior.

A la hora de crear los grafos, **el orden de los nodos hijos dependerá del orden en que se hayan creado las conexiones**, aunque en algunos casos se permite ordenarlos en función de su posición. Para ver el orden de las conexiones se puede hacer click sobre un nodo y seleccionar la opción “Debug node”, que mostrará un mensaje por consola con la información del nodo.

