# Preconditions
Preconditions allow you to set custom requirements to run certain commands without having to constantly add checks in your command code

# Example precondition
```cpp
bool Intexistys_Bot::Precondition::RequireBotHierarchy(discpp::Context ctx, std::string message) {
	if (ctx.message.mentions.size() == 0) {
		return false;
	} else {
		for (auto member : ctx.message.mentions) {
			if (ctx.message.guild->GetMember(discpp::globals::client_instance->client_user.id)->GetHierarchy() <= ctx.message.guild->GetMember(member.second.id)->GetHierarchy()) {
				ctx.Send(message);
				return false;
			}
		}
		return true;
	}
}
```

# Using preconditions
to use a precondition in your bot, you need to override ```bool CanRun()``` in your command's header file
