#MDaemon Class - Abstract

#### Description
The MDaemon class is an abstract DynaCode class base. Its purpose is to be used as a [[mixin]] on any classes that wish to use [[Daemons]]. By default, only the Application class uses Daemons.

#### Integration
Only some of the MDaemon functions are to be used by the integrating class:
- shipToDaemons
- startDaemons
- stopDaemons

###### shipToDaemons *( event )*
When called, the DynaCode event instance (event) will be passed to every running Daemon on the integrating class.

###### startDaemons
When called, all [[Daemons will start|Daemons#integration]].

###### stopDaemons *( boolean )*
Similar to startDaemons, when this is called all [[Daemons will stop|Daemons#integration]]. The `Daemon.stop` function will be passed the boolean which represents whether or not the parent of the Daemons gracefully closed.

#### Methods
Other than the methods listed above, the MDaemon mixin reveals methods that can be used to register and remove daemons from the integrating class.

###### registerDaemon *(service)*
The service passed must be a class that extends from Daemon. If this is OK, the daemon will be added to the classes registry and will be affected by any calls to 'shipToDaemons'

###### removeDaemon *(name)*
The name passed should be the name of Daemon. By default the name is set in the Daemon class constructor unless overridden.
