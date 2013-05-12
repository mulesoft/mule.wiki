## Inbound Endpoints

### Transports with sync request-response implementation.

Used for remoteSync response, applied before sending remoteSync response from destination->origen endpoint by the DefaultReplyToHandler/JmsReplyToHandler

The connector's default response transformer if one is set which is then overritten be responseTransformer's configured on remote endpoint. Connector default is actually set twice!!

* With JMS default response transformer is not required for RepyTo because JMSMessageUtils is used instead

### Transports that use reply-to channel to implement sync request-response

Response Transformer on Inbound Endpoint (Used for sync response, applied before sending cync response from destination endpoint to origen endpoint or client)

Primarily used for custom responseTransformers specified by user, or for response specific transformers e.g. UMOMessageToHttpResponse

This transformation is implemented in DefaultInternalMessageListener after the result (if there if one) is returned.

Response Transformer on a inbound endpoint transforms the response/result from sync message routing before returning result.

* Only works with non-null sync result.
* Does not work with sync implementation that use reply-to channel, e.g. with JMS, transformation happens in ReplyToHandler instead
* Does not work with WS transports due to a bug (MULE-2969)
* Allowed on inbound endpoints on inbound and aysnc-reply routers, but only valid and used on endpoints on inbound router as aysnc-reply endpoints do not have a (sync) response.

## Outbound Endpoints

Primarily required for, and used with, chaining router and nested router's.

Transformation implemented in: DefaultMuleSession.sendEvent(MuleEvent event)

A response Transformer configured on an outbound endpoint transforms the response/result message received from the remote endpoint before returning.

Outbound endpoints response transformers should not use transport response transformer defaults and they only apply for inbound endpoints responses only. For example the http transport has a UMOMessageToHttpResponse transformer which should be used by default for inbound endpoint responses. This same transformer is not required and does not make sense when a http outbound endpoint receives a response from elsewhere. Therefore response transformers on outbound endpoints should only be used for custom response transformers.

This transformation only happens with remoteSync is being used, not when sync is true and remoteSync is false. Conceptually this is because only with remoteSync are we assured that the remote endpoint will process the event synchronously and return a result. I don't think this is completely valid in practice though because I believe this slips the cases where remoteSync is false, but the remote endpoint has sync set on it, or the model/config default is sync. How can the outbound endpoint know is the remoteEndpoint will or won't return a result that needs transforming? Maybe we can test the result for equality with the outbound payload and transform it if it's different?