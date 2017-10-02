# Introducción
Gestión de los `empleados` en los `departamentos`, en el diagrama de clase se muestra las entidades con las que se va a trabajar, con esto nos permitirá ingresar empleados y realizar las asignaciones a los departamentos que se creen.

![entidad](https://github.com/rploaiza/APAW-ECP2-RoberthLoaiza/blob/master/docs/ECP-departament-employee.png)

## API Rest
### Crear un nuevo departamento `POST /department`
> Ejemplo: POST /department {Database}

| Entrada | Respuesta | Respuesta sin departamento | 
| :------- | :------: | -----: |
|`departmentTitle` Titulo del departamento|`CREATED (201)`|`BAD_REQUEST(400) {"error"="..."}`|
### Leer un departamento `GET /department/{id}`
> Ejemplo: GET /department/1L

| Parametros| Respuesta | Respuesta sino existe o no es entero | 
| :------- | :------: | -----: |
|`--`|`OK (200) {"id"=1L, "title"="Database"}`|`BAD_REQUEST(400) {"error"="..."}`|
### Lista de empleados de un departamento `GET /department/{id}/employees`
> Ejemplo: GET /department/1L/employees

| Parametros| Respuesta | Respuesta sino existe o no es entero | 
| :------- | :------: | -----: |
|`--`|`OK (200) {{"id"=1L, "title"="Database"},[1L,2L,3L]`|`BAD_REQUEST(400) {"error"="..."}`|
### Crear un nuevo empleado`POST /employees`
> Ejemplo: POST /employees {Loaiza}

| Entrada | Respuesta | Respuesta sin empleado | 
| :------- | :------: | -----: |
|`employeesSurname` Apellido del empleado|`CREATED (201)`|`BAD_REQUEST(400) {"error"="..."}`|
### Leer un empleado `GET /employees/{id}`
> Ejemplo: GET /employees/1L

| Parametros| Respuesta | Respuesta sino existe o no es entero | 
| :------- | :------: | -----: |
|`--`|`OK (200) {"id"=1L, "surname"="Loaiza"}`|`BAD_REQUEST(400) {"error"="..."}`|
### Eliminar un empleado `DELETE /employees/{id}`
> Ejemplo: DELETE /employees/1L

| Parametros| Respuesta | Respuesta sino existe o no es entero | 
| :------- | :------: | -----: |
|`--`|`OK (204) {}`|`BAD_REQUEST(400) {"error"="..."}`|