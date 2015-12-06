# Command Bus Command

The command should be a immutable DTO data transfer objected used to provide the input required for a operation to function. 
Lets take the example user changing email address.

```php
class ChangeUserEmail extends SmoothPhp\CommandBus\BaseCommand
{
    /**
     * @var string
     */
    protected $userId;

    /**
     * @var string
     */
    protected $email;
    /**
     * ChangeUserEmail constructor.
     * @param string $userId
     * @param string $email
     */
    public function __construct($userId, $email)
    {
        $this->userId = $userId;
        $this->email = $email;
        parent::__construct();
    }

    /**
     * @return string
     */
    public function getUserId()
    {
        return $this->userId;
    }

    /**
     * @return string
     */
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
```
$command = new ChangeUserEmail(1,'simon@smoothphp.com');
$this->commandBus->execute($command);
```

The command bus then needs to find the handler


