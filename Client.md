## Constructor options
```javascript
const { Client } = require('epicgames-client');

let client = new Client({

	email: '',
	password: '',

	debug: null, // if you need console/file output with logs. Simple you can use `console.log`
	use_waiting_room: true, // false to ignore waiting room (epicgames load balancer)

	http: {
		// settings for lib https://github.com/request/request
	},
	
	backward_compatibility: false // Set on true if you want old-style response in methods getFriends() and lookup()

});
```

## Properties

- __build__ - Desktop's launcher version
- __ue_build__ - Unreal Engine version
- __app_name__ - Application name, everytime `Launcher`.
- __app_xmpp_name__ - Application name for xmpp service.
- __account__ - logged account's object
  - __id__
  - __display_name__
  - __first_name__
  - __last_name__
  - __email__
  - __age_group__
  - __country__
  - __preferred_language__
  - __last_login__
  - __failed_login_attempts__

## Methods

### init()
> Initialize client

### login()
> Login to an account.

### logout()
> Kill account's session on epicgames servers.

### isID(value)
> Checks if `value` is account's id.
* __value__ {_string_}

### isDisplayName(value)
> Checks if `value` is account's display name.
* __value__ {_string_}

### getEpicDomains()
> Returns array of domains using by EpicGames.

### runGame(game, options)
> Returns game object or `false` if can't run game.
* __game__ {_object_} - game library, e.g. [epicgames-fortnite-client](https://github.com/SzymonLisowiec/node-epicgames-fortnite-client)
* __options__ {_object_} (optional) - game library constructor options

### setLanguage(iso_lang_code)
* __iso_lang_code__ {_string_} - e.g. `en`, `en-US`, `pl`, `pl-PL`

### getProfile(id_or_name)
> Returns `User` object or `false` if user not found.
* __id_or_name__ {_string_} - user's display name or id

### getProfiles(arr)
> Returns array of `User` objects.
* __arr__ {_array_} - Array with names or ids (can be mixed)

### lookup(display_name)
> Returns account's id, display name and extarnalAuths or `false` if user not found. I recommend use `getProfile` method.
* __display_name__ {_string_} - user's display name

### getFriends([include_pending=false])
> Returns array of your friends (`Friend` objects).
* __include_pending__ {_boolean_} (optional) - whether including pending friends (invite requests).

### getPendingFriends()
> Returns array of your pending friends.

### hasFriend(id_or_name)
> Verifying given account is your friend.
* __id_or_name__ {_string_} - user's display name or id

### getFriendsBlocklist()
> Returns array of your blacklisted friends.

### blockFriend(id_or_name)
> Blocking a friend. Returns `Friend` or `false` depending on whether the operation was successful.
* __id_or_name__ {_string_} - user's display name or id

### removeFriend(id_or_name)
> Removing a friend. Returns `Friend` or `false` depending on whether the operation was successful.
* __id_or_name__ {_string_} - user's display name or id

### inviteFriend(id_or_name)
> Sending a friend invite request. Returns `Friend` or `false` depending on whether the operation was successful.
* __id_or_name__ {_string_} - user's display name or id

### acceptFriendRequest(id_or_name)
> Accepting friend's invitation. Alias for method inviteFriend
* __id_or_name__ {_string_} - user's display name or id

### declineFriendRequest(id_or_name)
> Declining friend's invitation. Alias for method removeFriend
* __id_or_name__ {_string_} - user's display name or id

### getLauncherInfo()
> Returns object with informations about the current client (build etc.).

### getLauncherStatus()
> Returns "DEPRECATED" or "NOT_DEPRECATED"