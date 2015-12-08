DynaCode uses Daemons to perform background tasks. Because this can often be a great feature to have, DynaCode offers the ability to use Daemons to developers.

Daemons can configure themselves to receive events that are shipped to applications and can act on that however they wish. Of course, Daemons can also start timers or schedule events using the application scheduler.

The [[Application]] class uses a `mixin` on the `MDaemon` class. This class provides the core functions for registering, removing and shipping to daemon services.

--TODO
