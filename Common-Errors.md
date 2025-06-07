## The request was aborted: Could not create SSL/TLS secure channel.
If you have an issue with talking to the server you can try setting the Security Protocol.

```cs
ServicePointManager.SecurityProtocol = SecurityProtocolType.Tls12;
```