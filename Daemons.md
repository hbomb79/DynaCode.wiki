DynaCode uses Daemons to perform background tasks. Because this can often be a great feature to have, DynaCode offers the ability to use Daemons to developers.

Daemons can configure themselves to receive events that are shipped to applications and can act on that however they wish. Of course, Daemons can also start timers or schedule events using the application scheduler.

The [[Application|Doc-Application]] class uses a `mixin` on the [[MDaemon|Doc-MDaemon]] class. This class provides the core functions for registering, removing and shipping to daemon services.

### Integration
When an application is started all Daemons on the application instance will be started. This means that the 'start' function on the Daemon will be called. This function could do potentially anything, although usually it is used to start timers or listen for system events.

When the application is stopped, or if it crashes all the 'terminate' function on all Daemons will be called. The terminate function will be passed a boolean, if true the application gracefully closed meaning you can make calls to it and remove any running timers. However if the boolean is false then the application crashed and any calls to its methods may not work and cause cause a full system crash.

### Application
To access the application from the Daemon one can usually use `self.application` within a Daemon function. The application variable is set when the Daemon is started. If you cannot access this variable ensure you have:
- [[Registered the Daemon to an application|Doc-Application#Daemon]]
- Started the application
