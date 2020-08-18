# CoopCycle

## Guía de desarrollo

### Clonar el repositorio CoopCycle-Web

> Próximamente cambiar por el repo que va a estar en la organización de facttic en GitHub

```bash
git clone https://github.com/coopcycle/coopcycle-web
```

Renombrar el archivo `.env.dist` a `.env` y completar los campos:

+ `GOOGLE_API_KEY`

Al abrir la plataforma en el navegador (más adelante detallo ese paso), por alguna razón me pide permisos de lectura en un archivo `/var/jwt/private.pem`. Quizas esto sea manejado de otra manera en un futuro. De momento le di permisos de lectura a `others` manualmente:

```bash
sudo chmod 604 /var/jwt/private.pem
```

#### Permisos

```bash
# Output de los permisos originales del archivo
ls -l var/jwt/private.pem
-rw------- 1 root root 3326 Aug 10 16:42 var/jwt/private.pem
# Output de los permisos del archivo después de chmod
-rw----r-- 1 root root 3326 Aug 10 16:42 var/jwt/private.pem
```

### Inicializar información y setup de la plataforma

```bash
make install
```

Este script de `Makefile` se utiliza para:

+ Crear esquemas de la base de datos
+ Instanciar la demo
+ Correr migraciones
+ Descargar archivo `pbf` de `coopcycle.org/osm/paris-france.osm.pbf` para OpenStreetMaps (*)
+ Correr tests
+ Y otras acciones más...

> (*) *Va a ser necesario editar éste archivo para tomar información de argentina para la instancia de osrm*
