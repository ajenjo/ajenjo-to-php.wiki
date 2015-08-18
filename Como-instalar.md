Dentro de nuestro poryeco podemos instalar este complemento usando el siguiente comando.

```bash
$ composer require jondotsoy/ajenjo
```

O modificamos el archivo `composer.json` agregando en el parámetro `require` la dependencia `jondotsoy/ajenjo`.

```json
...
"require": {
    "laravel/framework": "5.0.*",
    "jondotsoy/ajenjo": "^0.2.7"
  },
...
```

y actualizamos nuestras dependencias.

```bash
$ composer update
```