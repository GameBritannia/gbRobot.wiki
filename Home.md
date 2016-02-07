
# GameBritannia Chat Bot - GBrobot

Twitch chat bot built with the intention of moderating and providing info in Twitch stream chat rooms of GameBritannia team members. This page simply contains a list of commands and current status.

## Commands

### General Text

     !text

Simple text block, used to deliver social media info, tournament info or to provide timed info by mods.

### Uptime

     !uptime

Displays message with time channel has been live for. Assuming this has to be pulled from general Twitch API rather than IRC.

### MMR Roll

     !mmr

Rolls a number between 1-9999 and outputs a message telling the instigating user their 'MMR'.

>'Username''s MMR is xxxx

## Auto Execs

### Follower Notifications

Detects follows and plays suitable message.

>Thanks for following 'Username'! :D

Plays maximum of once per minute and seperates out follower names as appropriate.

>Thanks for following 'User1', 'User2' & 'User3' <3

### Timed Messages

Plays messages every set period of time. Used for sponsor messages, general social media plugs.
