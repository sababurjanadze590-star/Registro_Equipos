# Registro de equipos – TRIADA SPORT 
## Saba Burjanadze y Davit Gvaramia

**Proyecto intermodular · Actividad 3**

---

## 1. Objetivo

He creado un script en PowerShell (`registro-equipos.ps1`) que pide los datos básicos de un equipo, comprueba que sean correctos y muestra una ficha final con la información registrada.

## 2. Ejecución del script

```powershell
powershell -ExecutionPolicy Bypass -File .\registro-equipos.ps1
```

- `powershell`: abre el intérprete de PowerShell.
- `-ExecutionPolicy Bypass`: permite ejecutar el script solo en esta sesión, sin cambiar la política del sistema.
- `-File .\registro-equipos.ps1`: indica el script que se va a ejecutar.

Las capturas de la ejecución están en el apartado de pruebas (sección 6).

## 3. Variables utilizadas

| Variable | Tipo | Qué guarda |
|---|---|---|
| `$nombreEquipo` | Texto | Nombre del equipo informático. |
| `$empleado` | Texto | Nombre del empleado responsable. |
| `$opcion` | Texto | Número elegido en el menú de departamentos. |
| `$departamento` | Texto | Departamento obtenido a partir de la opción elegida. |
| `$ramTexto` | Texto | Valor de RAM tal como lo escribe el usuario. |
| `$ram` | Entero | RAM en GB, ya convertida a número. |
| `$estadoRam` | Texto | Mensaje sobre la cantidad de RAM. |

Guardo la RAM primero como texto (`$ramTexto`) y luego la convierto a número (`$ram`). Así puedo controlar el error si el usuario escribe algo que no es un número.

## 4. Condiciones implementadas

| Comprobación | Condición | Resultado |
|---|---|---|
| Nombre del equipo | `IsNullOrWhiteSpace($nombreEquipo)` | Error si está vacío o solo tiene espacios. |
| Nombre del empleado | `IsNullOrWhiteSpace($empleado)` | Error si está vacío o solo tiene espacios. |
| Departamento | `switch` con las opciones 1, 2 y 3 | Error si se elige otra opción. |
| RAM válida | Conversión `[int]$ramTexto` | Error si no es un número entero. |
| RAM mayor que cero | `$ram -le 0` | Error si es cero o negativa. |

**Mensaje según la RAM** (con `if / elseif / else`):

| RAM | Mensaje |
|---|---|
| Menos de 8 GB | El equipo tiene poca memoria RAM. |
| Entre 8 y 16 GB | Memoria RAM adecuada. |
| Más de 16 GB | El equipo dispone de una cantidad elevada de memoria RAM. |

He usado un menú numérico para el departamento para evitar errores al escribir (mayúsculas, tildes o faltas).

## 5. Gestión de errores

Todo el programa está dentro de un bloque `try / catch / finally`:

- **`try`**: contiene la entrada de datos y las comprobaciones. Cuando un dato no es válido, uso `throw` con un mensaje claro y el programa salta directamente al `catch`.
- **`catch`**: muestra el mensaje del error en rojo con `$_.Exception.Message` e indica que el registro no se ha completado.
- **`finally`**: se ejecuta siempre y muestra el mensaje "Fin del programa".

Además, la conversión de la RAM a número tiene su propio `try / catch` interno, para avisar con un mensaje concreto si el usuario escribe letras u otros caracteres.

## 6. Pruebas realizadas

Para comprobar que el script funciona, he ejecutado varios casos: tres con datos válidos (uno por cada mensaje de RAM) y tres con errores.

| Nº | Prueba | Datos introducidos | Resultado esperado |
|---|---|---|---|
| 1 | Datos correctos, RAM adecuada | `TS-ADM-01` / `Laura García` / `1` / `16` | Ficha con "Memoria RAM adecuada." |
| 2 | RAM baja | `TS-COM-01` / `Pablo Ruiz` / `2` / `4` | Ficha con "El equipo tiene poca memoria RAM." |
| 3 | RAM alta | `TS-LOG-01` / `Marta Gil` / `3` / `32` | Ficha con "El equipo dispone de una cantidad elevada de memoria RAM." |
| 4 | Nombre del equipo vacío | (solo Enter) | Error: el nombre del equipo no puede estar vacío |
| 5 | RAM no numérica | `TS-ADM-01` / `Laura García` / `1` / `abc` | Error: la RAM debe ser un número entero válido |
| 6 | RAM igual a cero | `TS-ADM-01` / `Laura García` / `1` / `0` | Error: la RAM debe ser mayor que cero |

### Prueba 1: datos correctos (RAM adecuada)

![Prueba 1](img/1.png)

El script acepta los datos y muestra la ficha con el estado "Memoria RAM adecuada.".

### Prueba 2: RAM baja

![Prueba 2](img/2.png)

Con 4 GB el script indica que el equipo tiene poca memoria RAM.

### Prueba 3: RAM alta

![Prueba 3](img/3.png)

Con 32 GB el script indica que el equipo dispone de una cantidad elevada de memoria RAM.

### Prueba 4: nombre del equipo vacío

![Prueba 4](img/4.png)

Al pulsar Enter sin escribir nada, el script muestra el error y termina.

### Prueba 5: RAM no numérica

![Prueba 5](img/5.png)

Al escribir `abc`, la conversión a número falla y el script muestra el error de RAM no válida.

### Prueba 6: RAM igual a cero

![Prueba 6](img/6.png)

Con `0`, el número es válido pero no mayor que cero, y el script muestra el error correspondiente.

## 7. Ejemplo de resultado

```text
REGISTRO DE EQUIPO - TRIADA SPORT
Nombre del equipo: TS-ADM-01
Empleado responsable: Laura García
Departamento: Administración
Memoria RAM: 16 GB
Estado de memoria: Memoria RAM adecuada.
```
