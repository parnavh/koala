# koala

## 0.7.4

### Patch Changes

- bac65fc: fixed race condition causing voice interruptions

## 0.7.3

### Patch Changes

- 3f8b1b2: updated nix deps

## 0.7.2

### Patch Changes

- bc53e33: fixed missing prisma file

## 0.7.1

### Patch Changes

- 8429f50: fixed database migration

## 0.7.0

### Minor Changes

- c99fb47: updated dependencies

### Patch Changes

- c99fb47: fixed incorrect status message for setting channels

## 0.6.8

### Patch Changes

- dcada77: added better logging

## 0.6.7

### Patch Changes

- b139c3f: fixed permission checks

## 0.6.6

### Patch Changes

- 2d1681d: added guild owner message

## 0.6.5

### Patch Changes

- 7edb728: fixed requests for channels without proper permissions

## 0.6.4

### Patch Changes

- 45fd50d: fixed queue crash on connection timeout

## 0.6.3

### Patch Changes

- 7a7ea01: fixed queue failing on disconnect

## 0.6.2

### Patch Changes

- 01c9dea: voice connection cleaned up properly on disconnect

## 0.6.1

### Patch Changes

- 49c449b: invocations are now stored in GlobalMetrics
- 0675570: fix: user activity not being tracked

## 0.6.0

### Minor Changes

- df37fdd: queues are now paused in maintenance mode and recreated on bot restart
- 9af3633: added user activity and invocation metrics

## 0.5.4

### Patch Changes

- 3ce2c17: fixed memory leak with voiceConnection event listener

## 0.5.3

### Patch Changes

- 786267a: fixed some buggy calls
- f012001: added maintenance mode status
- 2825041: added top.gg stats reporting

## 0.5.2

### Patch Changes

- bd290c9: fixed channel configuration for large servers
- 432b927: better handled DAVE errors
- 7dc4320: fixed invalid access of members of a channel

## 0.5.1

### Patch Changes

- 909647a: fixed broken guild metrics function rename

## 0.5.0

### Minor Changes

- 7ffc3f3: added global metric tracking

### Patch Changes

- 80dc74c: added global error handling

## 0.4.9

### Patch Changes

- 13b498c: updated discordjs voice

## 0.4.8

### Patch Changes

- 9e9ee30: fixed presence
- 8f6e286: fixed crash when no voice channel found

## 0.4.7

### Patch Changes

- f208882: fixed bot crash when tts text too long

## 0.4.6

### Patch Changes

- ec7ce1b: fixed koala sometimes unable to find the channel

## 0.4.5

### Patch Changes

- a7ef04e: fixed koala disconnecting after playing new audio

## 0.4.4

### Patch Changes

- b0cc4b3: removed unnecessary intents

  previously included intents for future use

## 0.4.3

### Patch Changes

- 2c944d6: fixed koala crashing while replying

  occurred due to reply being used instead of editReply

- 2f280e1: fixed koala speaking before switching to the new channel

  happened when voice connection already exists and has to switch to new channel for speech
  would not wait for ready state after initiating change in channel

## 0.4.2

### Patch Changes

- 0d53af4: fixed koala jumping around after changing voice channels

## 0.4.1

### Patch Changes

- 8f9a7bb: update dependencies

## 0.4.0

### Minor Changes

- 432e6c2: storing server member count metric

  - helps in identifying servers abusing the service

- 0e34b7e: added maintenance mode

## 0.3.0

### Minor Changes

- 65358a8: added stats command for bot owners

## 0.2.0

### Minor Changes

- 6921f87: enabled announce by default
- 3c3ad99: added help command
