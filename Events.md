# Events

Events are the for ES applications. To make live easier we have a guide for creating them


## Rules
- Events must implement the ```SmoothPhp\Contracts\EventSourcing\Event``` interface
- Events must be Serializable by implementing ```SmoothPhp\Contracts\Serialization\Serializable```
- Events should have the aggregate id 
- Events should record some changed at time. 
- Events names should be past tense
- Events should contain the aggregate name. (If you convert the event name to lower case and add spaces it should make sense. )


## Example

```php
final class UserAmendedName implements Serializable, Event
{
    public function __construct(UserId $userId, Name $name, DateTime $amendedAt)
    {
        $this->userId = $userId;
        $this->name = $name;
        $this->amendedAt = $amendedAt;
    }
 
    public function getUserId()
    {
        return $this->userId;
    }
    
    public function getName()
    {
        return $this->name;
    }
    
    public function getAmendedAt()
    {
        return $this->amendedAt;
    }
    /**
     * @param array $data
     * @return mixed The object instance
     */
    public static function deserialize(array $data)
    {
        return new static(new UserId($data['user_id']),
                          Name::deserialize($data['name']),
                          DateTime::deserialize($data['amended_at']));
    }
    /**
     * @return array
     */
    public function serialize()
    {
        return [
            'user_id'    => (string)$this->userId,
            'name'       => $this->name->serialize(),
            'amended_at' => $this->amendedAt->serialize()
        ];
    }
}
```
