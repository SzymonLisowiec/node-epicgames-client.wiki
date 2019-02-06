# __Support for parties is still experimental, properties and methods may change__

## Properties



## Methods

### setReady(is_ready, jid)
> Set ready.
- __is_ready__ [`Boolean`]
- __jid__ [`String|Array|JID`]

### setEmote(emote_asset, jid)
> Playing emote in lobby. Emote will be infinity playing. Read below notice.
- __emote_asset__ [`String`] - e.g. `/Game/Athena/Items/Cosmetics/Dances/EID_KPopDance01.EID_KPopDance01`
- __jid__ [`String|Array|JID`]

### clearEmote(jid)
> Stop playing emote.
- __jid__ [`String|Array|JID`]

### setBRCharacter(character_asset, jid)
> Change character outfit. Read below notice.
- __character_asset__ [`String`] - e.g. `/Game/Athena/Items/Cosmetics/Characters/CID_342_Athena_Commando_M_StreetRacerMetallic.CID_342_Athena_Commando_M_StreetRacerMetallic`
- __jid__ [`String|Array|JID`]

## Notice
Currently we can use emotes, outfits etc. without possession their in inventory. I have notified EpicGames about that and still waiting on answer. Please don't abuse this feature.