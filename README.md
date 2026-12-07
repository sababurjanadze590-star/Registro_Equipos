# Registro de equipos – TRIADA SPORT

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

📸 **Captura:** ejecución completa del script con datos correctos.

![Ejecución del script](img/registro-equipos-ejecucion.png)

📸 **Captura:** ejecución con un error (por ejemplo, RAM = `abc`).

![Ejecución con error](img/registro-equipos-error.png)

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

## 6. Ejemplo de resultado

```text
REGISTRO DE EQUIPO - TRIADA SPORT
Nombre del equipo: TS-ADM-01
Empleado responsable: Laura García
Departamento: Administración
Memoria RAM: 16 GB
Estado de memoria: Memoria RAM adecuada.
```
