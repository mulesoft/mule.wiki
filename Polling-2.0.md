Jira: http://www.mulesoft.org/jira/browse/MULE-6872

Forum discussion: http://forum.mulesoft.org/mulesoft/topics/_3_5_m1_mule_polling_improvements

# Motivation

The main motivation of this feature is to generate a Management service of polls and make of poll the unique way to do polling in mule.

# Uses cases

 
1. As a user, I want to execute a given flow :(every hour regardless of the day/week, on Monday, Weds, Friday at 12 AM, Every 5 minutes)
2. As a user, I want to be able to try out my poll: (I do not have to wait for the next poll to execute (which may be a day away) to test what will happen, I do not get confused about what is happening because polls continue to execute while I'm trying to debug what is happening)
3. As a user, I want to be able to test my poll: (I want to run a unit test that executes a poll, I want to start a test without having polls running.)
4. As an extension developer, I want better APIs to start, stop and execute polls.
5. As a user, I want to prevent poll executions from executing concurrently
6. As an extension developer I want to change the polling strategy on runtime
7. As an extension developer I want to start/stop/run my polls
8. As an extension developer I want to enrich with notifications of the poll execution.


# Design


## Mule API to support extension developer's features.

Nowadays we don't have a mule API in order to manage the polls, this implies that are features that we cannot perform or are hard to develop.


### Create an Executable Message source

Message sources cannot be executed today. We create a new type

```java
public interface ExecutableMessageSource extends MessageSource
{
    void execute() throws MuleException;
}

```


### The Scheduler knows when to execute the receiver and for whom.

```java
/**
 * <p>
 * A PollScheduler is in charge of schedule a task for a poll element.
 * </p>
 * <p>
 * The {@link org.mule.api.lifecycle.Startable#start()} method must start the scheduler which implies executing tasks
 * based on a {@link SchedulingStrategy}
 * </p>
 * <p>
 * The {@link org.mule.api.lifecycle.Stoppable#stop()} method ends up finishing all the scheduled tasks
 * </p>
 */
public interface PollScheduler extends Stoppable, Startable
{

    /**
     * <p>
     * Executes a Scheduler Task. The timing of when it is executed depends on the PollScheduler implementation.
     * </p>
     *
     * @throws MuleException In case the execution fails
     */
    void execute() throws MuleException;
}
```

```java
public interface SchedulerFactoryPostProcessor
{
      Scheduler process(Scheduler scheduler);
}
```


#### Usage

##### Starting/running/stopping polls.

Covered scenarios:

1. I do not have to wait for the next poll to execute (which may be a day away) to test what will happen
2. As an extension developer, I want better APIs to start, stop and execute polls.
3. As an extension developer I want to change the polling strategy on runtime
4. As an extension user I want to start/stop/run my polls

```java

public class MyPollingService extends AbstractService implements PollingService {

 public void executePoll(String appName, final String flowName) throws MuleException
    {
        MuleContext context = getContext(appName);
        
              Collection<FlowConstruct> flowConstructs = context.getRegistry().lookupFlowConstructs();
        for (FlowConstruct flowConstruct : flowConstructs ){
            Flow flow = (Flow) flowConstruct;
            MessageSource source = flow.lookupSourceFor("polling");
            if ( source instanceof ExecutableMessageSource ){
                ((Stoppable) source).execute();
            }
        }
    }
}

```


#### Starting with the polls disabled

1. I do not get confused about what is happening because polls continue to execute while I'm trying to debug what is happening
2. I want to start a test without having polls running.
3. As an extension developer I want to change the polling strategy on runtime
4. As an extension developer I want to enrich with notifications of the poll execution.

Solution: I can hook an Interceptor to the PollManager that Wraps the implementation of the Scheduler and avoids starting the scheduler at start().


```java
public class BoostrapExtension implements SchedulerFactoryPostProcessor
{

    @Override
    public Scheduler process(final Scheduler scheduler)
    {
        return new Scheduler()
        {
            @Override
            public void execute() throws MuleException
            {
                scheduler.execute();
            }

            @Override
            public void start() throws MuleException
            {
                // Do Nothing
            }

            @Override
            public void stop() throws MuleException
            {
                // Do Nothing
            }
        };
    }

  
}
```

### Pros

1. Simplifies Stopping/Starting and executing Poll elements
2. The PollManager allows hooks based on usage and not redefinition (an example of this is the EndpointFactory)
3. Simplifies the way we can run a scheduler
4. Eliminates internally poll as an inbound endpoint.
5. Allows poll to receive different scheduling strategies


### Cons

1. Multitenant Apps in mule must not have a source inside the polls

## XML definition for final users

The new implementation of poll allows users to inject the polling strategy.

### The default implementation to support backward compatibility:

```xml

<flow name="test">
   <poll frequency="1000">
       <!-- message source here -->
   </poll>

</flow>
```

### Now the message source is optional so the following is acceptable

```xml

<flow name="test">
   <poll frequency="1000"/>
   <mp>
</flow>
```

### Setting the collision strategy

If the poll needs to be executed but it haven't finished what should we do?

```xml

<flow name="test">
   <poll>
     <schedulers:simple frequency="" collision-strategy="parallel/queue/ignore"/>
   </poll>
   <mp>
</flow>
```

parallel: Execute polls in parallel (if it is already running then trigger the event in parallel)
queue: If the poll is running queue the next event.
ignore: if the poll is running ignore the incoming event.

### Injecting polling strategy by using the quartz module:

Now the quartz module will allow users to define a polling strategy that can be used by poll, and deprecate the quartz inbound endpoint.

```xml

<flow name="test">
   <poll>
     <schedulers:cron expression="" collision-strategy="parallel/queue/ignore"/>
       <!-- message source here -->
   </poll>

</flow>
```

### Using new improved mule polling strategy:


```xml

<flow name="test">
   <poll>
     <polling-strategy frequency="" />
       <!-- message source here -->
   </poll>

</flow>
```

### Defining your own polling strategy

Users can create a bean that defines the polling strategy:

```xml

<spring:bean name="customPollingStrategy" class="org.mule.mine.MyPollingStrategyDefinition">
     <!-- Attributes if needed -->
</spring:bean>

<flow name="test">
   <poll >
       <schedulers:custom-polling-strategy ref="customPollingStrategy"/>
       <!-- message source here -->
   </poll>

</flow>
```

## Migration impact

From the API perspective: We will probably deprecate some clases for poll and we are not going to support them anymore, I consider that is a minor risk if we provide better interfaces and remove legacy code (like the usage of Spi)

From the XML perspective: There is no migration guide, we support backward compatibility.


## Risk

This is a risky feature. A lot of refactoring regarding poll management/polling receivers. We need to consider this a refactoring feature that will add some new functionalities.

## Documentation impact

We need to document best practices on how to define a strategy, new poll features, new quartz feature. And deprecation of existing elements.

## Other products impact.

1. We need to define the UI for Studio. (just to provide a better UI for poll and improve usability)
2. CH needs to change the current poll functionality for Multitenancy (low effort)
3. Munit will allow to run polls and stop them without hacking spring (decrease maintenance effort)

## Changes thought for the future

These are changes for the future. Might be done or not.

1. Implement a SchedulerManager so we simplify the interface to stop/start/run sources 
2. Create a ScheduledMessageSource that extends from ExecutableMessageSource that will allow users to change the scheduler implementation on runtime.
3. Create a trigger xml element that will substitute the poll element.

 