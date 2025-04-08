En esta sección se comentará el modelo de datos y cambios que se realicen durante el desarrollo de la aplicación.

# Modelado de datos 0001
Los datos para este modelo de datos han sido sacados para aproximarse lo mayormente posible al estándar establecido en la [especificación FHIR](https://hl7.org/fhir/). Para ello, se crea un paciente y un practicante (en nuestro caso, será un dentista), el cual realizará sobre el primero un procedimiento sobre un diente en particular. 

***

## Diagrama del modelo de datos
![Diagrama de SQL del modelo 0001](https://github.com/Raul-Alv/Dental-Clinic/blob/main/Imagenes/Diagrama-0001.png "Diagrama de SQL del modelo 0001")

***

## Partes del modelo
A continuación se detalla más información sobre los modelos.

### Paciente
Los pacientes tendrán almacenados sus datos personales, como nombre y apellidos, genero, fecha de nacimiento y número de teléfono. Adicionalmente, los pacientes tendrán un campo booleano `activo`; este campo se usa para asegurar la persistencia de los datos, ya que así en caso de que algún paciente ya no esté activo en el sistema, en vez de eliminar sus datos, que podría causar pérdida de información en otros lugares, se desactiva al paciente, dejando sus datos pero evitando que puedan añadirse nuevos o modificar los ya existentes.

### Practicante
Se almacenarán su nombre y apellidos, el tratamiento (Doctor o Doctora) y su cualificación. Como se intenta usar el estándar FHIR para este modelo de datos, se usa el término general _practicante_, pudiendo luego usar este modelo de datos para otras profesiones. Los practicantes también tienen un campo activo igual que los pacientes, para asegurar una persistencia de datos.

### Diente
Esta tabla tendrá los valores estáticos del estándar de FHIR sobre los dientes, teniendo cada uno un código específico en el estándar ADA SNOMED, un valor de display, que es una descripción de la pieza y una definición, que incluye una designación universal y un codigo ISO. _Para futuras revisiones de datos, este campo se podría dividir en dos para tener un acceso más sencillo a los datos_.

### Procedimiento
Un procedimiento lo realizará un practicante sobre un paciente. En el, se establecerá el código SNOMED CT de la operación realizada, en que diente se efectuó, una descripción breve del procedimiento y la fecha en la que fue realizado.