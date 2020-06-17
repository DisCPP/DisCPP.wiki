# Using a command register
As your bot grows, you may think it is annoying to construct all of your commands in the main function, luckily we have a solution to this problem called a command register.

* Create a new header file called command_register.h 
```cpp
#ifndef INTEXISTYS_BOT_COMMAND_REGISTER_H
#define INTEXISTYS_BOT_COMMAND_REGISTER_H

/* include your commands here */

#include "Commands/Administration/CommandBan.h"
#include "Commands/Administration/CommandKick.h"

#include "Commands/CommandHandler.h"

namespace Intexistys_Bot {
    namespace Register {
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
* Now in your main function call ```x::Register::RegisterCommands()``` to register your commands without the spam in the main function.