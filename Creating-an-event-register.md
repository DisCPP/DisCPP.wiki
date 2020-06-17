# Using an event register
Like before with the commands, the more events you have, the more main gets cluttered, luckily yet again we have another solution: the event register!

* Create a header file called event_register.h
```cpp
#ifndef INTEXISTYS_BOT_EVENT_REGISTER_H
#define INTEXISTYS_BOT_EVENT_REGISTER_H

namespace Intexistys_Bot {
    namespace Register {
        void RegisterEvents();
    }
}

#endif
```
* Create a source file called event_register.cpp
```cpp
#include <Events/EventRegister.h>
#include <EventReady.h>
#include <EventGuildCreate.h>

void Intexistys_Bot::Register::RegisterEvents() {
	EventReady().RegisterEventReady();
	EventGuildCreate().RegisterEventGuildCreate();
}
```
* Now you can have events in separate files to cleanup your source code.