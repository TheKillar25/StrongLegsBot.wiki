##Permissions info
Permissions are hierarchical:

```
700: SLB Developers
600: Staff
500: Admin
400: Broadcaster
350: Global Moderators
250: Moderators
150: Regulars
100: Subscribers
 50: Turbo
  0: Normal users
```

**NOTE**: SLB Developers have top permissions for testing purposes.

##Technical

Permissions are determined automatically. (except regulars and SLB Developers) (see note #1)

Regular permissions are granted by the broadcaster using this command:  
```
$regulars add <username>
```  
and taken away:  
```
$regulars delete <username>
```

##NOTES

####1. StrongLegsBot uses `privmsg` and `whisper` data to determine permissions.  

Example `privmsg` string:  
```
@badges=global_mod/1,turbo/1;color=#0D4200;display-name=TWITCH_UserNaME;emotes=25:0-4,12-16/1902:6-10;mod=0;room-id=1337;subscriber=0;turbo=1;user-id=1337;user-type=global_mod :twitch_username!twitch_username@twitch_username.tmi.twitch.tv PRIVMSG #channel :Kappa Keepo Kappa
```  

Example `whisper` string:  
```
@badges=;color=#0000FF;display-name=TWITCH_UserNaME;emotes=25:0-4,12-16/1902:6-10;message-id=959;thread-id=1337_1337;turbo=0;user-id=1337;user-type=global_mod :twitch_username!twitch_username@twitch_username.tmi.twitch.tv WHISPER recipient_username :Kappa Keepo Kappa
```
