
- [Overview](#overview)
- [Commands](#commands)
- [Command Bus Translator](#translator)
- [Command Bus Resolver](#resolver)
- [Command Handlers](#handlers)


<a name="overview"></a>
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
#### Simple Example

Command
```php
 class ExampleCommand extends SmoothPhp\CommandBus\BaseCommand
 {
     public function __construct($exampleField)
     {
         $this->exampleField = $exampleField;
     } 
  
     public function getExampleField()
     {
         return $this->exampleField;
     }
 }
 ```
 Command Handler
 ```php
 class ExampleCommandHandler
 {
     /**
      * @param ExampleCommand $exampleCommand
      */
     public function handle(ExampleCommand $exampleCommand)
     {
         var_dump($exampleCommand->getExampleField());
     }
 }
 ```
 Command Bus (the glue)
 ```php
 $commandTranslator = new  SmoothPhp\CommandBus\SimpleCommandTranslator();
 $handlerResolver = SmoothPhp\CommandBus\SimpleCommandHandlerResolver();
 
 $commandBus = new SmoothPhp\CommandBus\SimpleCommandBus($commandTranslator,$handlerResolver);
 
 $commandBus->execute(new ExampleCommand('Hello World'));
```
<a name="commands"></a>
# Commands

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

<a name="translator"></a>
#Command Bus Translator

Once the command bus has received the command it needs to word out were to find the handler. 

```php
interface CommandTranslator
{
    /**
     * @param mixed $command
     * @return string
     */
    public function toCommandHandler($command);
}
```

The command bus relies on a implementation of the CommandTranslator interface. Which simple takes the command and works out the name of the handler class.


### Simplest Method

We provide the simplest method which suffix the command class name with 'Handler' ```SmoothPhp\CommandBus\SimpleCommandTranslator```

```        $handler = get_class($command) . 'Handler'```

e.g. Amce\Members\ChangeUserEmail -> Amce\Members\ChangeUserEmailHandler 


You are free to change the translator to build more complex methods of translation


<a name="resolver"></a>
# Handler Resolving

The handler resolver takes the name of the handler from the [command bus translator]() and builds an instance of it. 
```php
interface CommandHandlerResolver
{
    /**
     * @param string $className     The command handler
     * @return mixed                The command handler
     */
    public function make($className);
}
```

The command bus relies on a implementation of the CommandHandlerResolver interface. Which simple takes the handlers name and build an instance of it. 

This is a perfect place for a Inversion of control (IoC) container to build an instance. There are loads of good IoC containers in the PHP world to choose so we have not chosen one.


### Simplest Method

We Have provided a very simple handler build but this is mainly for demonstrates as it lakes any ability for dependency injection. ```SmoothPhp\CommandBus\SimpleCommandHandlerResolver```

```php
public function make($className){
    return new $className;
}
```

<a name="handlers"></a>
# Command Handlers

Command handlers are where you can load in the dependancies you need to perform a change to an aggregate. All handlers will have at least the aggregates repository injected. 

```php
final class StartCompanyTrailHandler
{
    public function __construct(SubscriptionRepository $subscriptionRepository, CardPaymentGateWay $cardPaymentGateWay)
    {
        $this->subscriptionRepository = $subscriptionRepository;
        $this->cardPaymentGateWay = $cardPaymentGateWay;
    }
    public function handle(StartCompanyTrail $command)
    {
        $subscription = Subscription::startTrail(new SubscriptionId($command->getSubscriptionId()),
                                                 new CompanyId($command->getCompanyId()),
                                                 $this->cardPaymentGateWay);
        $this->subscriptionRepository->save($subscription);
    }
}
```
