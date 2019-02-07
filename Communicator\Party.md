# __Support for parties is still experimental, properties and methods may change__

## Properties

- __id__ [`Integer`]
- __type_id__ [`Integer`]
- __access_key__ [`String`] - key needed to join into party
- __password__ [`String`]
- __app_id__ [`String`]
- __build_id__ [`String`]
- __leader__ [`String`] - leader account's id
- __presence_permissions__ [`Integer`]
- __invite_permissions__ [`Integer`]
- __flags__ [`Integer`]
- __members__ [`Integer`]
- __max_members__ [`Integer`]
- __not_accepting_reason__ [`String`]
- __party_data__ [[`Communicator\PartyData`](https://github.com/SzymonLisowiec/node-epicgames-client/wiki/Communicator%5CPartyData)]
- __member_data__ [[`Communicator\PartyMemberData`](https://github.com/SzymonLisowiec/node-epicgames-client/wiki/Communicator%5CPartyMemberData)]

### Aliases for `party_data`
- __party_state__ [`String`]
- __privacy_settings__ [`Object`] - informations about party privacy settings
- __allow_join_in_progress__ [`Boolean`]
- __is_squad_fill__ [`Boolean`] - is squad fill enabled
- __party_is_joined_in_progress__ [`Boolean`]
- __game_session_id__ [`String`]
- __game_session_key__ [`String`]
- __connection_started__ [`Boolean`]
- __matchmaking_result__ [`String`]
- __matchmaking_state__ [`String`]
- __playlist__ [`Object`] - informations about selected game mode

## Methods

### invite(jid)
> Send invite to player.
Returns

### findMemberById(account_id)
> Finding member by account's id.

### askToJoin(jid)
> Trying join to player.

### exit()
> Exiting from party