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

###Next Command Bus Translator

You would then pass the command to the command bus
```php
$command = new ChangeUserEmail('978857ad-5f6f-45a5-b0d6-d3f8d817662b','simon@smoothphp.com');
$this->commandBus->execute($command);
```

The command bus then needs to find the handler


