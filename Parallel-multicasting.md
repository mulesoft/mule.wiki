Jiras:

* https://www.mulesoft.org/jira/browse/MULE-6432
* https://www.mulesoft.org/jira/browse/MULE-6889

Forum discussion: TBD

# Motivation / Context

Mule implements Multicasting through the <all> router. Basically, this router has a list of different routes and sends a different copy of the current mule message through each one of them. This is done sequentially which is fine in some use cases but inneficient in some others. Functionality needs to be added so that all routes can be executed in parallel.

# Uses cases

* As a developer, I want to be able to multicast a message in parallel. The thread executing the flow that owns the router should wait until all routes finish.
* As a developer, I want to be able to configure a timeout for routes taking too long. This feature can also apply to the non-parallel mode.
* As a developer, I want the <all> router to keep its current behaviour by default
* As a developer, I want and exception to be thrown if one of the routes fail.

# Behaviour

If configured as parallel, the router will execute all routes concurrently. The thread executing the flow that owns the router will wait until all routes complete or time out.

The <all> in non parallel mode (current behaviour) throws an exception upon route failure and does not execute any routes posterior to the one that failed. If there's no failure, results are aggregated into a MessageCollection.

When set in parallel mode, failure in one route will not stop the other ones from being executed, which opens the possiblity to many routes failing. The behaviour in that case will be to aggregate the resulting messages in a MessageCollection as usual, setting each aggregated message's exception payload accordingly. After setting this MessageCollection into the payload, an exception will be thrown.

A new timeout feature will be added to handle cases in which all routes did not completed in time. This is also valuable even if serial mode is being used.

## Differences between Parallel and Serial mode

### Payload side effect

* When in serial mode, changes to the payload performed in route n are visible in route (n+1)
* When in parallel mode, each route has different shallow copies of the original event

### Exception handling

* Serial mode throws exception upon route failure and stops processing
* Parallel mode will process all routes nevertheless, with aggregate the results of all routes into a MuleMessageCollection in which each entry has the ExceptionPayload set accordingly and then will throw an exception.

# Syntax

```xml
<all mode="parallel" timeout="5000">
    <threading-profile maxThreadsActive="5" />
    <flow-ref name="A" />
    <flow-ref name="B" />
    <flow-ref name="C" />
</all>
```

* mode attribute is optional and defaults to serial
* timeout attribute is in milliseconds and defaults to zero. Any value lower or equals to zero means no timeout.
* threading-profile element is optional. If not specified, muleContext.getDefaultThreadingProfile(); will be used

# Risks

Behaviour of the component changes significantly when in parallel mode. This might lead to usability friction.

# Impact

## Studio Impact

Studio needs to update their editors to support this new feature

## DevKit Impact

No impact

## MMC Impact

No impact

## CH Impact

No impact

## Service Registry Impact

No impact

## Migration Impact

No impact since this is a new feature

## Documentation Impact

* Update docs reflecting this new feature
* Update training documents