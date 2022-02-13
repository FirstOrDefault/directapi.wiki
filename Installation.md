## How do I get started?
To get started with DirectApi, first install it with [composer](https://getcomposer.org)
```bash
composer require avametix/directapi
```

Then open the PHP file you want to use it in and start with
```PHP
<?php

// Other use declarations

use Avametix\DirectApi;

// ...
```

Proceed by configuring an instance
```PHP
// ...

$instance = new DirectApi('da.domain.io', 'username', 'password');

// ...
```
Now you're all set to use any API command you can think of!
