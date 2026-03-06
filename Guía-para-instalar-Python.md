<h1>Para que los plugins de búsqueda funcionen correctamente en qBittorrent, es necesario tener Python instalado en tu sistema. En este caso esta guía es para Windows.</h1>

### Paso 1: Descarga el instalador
1. Ingresa a este link de la página oficial de descargas de Python: [python.org/downloads](https://www.python.org/ftp/python/3.13.2/python-3.13.2-amd64.exe)
2. Se te empezará a descargar un archivo de instalación, luego cuando termine de descargarse le haces doble click para abrirlo, te saldrá esto y le das en ejecutar.
<img width="473" height="346" alt="image" src="https://github.com/user-attachments/assets/8ac8012b-5902-44af-a1b5-3497ff2a4cfa" />


### Paso 2: La instalación
1. ⚠️ **MUY IMPORTANTE:** Antes de darle a instalar, asegúrate de marcar la casilla en la parte inferior que dice **"Add Python 3.12 to PATH"** con un ☑. Si no marcas esto, qBittorrent no podrá encontrar Python.
`Imagen de ejemplo con una versión antigua de python _(no instalar esta versión)_`
<img width="676" height="323" alt="image" src="https://github.com/user-attachments/assets/76fb003c-a3eb-4a74-9bc2-35784c2488f7" />

3. Ahora sí, haz clic en **"Install Now"** y espera a que termine el proceso.


### Paso 3: Verificar que todo funciona
Para asegurarnos de que se instaló correctamente:
1. Presiona la tecla `Windows` en tu teclado, escribe `cmd` y abre el **Símbolo del sistema**.
2. Puedes copiar los comandos dándole click a este símbolo al lado del comando escrito:
<div align="center"><img width="68" height="82" alt="image" src="https://github.com/user-attachments/assets/9cb189f5-6ddf-4650-b878-2ef09915fb54" /></div>

3. O tambien los puedes escribir, como tu prefieras, haces ctrl + v para pegar si los copiaste, después y presiona Enter en tu teclado.
   ```cmd
   python --version
* O este otro comando
   ```cmd
   python -V
Te debería salir un texto con:
`Python 3.13.2`
y listo, instalaste python, ya puedes cerrar esa ventana de cmd.