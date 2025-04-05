# Formato de los commits
Los commits que se usarán en este proyecto intentarán seguir el formato establecido en https://www.conventionalcommits.org/en/v1.0.0/ y en Angular https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines. 

## Formato general de los commit

```
type:[optional scope]: description
[optional body]
[optional footer(s)]
```
---
A continuación se explican con más detalle los elementos.

## Tipos 
Debe de ser uno de los siguientes:
* **feat**: una nueva _feature_.
* **fix**: arreglo de algún error en código existente
* **docs**: relativo a documentación
* **refactor**: refactorización de código
* **update**: actualización de código y versiones existentes

## Scope
El lugar donde se realiza el cambio (paquete, archivo, etc)

## Description
Breve resumen de qué trata el commit

## Body
Resumen más en detalle de lo realizado que se está commiteando.

## Footer
Son notas importantes sobre las que el lector debería conocer. Si se usa **BREAKING CHANGE**, significa que son cambios mayores al funcionamiento o estructura, y se debe indicar qué hacen o en caso de que se necesiten datos nuevos para realizar algo que antes se podía hacer.