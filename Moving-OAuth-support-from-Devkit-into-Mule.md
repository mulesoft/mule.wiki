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




