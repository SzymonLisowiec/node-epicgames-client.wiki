`Communicator` is a class to support EpicGames's XMPP.

## Example of use
```javascript
const { Client } = require('epicgames-client');

let client = new Client({
    email: 'EMAIL',
    password: 'PASSWORD'
});

(async _ => {

	if(!await client.init() || !await client.login())
		throw 'Error while initialize or login process.';

	client.communicator.on('friend:message', async data => {
		let author = await client.getProfile(data.account_id);
		console.log(author.display_name + ': ' + data.message);
	});

	/**
	  * Accepting invitation to Fortnite:
	  */
	
	let Fortnite = require('epicgames-fortnite-client');

	let fn = await eg.runGame(Fortnite);
	
	fn.communicator.on('party:invitation', invitation => {
		invitation.accept();
	});

})();
```

## Notice about whispering to PS/XBOX players
From launcher client (`client.communicator` in above example) you can whispering only to PC, NS and mobile players. You have to use fortnite client (`fn.communicator` in above exmaple) to whispering to PC, NS, PS, XBOX and mobile players.
Thanks [@iXyles](https://github.com/iXyles) for the insight.

## Methods

### sendMessage(id, message)
* __id__ [`String`] - user's id
* __message__ [`String`] - message

### updateStatus([status=null])
* __status__ [`String|Object|null`] (optional) - status is displaying under name on friends list.

### sendProbe(jid)
> Sending request for presence.
- __jid__ [`JID|String`]

## Events

### Generals
- __disconnected__
- __session:started__
- __session:ended__
- __raw:incoming__ - Using for debugging, is emited while receiving any data.
- __raw:outgoing__ - Using for debugging, is emited while sending any data

### Friends
- __friends__ - list of friends, is emited after login.
- __friend:added__ - is emited while you added new friend and he accepted invitation (and vice versa). Returns `Friend` object.
- __friend:removed__ - is emited while your friend has been removed from friends list. Returns `Friend` object.
- __friend:status__ - is emited while your friend updated status. Returns `Communicator/Status` object.
- __friend:request__ - is emited while someone invited you to friends. Returns `FriendRequest` object.
- __friend:message__ is emited while your friend sent you a message. Returns `Communicator/FriendMessage` object.

### Parties

- __party:invitation__ - is emited while someone invite you to party. Returns `Communicator/PartyInvitation` object.

- __party:invitation:response__ - is emited e.g. while someone rejected your invitation. Returns `Communicator/PartyInvitationResponse` object.
- __party:join:request__ - is emited while someone wants join into your party. Returns `Communicator/PartyJoinRequest` object.
- __party:join:approved__ - is emited while your join request has been approved. Returns `Communicator/PartyJoinRequestApproved` object.
- __party:join:rejected__ - is emited while your join request has been rejected. Returns `Communicator/PartyJoinRequestRejected` object.
- __party:updatepartyconfiguration__ - is emited while party configuration has been updated. Returns `Communication/PartyUpdateConfirmation` object.
- __party:member:joined__ - is emited while someone (or you) join into party. Returns `Communicator/PartyMemberJoined` object.
- __party:member:exited__ - is emited while someone (or you) exited party. Returns `Communicator/PartyMemberExited` object.
- __party:member:promoted__ - is emited while someone (or you) has been promoted to leader. Returns `Communicator/PartyMemberPromoted` object.
- __party:member:data__ - is emited while you join into party. Contains informations about players (e.g. skins). Returns `Communicator/PartyMemberData` object.
- __party:data__ - is emited while you join into party. Contains informations about party (e.g. playlist). Returns `Communicator/PartyData` object.
- __party:query:joinability__ - is emited while someone wants join into your party. This is query for access to join. Returns `Communicator/PartyQueryJoinability` object.
- __party:query:joinability:response__ - this is response for `party:query:joinability`, is emited while someone answered on your `party:query:joinability`. Contains informations about permissions to join and reason if you can't join. Returns `Communicator/PartyQueryJoinabilityResponse` object.
- __party:joinacknowledged__ - is emited if your `party:join:request` has been approved. Returns `Communicator/PartyJoinAcknowledged` object.
- __party:joinacknowledged:response__ - is emited while you approved `party:join:request`. Returns `Communicator/PartyJoinAcknowledgedResponse` object.