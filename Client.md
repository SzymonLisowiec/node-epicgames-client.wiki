## Constructor options
```javascript
const { Client } = require('epicgames-client');

let client = new Client({
  
  email: '',
  password: '',

  debug: null, // if you need console/file output with logs. Simple you can use `console.log`
  useWaitingRoom: true, // false to ignore waiting room (epicgames load balancer)

  http: {
    // settings for lib https://github.com/request/request
  }

});
```

## Properties

- __build__ - Desktop's launcher version
- __UEBuild__ - Unreal Engine version
- __appName__ - Application name, everytime `Launcher`.
- __account__ - logged account's object
  - __id__
  - __displayName__
  - __firstName__
  - __lastName__
  - __email__
  - __ageGroup__
  - __country__
  - __preferredLanguage__
  - __lastLogin__
  - __failedLoginAttempts__

## Methods

### init()
> Initialize client

### login(options)
> Login to an account.
- __options__ [`Object`] (optional)
  - __email__ [`String`] (optional)
  - __password__ [`String`] (optional)
  - __twoFactorCode__ [`String|Number|Function`] (optional)

### register(options)
> Register an account.
- __options__ [`Object`]
  - __country__ [`String`] - e.g. `US`, `PL`
  - __firstName__ [`String`]
  - __lastName__ [`String`]
  - __displayName__ [`String`]
  - __email__ [`String`]
  - __password__ [`String`]
  - __recaptchaResponse__ [`String`]

### resendEmailVerification()
> Resend e-mail verification.

### logout()
> Kill account's session on epicgames servers.

### enableTwoFactor(type, twoFactorCode)
> Enable two factor authentication. Returns object with `secret` and `otpauth` if successed or `false` on failature.
- __type__ [`String`] - `authenticator` or `email`
- __twoFactorCode__ [`String|Integer|Function`] Function have two parameters `secret` and `otpauth`
```javascript
await client.enableTwoFactor('authenticator', (secret, otpauth) => {
  fs.writeFileSync('./secret.txt', secret);
  return authenticator.generateToken(secret);
})
```

### disableTwoFactor(type)
> Disable two factor authentication. Returns `true` or `false`.
- __type__ [`String`] - `authenticator` or `email`

### isID(value)
> Checks if `value` is account's id.
* __value__ [`String`]

### isDisplayName(value)
> Checks if `value` is account's display name.
* __value__ [`String`]

### getEpicDomains()
> Returns array of domains using by EpicGames.

### runGame(game, options)
> Returns game object or `false` if can't run game.
* __game__ [`Object`] - game library, e.g. [epicgames-fortnite-client](https://github.com/SzymonLisowiec/node-epicgames-fortnite-client)
* __options__ [`Object`] (optional) - game library constructor options

### setLanguage(language)
* __language__ [`String`] - e.g. `en`, `en-US`, `pl`, `pl-PL`

### getProfile(user)
> Returns `User` object or `false` if user not found.
* __user__ [`String`] - user's display name or id

### getProfiles(arr)
> Returns array of `User` objects.
* __arr__ [`Array`] - Array with names or ids (can be mixed)

### lookup(displayName)
> Returns account's id, display name and extarnalAuths or `false` if user not found. I recommend use `getProfile` method.
* __displayName__ [`String`] - user's display name

### getFriends([includePending=false])
> Returns array of your friends (`Friend` objects).
* __includePending__ [`Boolean`] (optional) - whether including pending friends (invite requests).

### getPendingFriends()
> Returns array of your pending friends.

### hasFriend(user)
> Verifying given account is your friend.
* __user__ [`String`] - user's display name or id

### getFriendsBlocklist()
> Returns array of your blacklisted friends.

### blockFriend(user)
> Blocking a friend. Returns `Friend` or `false` depending on whether the operation was successful.
* __user__ [`String`] - user's display name or id

### removeFriend(user)
> Removing a friend. Returns `Friend` or `false` depending on whether the operation was successful.
* __user__ [`String`] - user's display name or id

### inviteFriend(user)
> Sending a friend invite request. Returns `Friend` or `false` depending on whether the operation was successful.
* __user__ [`String`] - user's display name or id

### acceptFriendRequest(user)
> Accepting friend's invitation. Alias for method inviteFriend
* __user__ [`String`] - user's display name or id

### declineFriendRequest(user)
> Declining friend's invitation. Alias for method removeFriend
* __user__ [`String`] - user's display name or id

### getLauncherInfo()
> Returns object with informations about the current client (build etc.).

### getLauncherStatus()
> Returns "DEPRECATED" or "NOT_DEPRECATED"