# PHP Coding Style Guide
Here are some standard guidelines for coding PHP projects. Some examples of this content are:

## The header PHP file
```php
<?php

/**
 * This file contains an example of coding styles.
 */

declare(strict_types=1);

namespace Vendor\Package;

use Vendor\Package\ClassA
use Vendor\Package\SomeNamespace\ClassB;
use Vendor\Package\AnotherNamespace\ClassC;
```

## Defining Classes
```php
<?php

// ...

/**
 * FooBar is an example class.
 */
class Foo extends Bar implements FooInterface
{
    // constants, properties, methods
}

```