# Quick How To - WebSub
1. Create a WebSub client; set its callback URL to the **full URL you want to receive requests at** - and set a secret for message verification.
2. Mount the client's `verificationHandler` as GET on the selected route, the `messageHandler` as POST.
3. Subscribe to channels with `subscribe(channelId)`, and unsubscribe with `unsubscribe(channelId)`. These are awaitable and resolve when the verificationHandler receives a message from the hub.
4. The most relevant events are `entryDeleted`, `entryAdded` and `entryUpdated`; and `feedModified` as catch-all for the last two. Events are fully typed and have descriptions in their respective overload, so just refer to that.