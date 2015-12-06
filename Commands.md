#Command Bus Overview

The Command bus is a simple concept for requesting your application to perform an operation. The bus takes your request and make sure that is goes to where it needs to.

Commands go into the command bus. The command bus hands it off to a handler and then handler does the job. The command represents a method/use case your application performs.

The command bus makes up a key part of CQRS acting as the UI interface to the domain. The beauty is commands can be fired from many different transport layers (http/command line/api/event listener).

To Learn more about command bus
 - [Shawn McCool Command Bus Overview](http://shawnmc.cool/command-bus)
 - [Matthias Noback Responsibilities of the command bus](http://php-and-symfony.matthiasnoback.nl/2015/01/responsibilities-of-the-command-bus/)
 - [Laravel Command Bus Docs Intro](http://laravel.com/docs/5.0/bus#introduction)


### Stand Alone Install

```
composer require smoothphp/commandbus
```

# Command Bus Command

The command should be a immutable DTO data transfer objected used to provide the input required for a operation to function. 
Lets take the example user changing email address.

```php
class ChangeUserEmail extends SmoothPhp\CommandBus\BaseCommand
{
    protected $userId;
    protected $email;

    public function __construct($userId, $email)
    {
        $this->userId = $userId;
        $this->email = $email;
    }

    public function getUserId()
    {
        return $this->userId;
    }

    public function getEmail()
    {
        return $this->email;
    }
}

```

###Key Points

- Commands are simple DTO and are [immutable](https://en.wikipedia.org/wiki/Immutable_object)
- The command extends our BaseCommand this will come in use later for auditing etc. The BaseCommand assigns a command with a UUID
- Only primitive types are used. int/float/bool/string (PHP7 get in) this means the command has no dependency's on value objects. 


You would then pass the command to the command bus
```php
$command = new ChangeUserEmail('978857ad-5f6f-45a5-b0d6-d3f8d817662b','simon@smoothphp.com');
$this->commandBus->execute($command);
```

The command bus then needs to find the handler

###Command Bus Translator


