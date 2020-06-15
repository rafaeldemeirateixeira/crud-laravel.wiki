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

use Vendor\Package\{ClassA, ClassB, ClassC};
use Vendor\Package\SomeNamespace\ClassD;
use Vendor\Package\AnotherNamespace\ClassE as E;

/**
 * FooBar is an example class.
 */
class FooBar
{
    // ... additional PHP code ...
}
```

## Defining Classes
```php
<?php

// ...

class ClassName extends ParentClass implements
    \ArrayAccess,
    \Countable,
    \Serializable
{
    // constants, properties, methods
}

```