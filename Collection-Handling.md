Jira: http://www.mulesoft.org/jira/browse/MULE-6894, http://www.mulesoft.org/jira/browse/MULE-6896

Forum discussion: 

# Motivation / Context

Collection handling in mule has always been a problem in terms of usability and behaviour. With the introduction of foreach we simplified a lot of use cases but still there are several other use cases that weren't resolved.
 
We now face the need of handling messages in mule that contain a collection of items. In some cases they can be processed independently but in other cases they must be treated as whole for instance to create a summary of the result of processing each record or to execute operations on the whole initial collection or a subset of the initial collection. Sometimes we need to treat collections as a whole and by item in the same flow. Examples of this operations are splitting items in different collections or removing duplicate items.

We also need to simplify error handling for these kind of data integration use cases. Something desirable is that while processing items, in case there is an error, we can continue processing the remaining items instead of stopping everything.

One other aspect that we need to solve is how to handle collection with thousands (or millions) of elements which potentially won't fit into memory. So we need to add the capability to stream collection items during message processing.


# Uses cases

As a SaaS developer I need to be able to retrieve a list, probably really big (collection streaming), of items from a provider, enrich each item and based on the enrichment split items in two different collections (collection splitting). After that, every X items I need to execute a bulk operation (items aggregation). At the end I need a summary of which record were correctly processed and which of them failed (per item error handling).

# Design

In order to solve this problem we want to create a new set of scopes and each of them will execute a different operation over the collection.
For all of this scopes:
- Input is a payload with a collection or a streaming collection.
- Output is a streaming collection. An streaming collection will be a regular iterable / iterator (TBD) from the user perspective. (collection streaming)
- Output contains an Iterator of Record<T> were T is the actual input collection item. Class record will keep track of the actual item and the state (recordVars) related to that item.
- All the scopes will execute child message processors on demand for handling collection streaming. This means that next message processor after the scope will iterate over the collection items, and on demand, each item will be executed through the scope. (collection streaming)
- After processing an item through one of these scopes we will have the result as payload. This elements will also add state to the record which can be an ignore flag or a failed flag. Ignore flag indicate that an item was filtered out. Failed flag will indicate there was an error processing the item. The idea around this is to simplify summary creation at the end of the flow so we know exactly what happend with each of the items. Default behaviour will remain as in any other mule scope but we are going to provide a configuration option to enable this behaviour.
- Each scope understands OOTB the state of an item (value, ignore, fail) and will skip or process them accordingly (per item error handling).
- This functionality will initially go in a separate module which name it's still TBD. Tentative name is collection handling

Collection Operations (names may change):
* Foraech: For each item do something. Similar to current foreach, but streams results.
* Split: Split collection items in sub-collections
* Summarise: Creates a summarisation of the result of each record processing

# Configuration

## Collection foreach

This component will allow to do something for every item inside the payload collection. i.e.: for each salesforce account I need to verify if it exists or not in google as a contact.

```xml
<cs:foreach>
   <google-contacts:insert/>
</cs:foreach>
```
Input:
* Collection payload (collection, array, iterable, iterator, etc)
* Collection Record<Payload> (collection, array, iterable, iterator, etc)
Output:
* Iterator of Record<Payload>.

Behaviour:
* Child message processors will be executed for each item in the collection.
* The result of executing those message processors for each item is the result value stored in the output collection.

```xml
<cs:foreach onFailureContinue="true">
   <google:contacts-insert/>
</cs:foreach>
```

**onFailureContinue attribute:** if true then processing will continue regardless there is an error for a particular item. If false (default value) then during an error execution stops and exception strategy is called. 

**Data associated with each collection item**

We need a mechanism to hold data related to each payload item. This is required in order to store result of operations executed per item basis and then be able to use that data in other mule components. This is the case were we want to split a collection of items base on the existence or not of this item in an external system.

```xml
<cs:foreach>
   <enricher target="recordVars['exists']">
       <google:contacts-insert/>
   </enricher>
</cs:foreach>
```

recordVars is a variable context created by collection handling module that allow to maintain state for each item inside a collection. Every time the item is in context as the payload users will be able to access that data.

**Why not to use MuleMessageCollection and store each item state in flow vars:** Using MuleMessageCollection has several disadvantages:
* After a collection operation it would not be clear what is the content of the payload. It has been proved by the use of the foreach that having a payload with a collection of items as output it's much simple to understand by the suer.
* Message aggregation: If the result payload must be a MuleMessageCollection then it's not clear what would happen with the flowVars defined inside the scope. Should all of them be maintained?. What happens when you define the same var for two different items?. What happens with the root message flow vars? Should them be present in the MuleMessage inside the collection operation?.
* MuleMessage access inside MuleMessageCollection: It's not possible for some components (i.e: MEL) to access message parts (flowVars, inbound and outbound properties, etc) of a MuleMessage inside a MuleMessageCollection

## Collection splitting

This component will allow to split a collection into different collections and do different processing for each of them. i.e.: I want to split salesforce account in those which already exists as google contacts and those which don't. Then for those which already exists I want to group them together in groups of 100 and do a  bulk contact update and for those which don't exists I want to group them together in groups of 100 and do a bulk contact insert

```xml
<cs:split-collection>
   <cs:split-condition when="recordVars['exists']"" batchSize="100">
      <google-contacts:bulk-update/>
   </cs:split-condition>
   <cs:default-condition batchSize="100">
      <google-contacts:bulk-insert/>   
   </cs:default-condition>
</cs:split-collection>
```

**batchSize attribute:** Defines the maximum amount of elements to process through the child MPs of each condition. Default value is infinite.

