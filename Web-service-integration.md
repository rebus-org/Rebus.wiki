One scenario where Rebus (and NServiceBus, MassTransit, etc for that matter) really shines, is when your application wants to communicate with an external web service.

## Why is that?

Because usually web services work by _letting you communicate directly with them_, possibly using some form of HTTP transport (hence the "web" in web services), using either SOAP or REST as a protocol. I.e. there's no kind of middleware involved, you're directly requesting stuff from some external party.

The crux is that communicating directly with an external party _imposes their availability and reliability problems on you_! So, if there's a hiccup somewhere, either on the internet or on their end, then you have a problem as well...

## How can Rebus solve that?

By following a rule, where all communication with external parties is done through a Rebus service using request/response messaging, you can benefit from [[automatic retries and error handling]]. This means that if there's a hiccup somewhere, then the automatic retries will most likely ensure that the request succeeds - and if it doesn't (if the external party is just plain down), then the request will be moved to the service's error queue, allowing you to retry the message some time in the future.