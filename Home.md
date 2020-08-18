# CoopCycle

## Contenido

+ **1.** [Acerca de CoopCycle](#acerca-de-coopcycle)
  +  **1.1.** [La federación](#la-federación)
  +  **1.2.** [CoopCycle Argentina](#ccopcycle-argentina)
+ **2.** [Guía de desarrollo](#guía-de-desarrollo)

## Acerca de CoopCycle

### La federación

[CoopCycle](https://coopcycle.org/es/) es una federación de cooperativas de entrega por bicicleta. Gobernada democráticamente por las cooperativas, su fundamento es la solidaridad entre ellas, lo cual les permite reducir sus costos mediante la mutualización de los servicios. Crea una fuerza colectiva para negociar, y para defender los derechos de lxs repartidorxs.

https://github.com/coopcycle/

### CoopCycle Argentina

La iniciativa es impulsada por [FACTTIC](http://facttic.org.ar/) con el objetivo de llevar a cabo la localización total de la plataforma en Argentina. El proyecto pretende guíar y capacitar trabajadorxs para fomentar la utilización de CoopCycle a nivel territorial.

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
