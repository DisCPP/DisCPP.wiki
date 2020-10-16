# Creating your first bot
* Create a local git repository (or clone an already existing one).
    * Run `git init`
* Add DisCPP as a submodule using ```git submodule add https://www.github.com/DisCPP/DisCPP thirdparty/discpp```
* Then run ```git submodule update --init --recursive``` to update DisCPP and its submodules
* Follow steps 1-3, and 5-7 for Windows (skipping step 4) from [this wiki](https://github.com/DisCPP/DisCPP/wiki#windows) or steps 1-3, and 5 for Linux (skipping step 4) from [this wiki](https://github.com/DisCPP/DisCPP/wiki#linux). Essentially, you just need to set your `CMAKE_TOOLCHAIN` file to the one you get from vcpkg.
* Create a CMakeLists.txt file in your project folder
```cmake
cmake_minimum_required (VERSION 3.6)

project ("DisC++ Simple Bot")

add_subdirectory(thirdparty/DisCPP)

add_executable (main "src/main.cpp")

set_target_properties(main PROPERTIES CXX_STANDARD 17 CXX_EXTENSIONS OFF)
target_include_directories(main PUBLIC include)

file(GLOB_RECURSE source_list src/*.cpp)
target_sources(main PRIVATE ${source_list})

target_link_libraries(main PRIVATE discpp)
```
* Create an empty folder named include
* Create a folder named src with a file named main.cpp
```cpp
#include <discpp/client.h>
#include <discpp/context.h>
#include <discpp/command_handler.h>
#include <discpp/client_config.h>

int main(int argc, const char* argv[]) {
	discpp::ClientConfig* config = new discpp::ClientConfig({"!"});
	discpp::Client bot{ "token", config }; // Token, config

	// I would recommend creating a class for the commands, you can check that in the examples folder
	// But, you can still register a command like you did before
	discpp::Command("ping", "Quick example of a command", {}, [](discpp::Context ctx) {
		ctx.Send("pong!");
	}, {});

	return bot.Run();
}
```