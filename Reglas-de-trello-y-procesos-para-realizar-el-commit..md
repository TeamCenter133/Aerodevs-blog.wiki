# Bienvenidos coders.
## **Trello**
### Listas existentes en trello

* **Info:** Notas sobre el blog, links, colores de etiquetas y usos.
* **Next Up:** Ideas de proximas tareas que seran realizas a un futuro.
* **To do - Current:** Tareas pendientes por realizar.
* **Doing:** Tareas que estan en proceso.
* **Ready to test:** Tareas realizadas y subidas a QA **(Branch)** para luego probarse e ir a **Done**.
* **Done:** Listo para subir a producción **(Branch)**.
### Reglas
* Se debe mencionar al desarrollador en la tarea.
* Solo la persona encargada puede pasar de **Ready to test** a **Done**.
* Las dudas seran resueltas dentro de la misma tarea de trello.
* Se debe especificar muy bien la tarea de trello antes de ser iniciada.
* Solo desarrollador encargado de la tarea tiene el derecho de mover de **Doing** a **Ready to test**.
***
## Git

### Pasos a seguir

1. Cuando se te asigne la tarea del proyecto crea una rama a partir de la rama Produccion
2. Luego de que termines tu tarea en ese branch, haz un merge a QA y procede a mover la tarea de trello a **Ready to test**.
3. Luego de que sea probada y haya pasado la prueba hacer un merge a la rama **produccion** y esperemos que se haga despliegue.


### Reglas

1. Evitar underscore en tu branch.
2. Evitar minusculas en tu branch.
3. Evitar hacer Merge a produccion sin haber pasado por test.
4. Colocar al principio del nombre del branch que tarea es: Si es corregir error seria **fix**, algo nuevo: **feature**.

### Ejemplo de nombre de branch:
* Feature-design-mobile: **CORRECTO**
* FEATURE_design_MObiLE: **INCORRECTO**


### No todo se tiene que seguir bajo el pie de la letra...
Sin embargo, si queremos ser buenos programadores y tener buenas practicas hay tareas que seguir para llevar un mejor orden de las cosas.

Cualquier otra regla o mejora pueden agregarla, alguna duda escriben al grupo de discord.

