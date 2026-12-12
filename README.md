# boDgo

boDgo es un programa de gestión de arriendos para Windows: clientes, inventario, cotizaciones, arriendos, pagos, devoluciones e incidentes. Funciona en un solo equipo, con una base de datos MariaDB local, y no necesita internet salvo para descargar MariaDB durante la instalación.

Este repositorio publica solo el ejecutable (app.exe) en la sección Releases. Cada release incluye el archivo SHA256SUMS.txt y un enlace al análisis de VirusTotal del mismo app.exe.

## Verificar la descarga

Antes de ejecutar app.exe, compruebe que es idéntico al publicado. En PowerShell, dentro de la carpeta donde lo guardó:

```
Get-FileHash .\app.exe -Algorithm SHA256
```

El valor de Hash debe ser igual al que aparece en SHA256SUMS.txt y en las notas del release. Si no coincide, no lo ejecute y descárguelo de nuevo desde Releases.

El enlace de VirusTotal de cada release muestra el análisis de ese mismo hash. Puede comprobarlo buscando el hash en https://www.virustotal.com.

Windows puede mostrar el aviso "Windows protegió su PC" porque app.exe no tiene firma digital. Si el hash coincide, elija "Más información" y luego "Ejecutar de todas formas".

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

## Actualizar a una versión nueva

1. Cierre la ventana de app.exe.
2. Descargue el app.exe nuevo, verifique su hash y reemplace el anterior en la misma carpeta.
3. En PowerShell, dentro de esa carpeta, ejecute:

   ```
   .\app.exe actualizar
   ```

4. Revise los cambios que muestra, escriba si y vuelva a abrir app.exe.

La base se respalda en Documentos\bodgo-respaldos antes de cualquier cambio.

## Respaldos

Mientras app.exe está abierto, boDgo respalda la base arriendos una vez al día en la carpeta Documentos\bodgo-respaldos del usuario de Windows. Se conservan los 14 respaldos más recientes. Cada respaldo es un archivo .sql que MariaDB puede restaurar.

## Boleta electrónica

boDgo puede emitir boletas por OpenFactura (Haulmer). Requiere un plan de OpenFactura, la firma electrónica del negocio y conexión a internet al emitir. Un admin pega la clave API en Ajustes > Boleta electrónica y elige el ambiente Prueba o Producción. Desde ese momento, al registrar un pago aparece la opción Emitir boleta: boDgo emite una boleta por el monto del pago, con IVA incluido, y guarda su folio y su PDF. Sin clave, o sin internet, el pago se registra con el número de una boleta, factura o voucher emitido por fuera.

## Subcomandos

Todos se ejecutan en PowerShell, dentro de la carpeta de app.exe.

```
.\app.exe actualizar
```
Iguala la base arriendos con la versión de app.exe. Pide la clave de root. Si app.exe es más nuevo que la base, muestra los cambios por aplicar y pide escribir si. Si app.exe es más antiguo, muestra cada cambio por deshacer, del más nuevo al más antiguo, con los datos que se pierden, y pide escribir si en cada uno; al responder otra cosa se detiene. Antes de modificar la base guarda un respaldo en Documentos\bodgo-respaldos. app.exe no abre mientras la base y el programa no coincidan.

```
.\app.exe version
```
Muestra la versión de app.exe, por ejemplo boDgo 1.1.0.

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

Todos los datos quedan en el equipo, en MariaDB. boDgo no envía información a ningún servidor externo, con dos excepciones: la descarga de MariaDB desde archive.mariadb.org durante instalar-db y, solo si un admin configura la boleta electrónica, el envío a OpenFactura del monto y el número de arriendo de cada boleta que se emite, sin datos del cliente.
