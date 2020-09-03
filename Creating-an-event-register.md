# Using an event register
Like before with the commands, the more events you have, the more main gets cluttered, luckily yet again we have another solution: the event register!

* Create two header files:

event_register.h
```cpp
#ifndef BOT_EVENT_REGISTER_H
#define BOT_EVENT_REGISTER_H

namespace my_discpp_bot {
    namespace register {
        void RegisterEvents();
    }
}

#endif
```

ready_event.h
```cpp
#ifndef BOT_EVENT_REGISTER_H
#define BOT_EVENT_REGISTER_H

#include <discpp/event_handler.h>
#include <discpp/events/ready_event.h>

namespace my_discpp_bot {
    class ReadyEvent {
    public:
        static RegisterEventReady() {
            discpp::EventHandler<discpp::ReadyEvent>::RegisterListener([](discpp::ReadyEvent event) {
                std::cout << "Ready!" << std::endl;
            });
        }
    }
}

#endif
```
* Create a source file called event_register.cpp
```cpp
#include "event_register.h"
#include "event_ready.h"
#include "event_guild_create.h"

void my_discpp_bot::RegisterEvents() {
    EventReady().RegisterEventReady();
}
```
* Now you can have events in separate files to cleanup your source code.