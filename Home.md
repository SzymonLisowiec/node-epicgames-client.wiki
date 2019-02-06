# Description
Unofficial EpicGames Launcher in javascript.

# Game clients

- [`node-epicgames-fortnite-client`](https://github.com/SzymonLisowiec/node-epicgames-fortnite-client)

# Installation
```
npm i epicgames-client --save
```

# Do you need help?
Check our discord server: https://discord.gg/HxGfuEx

# Example
```javascript
const { Client } = require('epicgames-client');

let client = new Client({
    email: 'EMAIL',
    password: 'PASSWORD'
});

client.init().then(async (success) => {
	
	if(success){
		
		if(await client.login()){
			
			let account = await client.lookup('Kysune');
			
			if(account){
			
				console.log(account.account_name + '\'s id: ' + account.id);
				//It will return "Kysune's id: 9a1d43b1d826420e9fa393a79b74b2ff"
				
			}
		
		}
	
	}
	
});
```