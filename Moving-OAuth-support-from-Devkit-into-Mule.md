# Motivation

As for version 3.4.0, a lot of common logic such as OAuth support, connection management, retry interceptors, version checking, etc, is generated and packaged for every single connector. This leads to the following issues:

* Any bugfix, improvement, compatibility change, etc. requires to republish all connectors. Mule and Devkit releases become tightly coupled.
* Backwards compatibility between Mule and Devkit generated extensions becomes hard to impossible in some cases
* There's no way to have centralized control for the resources that Devkit generated extensions use.

# Proposed solution

To move all OAuth1 and OAuth2 support logic from the connectors into the ESB. This is not about creating a mule OAuth client class nor about reimplementing mule solution for that (unless not right now). This is merely about moving that logic into the ESB so that we have a tighter control over it without depending on connector releases.

Moving the connection management code and actually adding a centralized control for the connectors resources is out of the scope of this story.

## Where will code live now?

Some part of that code will be moved to the mule-commons project. Mainly the classes/interfaces which do not have any dependency to Mule API components. Examples of components moved here are:

* OAuthState
* OAuthParameter
* ConnectionException
* ConnectionExceptionCode
* UnableToAcquireConnectionException
* UnableToReleaseConnectionException
* NotAuthorizedException
* Etc

Most of the code though will be moved to the devkit-support module. This module will contain:

All the static components that are currently shipped with the connectors. By static component I mean all the components which code doesn't vary between connectors other that by the package name. Examples: DefaultHttpCallbackAdapter, FetchAccessTokenMessageProcessor, ProcessTemplate, etc.
* Base classes for all common components. Some components like the OAuth2Manager, the pool ObjectFactory, the Authorize message processor, etc. For these type of component, base abstract classes which contain most of the logic are provided. Devkit will no longer generate classes that carry all of that logic but will simply extends those classes and will implement abstract methods to fill in the blanks (very classic implementation of the Template design pattern)
* Devkit will still be in charge of generating docs and XSD.

## Code Changes

Since right now there's no code reuse between connectors but merely code that is generated over and over, the connector's generated code contains specific downcasts and strict type couplings on its code. In order to move that code into the ESB in such a way of making it reusable, it becomes necessary to introduce some interfaces that connectors can use in order to interact with the ESB code. These interfaces are:

* OAuth1Connector
* OAuth2Connector
* OAuth1Adapter
* OAuth2Adapter

Devkit generated classes will implement these accordingly in order to interact with the ESB in a decoupled way.

## Backwards compatibility

### What happens if I try to use a 3.4.0 (or lower) connector with Mule 3.5.0?

Nothing. It works perfectly. Your 3.4.0 (or lower) extensions carry all of their code and they have no hook whatsoever to Mule. So they will keep working and they simply don't know about Mule's new capabilities. They won't be able to leverage any enhancements on the Mule either.

### What happens if I try to use a 3.5.0 (or higher) connector with Mule 3.4.0 (or lower)?

It won't work. First of all, all 3.5.0 connectors should specify 3.5 as the minimum compatible version so the connector should fail at start time. Forward compatibility will not be supported

### Special case: OAuthState family of classes



