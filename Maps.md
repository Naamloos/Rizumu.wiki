For the old version of Rizumu, maps were stored in a folder with one map.json file, a song mp3 and a background file. The map.json file has a structure similar to the following table:

**Map object**

| Field          | Description                                           |
|----------------|-------------------------------------------------------|
| name           | Map name                                              |
| desc           | Map description                                       |
| creator        | Map creator                                           |
| songfile       | name of song mp3 file                                 |
| backgroundfile | name of background image file                         |
| leftnotes      | array of notes that come from left                    |
| upnotes        | array of notes that come from up                      |
| rightnotes     | array of notes that come from right                   |
| downnotes      | array of notes that come from below                   |
| offset         | timing offset in ticks (unused because inaccurate)    |
| events         | array of event objects (unused because unimplemented) |
| speeds         | array of speed modifier objects                       |

**Event object**

| Field    | Description                                        |
|----------|----------------------------------------------------|
| filename | image file to use for this event (when applicable) |
| states   | array of event states objects                      |

**Event state object**

| Field         | Description                                                                         |
|---------------|-------------------------------------------------------------------------------------|
| time          | time for this event state to trigger                                                |
| x             | location to render this event                                                       |
| y             | location to render this event                                                       |
| scale         | scale of this event                                                                 |
| rotation      | rotation of this event                                                              |
| movetowards   | whether this event state should be moved towards or teleported to                   |
| rotatetowards | whether this event state should be rotated towards or just directly change rotation |

**Speed modifier object**

| Field | Description                  |
|-------|------------------------------|
| time  | time to change to this speed |
| speed | new speed to change to       |

The timer ticks per 2 milliseconds, essentially allowing 500 notes per second. Why per 2 milliseconds and not per 1 millisecond? This was purely done out of laziness. The first version of Rizumu (which was.. bad.) was locked to 500 frames per second. As I realized that potentially the game might stutter on some pc's, it seemed best to me to actually have an extra timer running that only updates some functions when it changes the amount of milliseconds. Worked as a charm. Though the old maps still used this 2 millisecond system and I didn't care enough to write an update script, this behaviour was kept in the game.