Design By Contract (DbC) is a software correctness methodology. It uses preconditions and postconditions to document (or programmatically assert) the change in state caused by a piece of a program. 

### Attributes of Design by Contract philosophy

Classes should specify their invariants: what is true before and after executing any public method.
Methods should specify their pre- and post-conditions: what must be true before and what must be true after their execution, respectively. Pre-conditions may be weakened by subclasses and post-conditions may be strengthened.
The explicit definition of these "assertions" forces the designer to think deeply about what is a requirement of the specification and what is an artifact of a particular implementation. These assertions can and should influence the declaration of "throws" exceptions as well as the throwing of runtime exceptions and try/catch in general.
For example if a method has specified some pre-condition then the failure of that condition is the responsibility of the client of the method. The method should not have to declare a checked exception for that condition, it should not have to test and throw for that condition, and likewise the client should not have to try/catch for that condition.
The client *should* do whatever is necessary to ensure it will meet the pre-conditions. It may do runtime tests or it may assume some condition is satisfied based on its own specification.

### Performance implications
Contract conditions should never be violated during execution of a bug-free program. Contracts are therefore typically only checked in debug mode during software development. Later at production, the contract checks are disabled to maximize performance. This technique is implemented now with Aspect-Oriented Paradigm provided by [Go! AOP framework](http://go.aopphp.com) by adding an aspects that checks extra-condition only for development mode.

## Framework configuration and installation
Framework can be installed via composer. As this tool is mainly designed for development mode, suggest way to install it is by executing a composer `require-dev` command:

```bash
composer require --dev lisachenko/php-deal
```
After that you will get the latest stable version of framework. Next step is to configure the framework by specifying directory for cache. For additional information, see example from [AOP configuration](http://go.aopphp.com/docs/initial-configuration/) page.

Configuration is made with simple PHP code:
```php
use PhpDeal\ContractApplication;

ContractApplication::getInstance()->init(array(
    'debug'    => true,
    'appDir'   => __DIR__,
    'cacheDir' => __DIR__.'/cache/',
));
```

Recommended way to include this file is to add it in the `boostrap` file of your application or framework right after the composer:
```php
// load composer
include __DIR__.'/../vendor/autoload.php';

if (IS_DEVELOPMENT_MODE) { // change this line for you app to detect if mode is development
    // initialize DbC framework
    include_once __DIR__.'/dbc_bootstrap.php';
}
```

Remember, that framework is installed with `--dev` option. This means that it won't be installed for production mode and there can be an error about missing classes. If you know what you are doing, then you can add the framework without `--dev` option.