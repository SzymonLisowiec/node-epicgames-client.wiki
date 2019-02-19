## Example of making party
```javascript
const party = await fortnite.communicator.makeParty({
  typeId: 286331153, // type of party, 286331153 is for Battle Royale
  appId: fortnite.appName,
  buildId: fortnite.buildId,
});
```

## Properties

- __id__ [`Integer`]
- __typeId__ [`Integer`]
- __accessKey__ [`String`] - key needed to join into party
- __password__ [`String`]
- __appId__ [`String`]
- __buildId__ [`String`]
- __leader__ [`String`] - leader account's id
- __presencePermissions__ [`Integer`]
- __invitePermissions__ [`Integer`]
- __flags__ [`Integer`]
- __members__ [`Integer`]
- __maxMembers__ [`Integer`]
- __notAcceptingReason__ [`String`]
- __data__ [[`Communicator\PartyData`](https://github.com/SzymonLisowiec/node-epicgames-client/wiki/Communicator%5CPartyData)]
- __me__ [[`Communicator\PartyMember`](https://github.com/SzymonLisowiec/node-epicgames-client/wiki/Communicator%5CPartyMember)]

### Aliases for `data`
- __partyState__ [`String`]
- __privacySettings__ [`Object`] - informations about party privacy settings
- __allowJoinInProgress__ [`Boolean`]
- __isSquadFill__ [`Boolean`] - is squad fill enabled
- __partyIsJoinedInProgress__ [`Boolean`]
- __gameSessionId__ [`String`]
- __gameSessionKey__ [`String`]
- __connectionStarted__ [`Boolean`]
- __matchmakingResult__ [`String`]
- __matchmakingState__ [`String`]
- __playlist__ [`Object`] - informations about selected game mode

## Methods

### invite(jid)
> Send invite to player.
Returns

### findMemberById(accountId)
> Finding member by account's id.

### askToJoin(jid)
> Trying join to player.

### exit()
> Exiting from party

### setPrivacy(privacy, allowFriends)
- __privacy__ [[`EPartyPrivacy`](https://github.com/SzymonLisowiec/node-epicgames-client/wiki/Enums#epartyprivacy)]
- __allowFriends__ [`Boolean`]

### setPlaylist(playlistName, tournamentId, eventWindowId)
- __playlistName__ [`String`]
- __tournamentId__ [`String`]
- __eventWindowId__ [`String`]