# Introducción
Gestión de los `empleados` en los `departamentos`, en el diagrama de clase se muestra las entidades con las que se va a trabajar, con esto nos permitirá ingresar empleados y realizar las asignaciones a los departamentos que se creen.

![entidad](https://github.com/rploaiza/APAW-ECP2-RoberthLoaiza/blob/master/docs/ECP-departament-employee.png)

## API Rest
### Crear un nuevo departamento `POST /department {title:center}`
> Ejemplo: POST /department {"Database":"Datos"}

| Parametros| Respuesta | Respuesta sin departamento | 
| :------- | :------: | -----: |
|**departmentTitle** Titulo del departamento. **departmentCenter** Centro al que pertenece.|`CREATED (201)`|`BAD_REQUEST(400) {"error":"DepartmentFieldInvalidException"}`|
### Leer un departamento `GET /department/{id}`
> Ejemplo: GET /department/1

| Parametros| Respuesta | Respuesta sino existe o no es entero | 
| :------- | :------: | -----: |
|`--`|`OK (200) {"id"=1, "title"="Database", "center":"Datos"}`|`BAD_REQUEST(400) {"error":"DepartmentIdNotFoundException"}{"error":"RequestInvalidException"}`|

### Lista de empleados de un departamento `GET /department/{id}/employees`
> Ejemplo: GET /department/1/employees

| Parametros| Respuesta | Respuesta sino existe o no es entero | 
| :------- | :------: | -----: |
|`--`|`OK (200) {{"id"=1, "title"="Database"},[1,2,3]`|`BAD_REQUEST(400) {"error":"DepartmentIdNotFoundException"}{"error":"RequestInvalidException"}`|
### Crear un nuevo empleado`POST /employees {surname:active}`
> Ejemplo: POST /employees {"Loaiza":true}

| Entrada | Respuesta | Respuesta sin empleado | 
| :------- | :------: | -----: |
|**employeesSurname** Apellido del empleado **employeeActive** Estado del empleado|`CREATED (201)`|`BAD_REQUEST(400) {"error":"EmployeeFieldInvalidException"}`|
### Leer un empleado `GET /employees/{id}`
> Ejemplo: GET /employees/1

| Parametros| Respuesta | Respuesta sino existe o no es entero | 
| :------- | :------: | -----: |
|`--`|`OK (200) {"id"=1L, "surname"="Loaiza", "active"=true}`|`BAD_REQUEST(400) {"error":"EmployeeIdNotFoundException"}{"error":"RequestInvalidException"}`|
### Eliminar un empleado `DELETE /employees/{id}`
> Ejemplo: DELETE /employees/1

| Parametros| Respuesta | Respuesta sino existe o no es entero | 
| :------- | :------: | -----: |
|`--`|`OK (204) {}`|`BAD_REQUEST(400) {"error":"EmployeeIdNotFoundException"}{"error":"RequestInvalidException"}`|