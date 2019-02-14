## Methods

### setReady(isReady, jid)
> Set ready.
- __isReady__ [`Boolean`]
- __jid__ [`String|Array|JID`]

### setEmote(asset, jid)
> Playing emote in lobby. Emote will be infinity playing. Read below notice.
- __asset__ [`String`] - e.g. `/Game/Athena/Items/Cosmetics/Dances/EID_KPopDance01.EID_KPopDance01`
- __jid__ [`String|Array|JID`]

### clearEmote(jid)
> Stop playing emote.
- __jid__ [`String|Array|JID`]

### setBRCharacter(asset, jid)
> Change character outfit. Read below notice.
- __asset__ [`String`] - e.g. `/Game/Athena/Items/Cosmetics/Characters/CID_342_Athena_Commando_M_StreetRacerMetallic.CID_342_Athena_Commando_M_StreetRacerMetallic`
- __jid__ [`String|Array|JID`]

### setBattlePass(show, passLevel, selfBoostXp, friendBoostXp, jid)
> Sets BattlePass informations. __This method have to be used before join into party.__
- __show__ [`Boolean`]
- __passLevel__ [`Integer`]
- __selfBoostXp__ [`Integer`]
- __friendBoostXp__ [`Integer`]
- __jid__ [`String|Array|JID`]

### setInputType(inputType, jid)
> Sets input type. __This method have to be used before join into party.__
- __inputType__ [[`EInputType`](https://github.com/SzymonLisowiec/node-epicgames-client/blob/master/enums/InputType.js)]
- __jid__ [`String|Array|JID`]

### setBRBanner(id, color, seasonLevel, jid)
> Sets banner. __This method have to be used before join into party.__
- __id__ [`String`] - e.g. `standardbanner15`
- __color__ [`String`] e.g. `defaultcolor15`
- __seasonLevel__ [`Integer`]
- __jid__ [`String|Array|JID`]

## Notice
Currently we can use emotes, outfits etc. without possession their in inventory. I have notified EpicGames about that and still waiting on answer. Please don't abuse this feature.