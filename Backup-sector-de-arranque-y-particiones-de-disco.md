![logo](https://raw.github.com/1N0T/images/master/global/1N0T.png)
# Backup sector de arranque y particiones de disco.
## Particiones tipo MBR.
La mayor parte de discos tienen este tipo de partición aunque, especialemnte en entornos empresariales, empezan a verse las particiones de tipo **GPT** que suepran las limitaciones de **MBR** que son las siguientes:
* Un máximo de 4 particioens primarias.
* 2 Tb. de tamaño máximo.
En este tipo de particionado, los primeros **512 bytes** del disco contienen la información que nos interesa y que se distribuye de la siguiente manera:
```
446 bytes - sector de arranque.
 64 bytes - Tabla de particiones.
  2 bytes - Firma.
===
512 bytes - MBR completo
``` 