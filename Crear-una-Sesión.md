Es requerido que por cada usuario exista una sesión distinta. Para lo que la aplicación se comunicara con el servidor obteniendo una sesión controlada por medio cookies. de la cual se capturara el [**token de seguridad**](https://github.com/ajenjo/ajenjo-server/wiki/Token-de-Seguridad) asociada al usuario.

![Modelo, control de sesión.](./ajenjo-service.png)

Inicializar Sesión
------------------

Para crear una sesión creamos un objecto `ajenjo` dentro del namespace `ajenjo`.

```php
use \ajenjo\ajenjo;

$session = new ajenjo();
```

Esto generare de forma inmediata la sesión dentro del navegador del usuario. Esta usa una cookie de nombre `b_session_ajenjo`.

Ver el estado de la Sesión
--------------------------

Capturamos desde el momento en que creamos la nueva sesión el registro completo del estado actual de la misma. Obteniendo toda la información de [`/api/status`](https://github.com/ajenjo/ajenjo-server/wiki/Status-Session).

Y esta se puede acceder desde `$session->data_session->body` con todo el [estado de la sesión](https://github.com/ajenjo/ajenjo-server/wiki/Status-Session) actual.

Ejemplo:
```php
$session = new \ajenjo\ajenjo();
var_dump($session->data_session->body
```

Response

```html
object(stdClass)#177 (1) {
  ["login"]=>
  bool(false)
}
```

