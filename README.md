[Versión 0.7.1]: #
# furbo - Informa por CLI si hay bloqueos de IPs por fútbol en España

En españa se realizan bloqueos masivos de IPs en Internet para intentar evitar la piratería de estas retransmisiones. Si un servicio no funciona podrás comprobar si es por esta razón ejecutando este simple script en tu terminal:  furbo

El programa obtiene sus datos de la web [https://hayahora.futbol/](https://hayahora.futbol/)

---
## Estado del proyecto

Finalizado, funciona correctamente.

### Ficheros
- furbo: script principal
- LICENSE: contenido de la licencia
- README.md: información del proyecto
- .gitignore: define elementos a ignorar

---
## Instalación
No requiere instalación

### Lenguaje
- Bash

### Dependencias
Sí, tiene dependencias de:
- chromium (Debian/Ubuntu/Fedora)

### Sistemas operativos compatibles
Probado en:
- Debian
- Fedora

---
## Uso
Previo a su uso se debe tener instalado chromium:
```bash
    sudo apt install chromium   # En Debian
    sudo dnf install chromium   # En Fedora
```
Una vez satisfechas las dependencias solo se debe ejecutar:
```bash
    ./furbo
```
En caso de tenerlo en una ruta como se comenta en la recomendación más adelante:
```bash
    furbo
```

### Ejemplo de uso
El proceso de extraccion de datos tarda un par de segundo, durante los que disfurtará de este ascii-art:
```bash
                     ___
 o__        o__     |   |\\
/|          /\      |   |X\\
/ > o        <\     |   |XX\\  comprobando...
```
En caso de que exista un bloqueo masivo de IPs activo se quitará el ascii-art de espera y verá el siguiente:
```bash
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⣀⠀⠀⠀
⠀⠀⠀⠀⠀⣠⠴⠒⠒⠦⢤⡒⠒⠉⡸⠀⠀⠀
⢰⣈⠙⢋⠟⠀⠀⠀⠀⠀⠀⠱⡄⠀⠹⡀⠀⠀
⠀⡇⠀⢸⠀⠀⠀⠀⠀⠀⠀⠀⣧⠀⠀⢧⠀⠀
⠀⣧⠀⢸⡀⠿⠀⠀⠀⠀⣀⣀⣏⠀⠀⢸⠀⠀
⠀⢹⡀⠀⢳⡀⠀⠀⢀⡎⠀⠀⠈⠑⢄⣈⣱⡄
⠀⢀⡇⢀⡇⠈⢳⠒⣺⣇⠀⢠⠀⠀⠈⢧⠀⠀
⠀⠈⠒⠁⢧⣀⠼⡎⠁⠈⠉⠚⢤⡀⠀⠀⢣⠀
⠀⠀⠀⠀⠀⢸⠀⢣⠀⠀⠰⡀⠀⠈⠒⠀⠘⡆      Hay furbo máquina
⠀⠀⠀⠀⠀⠀⢣⠈⢧⠀⠀⠹⡄⠀⠀⢀⡴⠁
⠀⠀⠀⠀⠀⠀⠈⢧⠈⢣⠀⠀⢸⠙⠛⠉⠀⠀
⠀⠀⠀⠀⠀⠀⠀⡴⢡⣏⡤⠖⠋⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⠀⠀⠉⠁⠀⠀        
```
En caso contrario se informará de que no existe ningún bloqueo:
```bash
           _______
          | _     |
    o     |_o=--  |
   ()    o              No hay furbo :)
   |\,
```

Estos bloqueos se pueden mantener varias horas después de los partidos, puede ocurrir que el bloqueo oficial ya se haya quitado pero aún queden las últimas IPs bloqueadas y por tanto se muestre que aún hay fútbol. También al contrario, puede ocurrir que exista un bloqueo y que no se vea afectado.

La información de si el bloqueo está activo se obtiene directamente de la web [https://hayahora.futbol/](https://hayahora.futbol/).

---
## Recomendación
Para un uso mas ágil se puede crear una carpeta para script de forma que todos los que se añadan se puedan llamar desde la propia terminal como cualquier otro comando.

Esto se puede conseguir añadiendo a ~/.bashrc la línea:

```bash
    export PATH=$PATH:/ruta/a/carpeta/con/scripts
```

---
## Contribuciones y sugerencias

Se aceptan aportaciones de una versión implementada con Firefox en lugar de chromium.

---
## Licencia
Este proyecto está licenciado bajo GPLv2 - consulta el archivo LICENSE para más detalles.

---
## Autor
>**Alex**
- Github: [https://github.com/4lexKy](https://github.com/4lexKy)
- Email: [alex.correu@pm.me](mailto:alex.correu@pm.me)

---
