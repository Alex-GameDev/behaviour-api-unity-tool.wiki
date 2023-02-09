# Guía de uso

## Uso básico

Es posible usar la API en cualquier script de Unity, pero para poder usar todas las funciones de la herramienta de Unity se deben seguir una serie de pasos.

- Para crear un sistema de comportamiento por código, el script debe heredar de la clase `CodeBehaviourRunner` y sobreescribir el método `CreateGraph`, devolviendo el grafo principal.
- Para crear un sistema de comportamiento con el editor, el script debe heredar de la clase `VisualBehaviourRunner`.

> Los scripts no deben implementar los métodos `Awake`, `Start` y `Update` directamente, ya que están implementados en la clase base. En su lugar, deben sobrescribirse los métodos protegidos `OnAwake`, `OnStart` y `OnUpdate`, incluyendo siempre la llamada al método base.

## Editar sistemas de comportamiento 

Hay dos formas de crear sistemas de comportamiento y editarlos:

