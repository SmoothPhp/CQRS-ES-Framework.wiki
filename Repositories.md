# Repositories 

- [Overview](#overview)

<a name="overview"></a>
## Overview
Repositories are used to communicate with the event store. Loading aggregates out and saving changes (events). They have a  simple interfaces

```php
interface SubscriptionRepository
{
    /**
     * @param SubscriptionId $id
     * @return Subscription
     */
    public function load($id);

    /**
     * @param AggregateRoot $aggregateRoot
     * @return void
     */
    public function save(\SmoothPhp\Contracts\EventSourcing\AggregateRoot $aggregateRoot);
}
```

Take the opportunity to help yourself and put type hints in the blocks. Load takes a ID Value Object and returns the aggregate. The Save method takes anything that interfaces the AggregateRoot


### Concrete

You also need to build a concrete instance which implements your interface. To make life easier just extend the `SmoothPhp\EventSourcing\EventSourcedRepository` class. There are two abstract getter methods with need to be set correctly

```php
   /**
     * @return string
     */
    protected function getPrefix()
    {
        return 'subscription-';
    }

    /**
     * @return string
     */
    protected function getAggregateType()
    {
        return Subscription::class;
    }
```

Get prefix helps the eventstore by prefixing what ever you said in the aggregate for example `subscription-12312-123-12512`

This helps debugging and filtering by aggregate type in the eventstore. 

`getAggregateType` simply returns the string on the class the repository builds
