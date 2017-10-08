# Introducción
Gestión de los `empleados` en los `departamentos`, en el diagrama de clase se muestra las entidades con las que se va a trabajar, con esto nos permitirá ingresar empleados y realizar las asignaciones a los departamentos que se creen.

![entidad](https://github.com/rploaiza/APAW-ECP2-RoberthLoaiza/blob/master/docs/ECP-departament-employee.png)

## API Rest
### Crear un nuevo departamento `POST /department`
> Ejemplo: POST /department {"Database":"Datos"}

| Parametros| Respuesta | Respuesta sin departamento | 
| :------- | :------: | -----: |
|**departmentTitle** Titulo del departamento. **departmentCenter** Centro al que pertenece.|`CREATED (201)`|`BAD_REQUEST(400) {"error":"DepartmentFieldInvalidException"}{"error":"RequestInvalidException"}`|
### Leer un departamento `GET /department/{id}`
> Ejemplo: GET /department/1

| Parametros| Respuesta | Respuesta sino existe o no es entero | 
| :------- | :------: | -----: |
|`--`|`OK (200) {"id"=1, "title"="Database", "center":"Datos"}`|`BAD_REQUEST(400) {"error":"DepartmentIdNotFoundException"}{"error":"RequestInvalidException"}`|

### Actualizar el centro y titulo del departamento `PATCH/department/{id}`
> Ejemplo: PATCH/department/1 {"TICs":"Datos"}

| Entrada | Respuesta | Respuesta sino existe o no es entero | 
| :------- | :------: | -----: |
|**departmentTitle** Titulo del departamento. **departmentCenter** Centro al que pertenece.|`OK (201)`|`BAD_REQUEST(400) {"error":"DepartmentIdNotFoundException"}{"error":"RequestInvalidException"}{"error":"DepartmentFieldInvalidException"}`|
### Crear un nuevo empleado`POST /employees`
> Ejemplo: POST /employees {"Loaiza":true}

| Entrada | Respuesta | Respuesta sin empleado | 
| :------- | :------: | -----: |
|**employeesSurname** Apellido del empleado **employeeActive** Estado del empleado|`CREATED (201)`|`BAD_REQUEST(400) {"error":"EmployeeFieldInvalidException"}{"error":"RequestInvalidException"}`|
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
### Actualizar el estado activo del empleado `PATCH/employees/{id}`
> Ejemplo: PATCH/employees/1 {"true"}

| Entrada | Respuesta | Respuesta sino existe o no es entero | 
| :------- | :------: | -----: |
|**employeesActive** Estado del empleado.|`OK (201)`|`BAD_REQUEST(400) {"error":"EmployeeIdNotFoundException"}{"error":"EmployeeFieldInvalidException"}{"error":"RequestInvalidException"}`|