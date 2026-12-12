1. Revisar versión de Windows y de WSL
winver
wsl --status
Necesitan Windows 10 versión 2004 (compilación 19041) o superior, o Windows 11.

2. Activar las dos funciones que Docker necesita, y reiniciar la laptop
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
El reinicio es obligatorio, aunque Windows no lo pida.

3. Actualizar WSL y fijar la versión 2
wsl --update
wsl --set-default-version 2
wsl --shutdown

4. Abrir Docker Desktop de nuevo. Que lo cierren del todo (ballena junto al reloj, clic derecho, Quit), lo abran con clic derecho y Ejecutar como administrador, y esperen a "Engine running". La primera vez puede tardar 1 o 2 minutos.

5. Comprobar
docker version
docker run --rm hello-world

Si sigue fallando, depende del mensaje:

┌───────────────────────────────────────┬────────────────────────────────────────────────────────┐
│                Mensaje                │                       Qué hacer                        │
├───────────────────────────────────────┼────────────────────────────────────────────────────────┤
│ Virtualization support not detected   │ Activar Intel VT-x o AMD SVM en la BIOS. Es la causa   │
│                                       │ más común cuando el paso 3 no ayuda.                   │
├───────────────────────────────────────┼────────────────────────────────────────────────────────┤
│ error during connect ...              │ Docker está cerrado. Que lo abran y ejecuten docker    │
│ dockerDesktopLinuxEngine              │ context use desktop-linux.                             │
├───────────────────────────────────────┼────────────────────────────────────────────────────────┤
│ Windows Home                          │ No tiene Hyper-V, solo sirve WSL 2 (pasos 2 y 3).      │
├───────────────────────────────────────┼────────────────────────────────────────────────────────┤
│ Laptop de empresa sin permisos de     │ No se puede arreglar sin IT. Que sigan la Parte 2      │
│ administrador                         │ junto a un compañero.                                  │
└───────────────────────────────────────┴────────────────────────────────────────────────────────┘

Como último recurso, Docker Desktop → 🐞 Troubleshoot → Clean / Purge data.

Si alguien no logra levantar Docker, la Parte 2 no la puede hacer sola, porque necesita construir y subir la imagen. Una alternativa sería prepararles una imagen ya construida en ECR para que solo la desplieguen. Eso requeriría permisos extra para ellos, así que dime si te interesa.