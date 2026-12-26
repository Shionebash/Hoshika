# Primeros pasos

1. Abre las [entregas de Hoshika](https://github.com/Shionebash/Hoshika/releases/latest). Elige el archivo que termina en **setup.exe** (o el archivo **alpha.zip** para extraerlo en una carpeta nueva, nunca sobre una instalación existente) dentro de Assets. Los ZIP automáticos de GitHub contienen solo la documentación.
2. Desde la carpeta de descargas, abre PowerShell y ejecuta `Get-FileHash -Algorithm SHA256 .\NOMBRE-DEL-INSTALADOR.exe` sustituyendo el nombre. Compara el resultado con `SHA256SUMS.txt`. Si difiere, detente. La suma comprueba la integridad y no acredita la identidad del editor. Respeta las políticas de seguridad del equipo.
3. Cierra Hoshika antes de instalar. Si Windows bloquea el archivo, consulta al responsable del equipo. Conserva una copia de tus datos importantes.
4. En la bienvenida decide si quieres importar datos. Para volver a ella escribe `about:hoshika-welcome` en la barra de direcciones.
5. En Ajustes elige el diseño y la apariencia. Abre **Ctrl + K** para explorar las acciones disponibles. Prueba a organizar dos proyectos en espacios distintos antes de importar tu sesión habitual.

## Recibir nuevas versiones

Hoshika consulta GitHub como máximo una vez al día cuando hay una ventana normal visible. Si aparece el aviso de nueva versión, pulsa **Ver versión en GitHub**. También puedes suscribirte desde tu cuenta. En el repositorio selecciona **Watch → Custom → Releases** y guarda la selección. Cuando recibas un aviso revisa los cambios y repite la instalación con el nuevo archivo. Comprueba la versión en Acerca de. El aviso por sí solo no modifica la instalación.

## Si el desplazamiento se queda en 30 FPS con NVIDIA

Si ya usas un límite de fotogramas en segundo plano, el controlador puede aplicarlo a Hoshika incluso con la ventana activa. En **NVIDIA App → Gráficos → Configuración de programa**, selecciona `hoshika.exe`. Si falta, usa **⋮ → Agregar un programa**. En **Mostrar configuraciones heredadas**, cambia **Frecuencia máxima de fotogramas de la aplicación en segundo plano** a **Desactivado** solo para Hoshika. Pulsa **Aplicar** y reinicia el navegador.

Puedes conservar la aceleración gráfica y el límite general. La excepción puede aumentar el consumo en segundo plano. Para revertirla, vuelve a **Utilizar configuración global**. Si no usas ese limitador, no necesitas cambiar nada.

## Límites conocidos

El inicio puede tardar más que Firefox ESR. Recuperar pestañas pendientes puede introducir una pausa, en especial al cambiar rápidamente entre ellas. No se ha completado la validación en equipos Windows limpios, con lectores de pantalla ni en sesiones prolongadas.
