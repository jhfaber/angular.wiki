Representa todo lo que pueda manipular el DOM, 

## Types of directives: 
- Components
- Structures (nglf, ngFor, ngSwithc)
- Attribute (ngClass, ngStyle)


## Comunicación dentro del componente
Para comunicarse dentro del componente deferenciamos entre dos partes:
- Lenguaje interno, en este caso es typescript, tiene como objeto manejar la logica de las operaciones
- Presentación, el html, css y javascript, tiene como objeto presentar la información, se conecta con el typescript por medio de variables, funciones. 

## Comunicación entre componentes. 
Para identificar si es padre o hijo tenemos lo siguiente: En el html del componente A por ejemplo, agregamos el componente B, en este sentido, el componente A es el padre del componente B.

- @Input y @Output son los elementos para enviar información entre componentes

- Padre a hijo, Pasar los valores con corchetes que son el atributo [persona]="John"

- Hijo a Padre (emision) ="metodo($event)"
- #zzz Es un apodo.


