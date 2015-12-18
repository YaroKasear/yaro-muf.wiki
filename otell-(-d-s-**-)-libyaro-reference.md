d - Object, usually a player, to send the message to.  
s - Message to send to the player d.  

Like the standard .otell macro found on MUCKs, except it makes use of the [[configuration framework|lib-yaro-config]] to apply the target player's settings to the string, if needed. 

Like with tell, this also respects ^_^-style emoticons and causes in-server custom Neon tag support to be dropped.