# Bank - API REST del caso Banco Bluesoft

Backend en **ASP.NET Core** para el caso del banco (clientes, cuentas y transacciones), organizado por capas.

## CaracterÃ­sticas
- Controladores para Ciudad, Cliente, Cuenta y Transaccion (por ejemplo, GET api/Cliente/informe/{mes} devuelve el extracto con nÃºmero de transacciones por mes).
- Capa de servicios con interfaces (IClienteService, ICiudadService, ICuentaService, ITransaccionService).
- Persistencia con **Entity Framework Core** (BluesoftBankDbContext) sobre SQL Server.
- CI/CD con **GitHub Actions**: build con dotnet y despliegue a Azure Web Apps (publicaciÃ³n vÃ­a secretos, sin credenciales en el cÃ³digo).

## Stack
- C# / .NET 8 (ASP.NET Core)
- Entity Framework Core
- SQL Server
- GitHub Actions + Azure Web Apps

## CÃ³mo ejecutar
1.  + "dotnet restore" + 
 +
2. Configura la cadena de conexiÃ³n en ppsettings.json.
3.  + "dotnet run" + 
 + 
## Estructura
- Controllers/, Models/ (entidades + DbContext), Services/, ApiResponse.cs (formato de respuesta).

## Relacionado
- [bluesoft-bank-app](https://github.com/ferruecas/bluesoft-bank-app) - Frontend React que consume esta API.