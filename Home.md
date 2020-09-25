# CoopCycle

---

## Contenido

+ **1.** [Acerca de CoopCycle](#Acerca-de-CoopCycle)
  + **1.1.** [La federación](#La-federación)
  + **1.2.** [CoopCycle Argentina](#CoopCycle-Argentina)
+ **2.** [Guía de desarrollo](#Guía-de-desarrollo)
  + **2.1.** [Configuración de ambiente](#Configuración-de-ambiente)
    + **2.1.1.** [Variables de ambiente](#Variables-de-ambiente)
    + **2.1.2.** [Permisos](#Permisos)
    + **2.1.3.** [Inicialización](#Inicialización)
  + **2.2.** [Configuración de plataforma](#Configuración-de-plataforma)

---

## Acerca de CoopCycle

### La federación

[CoopCycle](https://coopcycle.org/es/) es una federación de cooperativas de entrega por bicicleta. Gobernada democráticamente por las cooperativas, su fundamento es la solidaridad entre ellas, lo cual les permite reducir sus costos mediante la mutualización de los servicios. Crea una fuerza colectiva para negociar, y para defender los derechos de lxs repartidorxs.

### CoopCycle Argentina

Iniciativa impulsada por [FACTTIC](http://facttic.org.ar/) con el objetivo de llevar a cabo la localización total de la plataforma en Argentina. El proyecto pretende guíar y capacitar trabajadorxs para fomentar la utilización de CoopCycle a nivel territorial.

---

## Guía de desarrollo

### Configuración de ambiente

> Próximamente cambiar por el repo que va a estar en la organización de facttic en GitHub

```bash
git clone https://github.com/coopcycle/coopcycle-web
```

#### Variables de ambiente

Renombrar el archivo `.env.dist` a `.env` y completar los campos:

+ `GOOGLE_API_KEY=xxxxxxxxxx-xxxx_xxxx-xxxxxxxxxxxxxxxxxx`
+ `COOPCYCLE_REGION_LAT_LNG=-34.6089756,-58.379539`
  + Se puede elegir otro par de coordenadas.
+ `COOPCYCLE_LEGACY_TAXES=0`
  + Esta variable corresponde a la utilización de taxes *legacy* o *default* (francia). la deshabilitamos para poder usar las que están cargadas en `taxation.yml` para `ar`.
+ `COOPCYCLE_OSRM_HOST=url-del-servidor-osrm`
  + Mex nos gestionó voluntariamente un servidor OSRM para Argentina.
+ `COOPCYCLE_COUNTRY=ar`
+ `COOPCYCLE_LOCALE=es`
+ `COOPCYCLE_REGION=ar`

Al abrir la plataforma en el navegador (más adelante detallo ese paso), por alguna razón me pide permisos de lectura en un archivo `var/jwt/private.pem`. Quizas esto sea manejado de otra manera en un futuro. De momento le di permisos de lectura a `others` manualmente:

```bash
sudo chmod 604 var/jwt/private.pem
```

#### Permisos

```bash
# Output de los permisos originales del archivo
ls -l var/jwt/private.pem
-rw------- 1 root root 3326 Aug 10 16:42 var/jwt/private.pem
# Output de los permisos del archivo después de chmod
-rw----r-- 1 root root 3326 Aug 10 16:42 var/jwt/private.pem
```

Por alguna razón, en las distribuciones de Linux hay algunos problemas de permisos. Por ejemplo, al clickear en un restaurant de la homepage. Error:

```bash
The stream or file "/var/www/html/var/logs/timing.dev-2020-08-21.log" could not be opened: failed to open stream: Permission denied
```

[Conversación en Slack](https://coopcycle.slack.com/archives/C4UT4DGQ3/p1598023297001900)

Workaround:

```bash
docker-compose exec php chown -R www-data var/logs
```

#### Inicialización

```bash
make install
```

Este script de `Makefile` se utiliza para:

+ Crear esquemas de la base de datos
+ Instanciar la demo
+ Creación de fixtures
+ Correr migraciones
+ Descargar archivo `pbf` de `coopcycle.org/osm/paris-france.osm.pbf` para OpenStreetMaps (*)
+ Correr tests
+ Y otras acciones más...

> (*) _Será necesario editar éste archivo para tomar información de argentina para la instancia de osrm_

Al finalizar, podremos visitar `localhost` e ingresar a la plataforma. Deberíamos visualizar restaurants en el mapa.

---

### Cuentas de prueba

A continuación se detallan instrucciones e información esencial para configurar los parámetros obligatorios de la plataforma.

#### Administración

Acceso a todas las funciones de la plataforma, incluso restaurants, edición de su configuración, menú y productos.

+ **cuenta:** `admin`
+ **password:** `admin`

#### Restaurant

Acceso a un restaurant, conexión con el medio de pagos de la plataforma, edición de menú y productos.

+ **cuenta:** `resto_xx`
+ **password:** `resto_xx`

> Reemplazar `xx` por un número del `1` al `50`, correspondiente a los 50 restaurants de prueba cargados.

#### Tienda

Acceso a tienda, conexión con el medio de pagos de la plataforma, edición de catálogo y productos.

+ **cuenta:** `store_xx`
+ **password:** `store_xx`

> Reemplazar `xx` por un número del `1` al `25`, correspondiente a los 25 restaurants de prueba cargados.

#### Rider

Acceso a mi información personal, pedidos asignados, direcciones, entregas y seguimiento de tareas.

+ **cuenta:** `bot_xx`
+ **password:** `bot_xx`

> Reemplazar `xx` por un número del `1` al `50`, correspondiente a los 50 riders de prueba cargados.

---

### Configuración de plataforma

Barra de navegación

![navbar-conf](public/navbar-conf.png)

En la barra de navegación clickear en **Configuración**, luego **Ajustes**.
