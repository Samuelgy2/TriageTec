# TriageTec

Aplicación de escritorio para registrar reportes de soporte técnico y clasificarlos por prioridad,
de modo que el equipo atienda primero lo más urgente.

Proyecto de sustentación del programa ADSO del SENA.

## Capturas

| Inicio | Registro de un reporte | Panel de administración |
|---|---|---|
| ![Inicio](TriageTec/inicio.png) | ![Registro](TriageTec/registro_1.png) | ![Administración](TriageTec/admin_1.png) |

## Stack

- C# con .NET 10 (`net10.0-windows`)
- Windows Forms

## Cómo ejecutarlo

Requisitos: Windows y el SDK de .NET 10 (o Visual Studio 2022 con la carga de trabajo de escritorio .NET).

```bash
git clone https://github.com/Samuelgy2/TriageTec.git
cd TriageTec
dotnet run --project TriageTec/TriageTec.csproj
```

También puedes abrir `TriageTec.slnx` en Visual Studio y ejecutarlo con F5.

## Estructura

```
TriageTec/
├── Program.cs     # Punto de entrada
├── inicio.cs      # Pantalla de inicio
├── Registro.cs    # Formulario de registro de reportes
├── admin.cs       # Panel de administración
└── Tema.cs        # Colores y estilos compartidos
```
