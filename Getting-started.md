## Starting the game


### Editor
- Make sure VR headset and both controllers are on.
- Open project and press play.
- Start a LAN/Internet match, or join a match
    - To start a LAN match, press H, or click the "LAN Host" button.
        - To join a LAN match, click "LAN Client", and give the LAN Host IP. LAN connection often fails.
    - To start an internet match, click "Enable Match Maker", give a match ("room") a name, and press "Create Internet Match"
        - To join an internet match, click "Enable Match Maker" > "Find Internet Match" > and select correct server from list


### Standalone
- Make sure VR headset and both controllers are on.
- Open standalone program and follow instruction above starting from third point

---

## Notes

### Client Timeout

When playing a multiplayer game using internet match, clients will timeout after some minutes. Unity has a bandwidth limiter for games not yet released. https://forum.unity.com/threads/matchmaker-client-timeout.342745/

Using LAN Match avoids this issue.

### Incorrect networked objects

Clients may see the same objects differently. For example, other player can see a building where the other player sees a ball. Objects can also be in different places on clients. This is often caused by mismatched network IDs on those objects. This behavior has been observed when a client joins a game from Unity editor, and only when using Joel's old computer. If both, or the player joining from the previously mentioned computer, uses a standalone program to run the game, everything works fine.

Look into reinstalling/updating Unity on that computer if problem persists.