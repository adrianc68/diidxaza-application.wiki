**Auditoría:**
Antes de hacer un merge de un pull request hacia la rama release es necesario que cada integrante del equipo revise el código para verificar que los cambios agregados no tengan errores que impidan al código compilar. Además de revisar el código para que no cuente con malas prácticas.
Para realizar un pull request a la rama master es necesario llegar a un consenso con todos los integrantes del equipo y en la descripción del pull request colocar porque se decide fusionar a la master y que funcionalidades se crearon

**Control, rastreo, políticas:**
* Control: El nombre del repositorio debe ser significativo al proyecto realizado, además que el repositorio contará con una rama main y una rama release que a partir de un determinado tiempo (ver auditoria) todos los integrantes del equipo tendrán que juntar todas sus ramas para actualizar la rama principal.

* Rastreo: Cada vez que un integrante del equipo termine de realizar o agregar cambios planeados en su avance y de ejecutar el código este debe de crear un commit para guardar los cambios con una descripción y títulos claros que distingan cuáles son los motivos de dichos cambios.

* Políticas: Todos los integrantes deben de revisar y validar los nuevos cambios que se guardaran en la rama release, los días en que se guardaran o juntaran los cambios de la rama release a la master debe estar previamente planificado y acordado por todos los integrantes. Finalmente, antes de actualizar la master no debe existir ningún conflicto con ninguna otra rama.
 
**Control de cambios, construcción y acceso:**
* Control de cambios: Se debe hacer una nueva rama cada vez que se necesite integrar un nuevo cambio, se trabajará en esta rama y cuando esté finalizada se hará un commit y un pull request. Dicho pull request debe ser revisado por los demás integrantes del proyecto. Una vez que fue revisado por todos, una persona diferente a la que hizo el cambio deberá aceptar el pull request. Cuando se verifique que el cambio está integrado correctamente en la rama release, la rama debe ser borrada.

[Diagrama de flujo de liberación de código](https://drive.google.com/file/d/1ETkvVYMPFaAylALq82glfLkqOG4iOCx_/view?usp=sharing)

* Construcción: Cada rama deberá tener un nombre significativo al cambio en el que se trabajará. Cada commit y pull request  debe decir detalladamente qué cambios está añadiendo, con un título alusivo a dicho cambio y en la descripción debe colocar a detalle la descripción del cambio y que clases se modificaron (esto en caso de cambiar clases a las que no se esté a cargo).

* Acceso: Todos los integrantes del proyecto tendrán acceso a la main y a la release, pero no podrán modificarla sin seguir el proceso mencionado en el control de cambios. Cada integrante podrá generar las ramas que necesite según las funcionalidades o cambios que requiera añadir, siempre y cuando mantengan estas ramas actualizadas. Los integrantes no podrán modificar ramas creadas por otros integrantes, esto para evitar que los cambios se traslapen.

**Calidad:**
Cada vez que se realiza un cambios se  deben hacer todos los pasos del control de cambios, lo mismo debe pasar con la documentación cada vez que se sube un cambio de la documentación esta debe ser aceptada y revisada por todos los integrantes del equipo, Además, en un tiempo determinado del proyecto se debe realizar un análisis estático a todo el código para validar y verificar que este no tenga errores de malas prácticas.