Input:
* Collection payload (collection, array, iterable, iterator, etc)
* Collection Record<Payload> (collection, array, iterable, iterator, etc)
Output:
* Iterator of Record<Payload>.

Behaviour:
* For each item in the input collection the expression of the split-condition will be evaluated. Once there's a condition matching then that item is stored in the sub-collection of that split-condition and no other condition will be evaluated.
* Once an item is stored in one of the sub-collection, if that collection has batchSize items, then that sub-collection is executed through the child message processors of the split-condition element.
* The result of executing those message processors for each item is the result value stored in the output collection.
* The result of the complete execution of the split-collection element has exactly the same amount of items as the input collection.


Collection splitting will allow to split the result of a collection operation base on the execution. For that we are going to create specific condition elements inside collection splitter for success, ignored and failed items.

```xml
<cs:split-collection>
   <cs:ignored-item-condition>
      <custom-processor class="org.mule.example.CreateIngoredItemsSummary"/>
   </cs:ignored-item-condition>
   <cs:failed-item-condition>
      <custom-processor class="org.mule.example.CreateFailedItemsSummary"/>
   </cs:failed-item-condition>
   <cs:successful-item-condition>
      <custom-processor class="org.mule.example.CreateSuccessfulItemsSummary"/>
   </cs:successful-item-condition>
</cs:split-collection>
```

## Collection summarise

This component will get a collection of items and will generate a summary object containing the result of each record.

```xml
<cs:summarise recordSummaryId="#['Salesforce to magento sync for client ' + flowVars['clientId'] + ' executed ' + flowVars['executionDate']]" 
 recordId="recordVars['id']" 
 recordStatus="recordVars['status']" 
 recordStatusDescription="recordVars['statusDescription']"/>
```

**recordId** expression for identifying the record. Default value is _recordVars['id']_. This expression must return a not null value.

**recordStatus** expression for getting the status of the record. Default value is _recordVars['status']_. This expression must return a not null value.

**recordStatusDescription** expression for getting a description for the status of the record. Default value is _recordVars['statusDescription']_. This expression can return a null value.

**recordSummaryId** expression for identifying the record set. Default value is _flowVars['recordSetId']_. This expression must return a not null value.

Input:
* Collection payload (collection, array, iterable, iterator, etc)
* Collection Record<Payload> (collection, array, iterable, iterator, etc)
Output:
* A RecordSetSummary.

```java
public interface RecordSetSummary extends Iterator<RecordSummary>
{
    boolean hasNext();
    RecordSummary next();
    String getRecordSetId();
    int getNumberOfFailedRecords();
    int getNumberOfIgnoredRecords();
    int getNumberOfSuccessfulRecords();
}
```
**Why RecordSetSummary implements Iterator** This allows to use any other collection handling mule component after the reduce element. It also allows to support streaming in the same way the other components do. If we process 1TB of data then it's reasonable to think that the summary may by 1GB of data.

```java
public class RecordSummary
{
    public String getId();
    public String getStatus()
    public String getStatusDescription()
    public Map<String, Object> getRecordVars()
}
```

**Example of inner MPs inside cs:reduce**

```xml
<cs:summarise recordSummaryId="#['Salesforce to magento sync for client ' + flowVars['clientId'] + ' executed ' + flowVars['executionDate']]" recordId="recordVars['id']" recordStatus['status'] recordStatusDescription="['statusDescription']">
   <expression-component>recordVars['clientEmailAddress'] = payload['emailAddress']</expression-component>
</cs:summarise>
```

**Record var clientEmailAddress will be available in the summary**


Behaviour:
* Creates a RecordSetSummary and sets the RecordSetSummary.recordSetId value using the configured expression. 
* For each item in the input collection it creates a RecordSummary with the values of the configured expressions + the recordVars values.
* MPs defined inside cs:reduce will be executed for each record but the result payload will be discarded. Still this MPs can be useful for adding new recordVars to the record.

**Sample use case: I want to create a CSV summary of the individual results - list every ID and the status OR list every error, the ID, and the status**

```xml
<!-- for each record the user already created a recordVar id, status and statusDescription so there's no need to configure them explicitly -->
<cs:summarise recordSummaryId="#['Salesforce to magento sync for client ' + flowVars['clientId'] + ' executed ' + flowVars['executionDate']]"/>
<foreach>
   <logger message="Record with id #[payload.id] has status #[payload.status] and status description is #[payload.statusDescription]"/>
</foreach>
<!-- payload here contains a ResultSetSummary -->
```

**Sample use case: I want to create an email summary of the high level results - 100 records processed, 10 were errors**

```xml
<!-- for each record the user already created a recordVar id, status and statusDescription so there's no need to configure them explicitly -->
<cs:summarise recordSummaryId="#['Salesforce to magento sync for client ' + flowVars['clientId'] + ' executed ' + flowVars['executionDate']]"/>
<!-- payload here contains a ResultSetSummary which contains the count of failed records, ignored records and successful records -->
<logger message="Number of records successful processed #[payload.numberOfSuccessfulRecords"], number of failed records #[payload.numberOfFailedRecords]"/>
```
# Risks

* Need to think clearly how to integrate this changes with Foreach and spliter aggregator to avoid breaking backward compatibility and making them work nice together
* Unforeseen issues may appear while implementing streaming capabilities

# Mule Studio Impact

Requires changes in studio to support this new module. Mockups will be created an attached to spec.

# MMC Impact

Initially no impact. May require changes to add monitoring if we want to adapt this approach for batch processing

# CH Impact

Initially no impact. May require changes to add monitoring if we want to adapt this approach for batch processing

# Service Registry Impact

No impact

# Migration Impact

No impact yet. Changes may be required after analysing foreach and splitter aggregator integration

# Documentation Impact

Requires a new documentation section for this module.