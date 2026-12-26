# Primeros pasos

1. Cuando esté publicada la primera versión, abre las [entregas de Hoshika](https://github.com/Shionebash/Hoshika/releases). Elige el archivo que termina en **setup.exe** dentro de Assets. Los ZIP automáticos de GitHub contienen la documentación.
2. Desde la carpeta de descargas, abre PowerShell y ejecuta `Get-FileHash -Algorithm SHA256 .\NOMBRE-DEL-INSTALADOR.exe` sustituyendo el nombre. Compara el resultado con SHA256SUMS.txt. Si difiere, detente. La suma comprueba la integridad y no acredita la identidad del editor. Respeta las políticas de seguridad del equipo.
3. Cierra Hoshika antes de instalar. Si Windows bloquea el archivo, consulta al responsable del equipo. Conserva una copia de tus datos importantes.
4. En la bienvenida decide si quieres importar datos. Para volver a ella escribe `about:hoshika-welcome` en la barra de direcciones.
5. En Ajustes elige el diseño y la apariencia. Abre **Ctrl + K** para explorar las acciones disponibles. Prueba a organizar dos proyectos en espacios distintos antes de importar tu sesión habitual.

## Recibir nuevas versiones

Hoshika consulta GitHub como máximo una vez al día cuando hay una ventana normal visible. Si aparece el aviso de nueva versión, pulsa **Ver versión en GitHub**. También puedes suscribirte desde tu cuenta. En el repositorio selecciona **Watch → Custom → Releases** y guarda la selección. Cuando recibas un aviso revisa los cambios y repite la instalación con el nuevo archivo. Comprueba la versión en Acerca de. El aviso por sí solo no modifica la instalación.

## Límites conocidos

El inicio puede tardar más que Firefox ESR. Recuperar pestañas pendientes puede introducir una pausa, en especial al cambiar rápidamente entre ellas. No se ha completado la validación en equipos Windows limpios, con lectores de pantalla ni en sesiones prolongadas.
