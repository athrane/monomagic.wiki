
# Core mod class

The core mod class is named `Monomagic`.

# Proxy

The core mod class creates a proxy depending on the Minecraft side the mod instantiated on,
e.g. either `client` or `server`.

A proxy is defined by the interface `mm.util.proxy.Proxy`.
The class `mm.util.proxy.DefaultProxy` is the default implementation of the proxy interface.
It contains an internal reference to the actual sided proxy implementation.

The proxy implementation to support client side is `mm.client.proxy.ClientProxy`.
The proxy implementation for the server side is `mm.server.proxy.ServerProxy`.

TODO: Determine if sided class loading works and document it.

# Analytics

The package `mm.util.analytics` contains functionality for analytics.

The interface `Analytics` defines an interface for collection and posting of analytics.
The class `DefaultAnalytics` implements the analytics interface and supports usage of Goggle analytics.





