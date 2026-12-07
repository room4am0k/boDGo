# boDgo

boDgo es un programa de gestión de arriendos para Windows: clientes, inventario, cotizaciones, arriendos, pagos, devoluciones e incidentes. Funciona en un solo equipo, con una base de datos MariaDB local, y no necesita internet salvo para descargar MariaDB durante la instalación.

Este repositorio publica solo el ejecutable (app.exe) en la sección Releases.

## Requisitos

- Windows 10 u 11 de 64 bits.
- Una cuenta con permisos de administrador.
- Conexión a internet durante la instalación.
- El puerto 3306 libre (MariaDB) y el puerto 8080 libre (boDgo).

## Instalación

1. Descargue app.exe desde Releases y guárdelo en una carpeta fija, por ejemplo C:\boDgo.
2. Abra PowerShell como administrador (clic derecho en el botón Inicio, opción "Terminal (Administrador)" o "Windows PowerShell (Administrador)") y entre a esa carpeta:

   ```
   cd C:\boDgo
   .\app.exe instalar-db
   ```

3. El instalador pide, en este orden:
   - La clave del usuario root de MariaDB, dos veces.
   - El nombre, el email y la clave del primer admin de boDgo. La clave del admin debe tener al menos 8 caracteres.

   Con el fin de que las claves lleguen iguales a MariaDB desde cualquier consola y teclado, solo se admiten letras sin tilde ni ñ, números y los símbolos . _ - @ # $ % + = ! *

4. El instalador descarga MariaDB 12.3.4, verifica su SHA-256, lo instala como servicio de Windows aceptando conexiones solo desde 127.0.0.1, crea la base arriendos, el usuario app de MariaDB y el primer admin, y guarda DB_USER, DB_PASS y DB_HOST como variables de sistema.

Anote la clave de root en un lugar seguro. boDgo no la guarda y es necesaria para verificar-db, restablecer-admin y desinstalar.

Si la instalación se interrumpe, ejecute .\app.exe instalar-db de nuevo. Con el fin de partir desde un estado limpio, el instalador conserva MariaDB si ya quedó instalado y vuelve a crear la base arriendos, el usuario app y el primer admin.

## Uso

Con el fin de cargar las variables DB_USER, DB_PASS y DB_HOST, abra una terminal nueva después de instalar. Luego ejecute:

```
.\app.exe
```

Abra http://127.0.0.1:8080 en el navegador e ingrese con el email y la clave del admin. La ventana de app.exe debe permanecer abierta mientras se usa boDgo; al cerrarla, el programa se detiene.

Si app.exe indica que el puerto 127.0.0.1:8080 está ocupado, cierre las otras ventanas de app.exe y vuelva a abrirlo.

## Respaldos

Mientras app.exe está abierto, boDgo respalda la base arriendos una vez al día en la carpeta Documentos\bodgo-respaldos del usuario de Windows. Se conservan los 14 respaldos más recientes. Cada respaldo es un archivo .sql que MariaDB puede restaurar.

## Subcomandos

Todos se ejecutan en PowerShell, dentro de la carpeta de app.exe.

```
.\app.exe verificar-db
```
Comprueba que la base arriendos coincide con el esquema y los permisos esperados. Pide la clave de root.

```
.\app.exe restablecer-admin
```
Asigna una clave nueva a un usuario admin y reactiva su cuenta. Pide la clave de root, el email del admin y la clave nueva.

```
.\app.exe desinstalar
```
Requiere PowerShell como administrador. Respalda la base arriendos en Documentos, desinstala MariaDB con su carpeta de datos y borra las variables DB_USER, DB_PASS y DB_HOST. Pide la clave de root y que se escriba BORRAR para confirmar.

## Datos

Todos los datos quedan en el equipo, en MariaDB. boDgo no envía información a ningún servidor externo.
