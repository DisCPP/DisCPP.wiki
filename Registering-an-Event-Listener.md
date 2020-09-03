# Registering an Event Listener
Registering an event listener is pretty simple. Here's the syntax:
```cpp
#include <discpp/events/EVENT_HEADER.h>

discpp::EventHandler<discpp::EVENT_NAME>::RegisterListener([](discpp::EVENT_NAME event) {
    // Do things when the event is triggered.
});
```
Where `EVENT_NAME` is the event you want to listen for. You can find a list of events you can listen to [here.](https://github.com/DisCPP/DisCPP/tree/master/include/discpp/events) Just click on the header to view the event class name.

Where `EVENT_HEADER` is the event header you want to listen for. You can find a list of event headers [here.](https://github.com/DisCPP/DisCPP/tree/master/include/discpp/events)

### Example:
```cpp
#include <discpp/events/ready_event.h>

discpp::EventHandler<discpp::ReadyEvent>::RegisterListener([](discpp::ReadyEvent event) {
    std::cout << "Ready!" << std::endl;
});
```