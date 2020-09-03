# Using a command register
As your bot grows, you may think it is annoying to construct all of your commands in the main function, luckily we have a solution to this problem called a command register.

* Create a new header file called command_register.h 
```cpp
#ifndef BOT_COMMAND_REGISTER_H
#define BOT_COMMAND_REGISTER_H

/* include your commands here */

#include "commands/administration/command_ban.h"
#include "commands/administration/command_kick.h"

#include "commands/command_handler.h"

namespace my_discpp_bot {
    namespace register{
        namespace { 
            BanCommand* ban_command;
            KickCommand* kick_command;
        }

        void RegisterCommands() {
            ban_command = new BanCommand();
            kick_command = new KickCommand();
        }
    }
}

#endif
```
* Now in your main function call ```my_discpp_bot::register::RegisterCommands()``` to register your commands without the spam in the main function.