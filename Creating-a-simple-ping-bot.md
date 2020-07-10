# Creating your first bot
* Add DisCPP as a submodule using ```git submodule add https://www.github.com/DisCPP/DisCPP thirdparty/discpp```
* Create a folder in your projects root named `thirdparty`
* Clone DisCPP in `thirdparty`
    * `git clone https://github.com/DisCPP/DisCPP.git`
    * Update submodules:
        * `cd DisCPP`
        * `git submodule update --init --recursive`
* Create a CMakeLists.txt file in your project folder
```cmake
cmake_minimum_required (VERSION 3.6)

project(bot_example)

add_subdirectory(thirdparty/DisCPP)

add_executable(bot_example main.cpp)
target_include_directories(bot_example PUBLIC include)

file(GLOB_RECURSE source_list *.cpp)
target_sources(bot_example PRIVATE ${source_list})
target_link_libraries(bot_example PUBLIC discpp)

set_target_properties(bot_example PROPERTIES CXX_STANDARD 17 CXX_EXTENSIONS OFF)
```
* Create a folder named src with a file named main.cpp
```cpp
/*
	Basic bot showing off commands
*/

#include <discpp/client.h>
#include <discpp/context.h>
#include <discpp/command_handler.h>

// Events
#include <discpp/event_handler.h>
#include <discpp/events/ready_event.h>
#include <discpp/client_config.h>

int main(int argc, const char* argv[]) {
	std::ifstream token_file("token.txt", std::ios::out);
	std::string token;
	std::getline(token_file, token);

	discpp::ClientConfig* config = new discpp::ClientConfig({"!"});
	discpp::Client bot{ token, config }; // Token, config

	// I would recommend creating a class for the commands, you can check that in the examples folder
	// But, you can still register a command like you did before
	discpp::Command("ping", "Quick example of a command", {}, [](discpp::Context ctx) {
		ctx.Send("pong!");
	}, {});

	// New event system
	discpp::EventHandler<discpp::ReadyEvent>::RegisterListener([&bot](discpp::ReadyEvent event) {
		std::cout << "Ready!" << std::endl
			<< "Logged in as: " << bot.client_user.username << "#" << bot.client_user.GetDiscriminator() << std::endl
			<< "ID: " << bot.client_user.id << std::endl << "-----------------------------" << std::endl;

		// Will show "Playing With Crashes!"
		discpp::Presence activity("With Crashes!", discpp::Activity::ActivityType::GAME, "online");
		bot.UpdatePresence(activity);
	});

	return bot.Run();
}
```