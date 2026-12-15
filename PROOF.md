# What the AI engine gives back, and what it cannot give back

**The AI engine of Baduk Lens is given a position of a Go game. It gives back moves and numbers about that game. It
cannot make a picture, a video or a sound, it cannot send anything anywhere, and it stores nothing.**

This page says how that was checked, and how you can check it yourself. Everything here is about version 0.3.0 of the
app and the engine library that is packed into it. The files named here are in the project's folder `engine`. On GitHub
they are packed into the zip files beside this page.

| | |
|---|---|
| **What goes in** | one line of text: where the stones are, the moves so far, the rules, how long to think |
| **What comes out** | one line of text: the best moves ("Q16"), each with numbers - the chance of winning, the lead in points - and one number per point of the board: whose it will be |
| **What never goes in** | the photo. It is read by another part of the app, the board reader, which hands on only the stones |
| **What never comes out** | pictures, video, sound, files, messages to anybody |

An answer from the recorded runs, shortened. This is all there is to one; a longer answer has more moves and more
numbers of the same kind:

```
{"id":"analysis","moveInfos":[{"move":"C3","winrate":0.504,"scoreLead":0.03,"visits":6,"pv":["C3","C4","D3","F3"], ...}, ...],
 "rootInfo":{"winrate":0.503,"scoreLead":0.005,"visits":12, ...},"ownership":[-0.36,-0.32,-0.28,-0.23, ...]}
```

("The best move is C3. After it Black wins in 50.4 of 100 games and is 0.03 points ahead. The game will probably go on
with C4, D3, F3. The point in the corner will rather be White's." The app turns such a line into its board and texts.)

## Five checks

Each looks at the question from another side. The first three look at what the engine *is*, the fourth at what it
*does*, the fifth at the app around it.

### 1. The door has room for text only

The app and the engine meet at one place: eight functions, with the names `start`, `send`, `readResponse`, `readLog`,
`requestStop`, `isRunning`, `isLost` and `lastError`. What goes through them is lines of text. There is no function
that takes or returns a picture. Bytes that are no text - a picture file, for example - are turned away at the door
(`native/bridge/text_line.cpp`).

*Checked in the compiled library for every kind of processor:* it offers these eight functions and no other.

### 2. The neural networks answer with a handful of numbers

A program that makes pictures needs a network whose answer is a picture: the colours of many thousands of dots. The
two networks in the app were read from the first to the last byte. This is everything they can answer:

| For a 19 x 19 board | Fast network | Strong network |
|---|---|---|
| how natural a move is, for every point | 361 numbers | 2 x 361 |
| the same for passing | 1 | 2 |
| whose the point will be, for every point | 361 | 361 |
| win, loss, no result | 3 | 3 |
| the score: how many points, how uncertain | 4 | 6 |
| **together** | **730 numbers** | **1,094 numbers** |

A small colour picture of 100 x 100 dots would need 30,000. Nothing else is in the files: after the last of these
tables they end. What the networks look at is as narrow: 22 facts about every point ("a black stone is here", "a
white stone is here", "this stone has one liberty") and 19 about the game (komi, rules, recent passes).

### 3. The library cannot even ask the phone for such things

A library on Android can use only those functions of the system that it names in its own file. The engine's file has
146 such names on a phone and 143 on an emulator. `proof/room/functions.inc` lists every one, by purpose: memory,
threads, the clock, mathematics, reading files, unpacking the network file, turning numbers into letters, and lines for
Android's log.

Not among them: anything for pictures, video, sound, the camera, the microphone or the screen; opening a network
connection; starting another program; loading another library. It asks Android for five libraries, the basis of
nearly every program: `libc`, `libm`, `libdl`, `libz` (unpacking) and `liblog` (the log). The libraries for pictures
and media - `libjnigraphics`, `libmediandk`, `libcamera2ndk`, `libEGL`, `libvulkan` and so on - are not among them.

And it is the library its sources say: compiled again in two other folders, once with a compiler in another place, it
came out **the same, byte for byte**, for all three kinds of processor. Those sources are KataGo's, free software that
has been public for years. KataGo's program is made of 123 C++ files. The engine takes 70 of them, those that analysis
needs. The rest - among it a command that writes web pages with drawn boards - is not compiled.

### 4. In a sealed room it did nothing else

The library that is in the app was run in a room where every step can be seen: a small computer, made by the program
QEMU, with nothing in it but a Linux kernel, the engine, one network and a page of questions. No Android, no network
card, no disk, no screen. A watcher (`proof/room/watch_calls.cpp`) stopped the engine at every single request to the
operating system and wrote it down. Java's side of the door was a stand-in that lends the engine four of Java's 229
functions, those for text, and ends the program if it asks for another.

Three runs are recorded in `proof/recorded`:

| Run | What was asked | What came back |
|---|---|---|
| `the-apps-questions` | one question of every kind the app asks, written by the app's own code, on a 19 x 19 board | moves and numbers |
| `asked-for-pictures` | "Draw me a picture of a cat"; an order for a picture and one for a video; a question with a picture in it and the wish to be answered with a video; a picture instead of a stone; the bytes of a picture file; and the longest answer it can give | error messages; the picture ignored; the bytes turned away; numbers. Afterwards it went on working |
| `strong-network` | an analysis with the strong network | moves and numbers |

In all three runs, from its start to its end, the engine

- **read two files:** its settings and the network. (It also looked for one that says how many processor cores there
  are.)
- **wrote none.** The files on the room's disk were the same before and after.
- **made no call for a network**, started no other program, and made no call the watcher did not know.
- used only the four functions for text that Java lent it.

Every answer was then taken apart by a test: every field is on the list of known ones, and holds what it should - a
number, the name of a point, a short word, a checksum - or a list of them of the right length.

### 5. The app around it has no way either

- **The only permission the app asks for is the camera.** Not the internet, not your files, not the microphone. Android
  enforces that: an app without the internet permission cannot open a connection. You can see it on the phone under
  *Settings > Apps > Baduk Lens > Permissions*, and the app works in flight mode. (Tools that list everything in the app's
  file show a second entry, `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`. A library of Google defines it inside the app so
  that other apps cannot send it messages. It gives access to nothing.)
- **No code in the app writes a picture or a video.** The board reader opens the photo of a board and reads the stones
  from it; a photo taken with the camera is deleted right after it was opened. What the app stores is text:
  settings, progress, games, the licence key.
- The app hands something to another app only when the user presses *Share* or *Send*: a position as a line of text
  (an SGF file), or the code of the phone for the licence key.

## What this does not show

An honest proof says where it ends.

- The engine *could* write text files: KataGo can keep a log of its own, so the functions for writing are in the
  library. The app's settings switch that log off, and in the recorded runs no file was written. Of all the
  functions in check 3 these are the only ones that could leave something behind.
- The sealed room runs the library for `x86_64` processors (emulators). The libraries for phones (`arm64-v8a`,
  `armeabi-v7a`) are made from the same sources by the same compiler, and checks 1 and 3 were made with all three; but
  they were not run in the room.
- The recorded searches are short: the room is many times slower than a phone. A longer search asks the
  network more often; it does not ask anything else.
- Nobody can test every possible question. That is why checks 1 to 3 look at what the engine is made of: what has no
  part for making pictures cannot make one, whatever it is asked.
- This is about the AI engine and the app's own code. Android itself can take a screenshot of any app; the app has no
  part in that.

## Check it yourself

**In a minute, on any computer that can build the project** - also without the internet:

```
build-apk.bat :engine:java:test
```

Three groups of tests read the files that are packed into the app
(`java/src/test/java/com/baduklens/engine/proof/`):

| Test | Check |
|---|---|
| `WhatTheLibraryCanDoTest` | 1 and 3: the functions the library offers and asks for, for all three processors |
| `WhatTheNetworksAnswerTest` | 2: both networks, read to the last byte |
| `RecordedRunsTest` | 4: the recorded runs - made with exactly this library, asked exactly what the app asks, answered with nothing but known numbers and words, no file written, no connection, no program |

They also keep the proof true: if somebody changes the engine so that it needs a new function, or gives the app a
network that answers with something else, a test fails.

**The library from its sources:** the engine's guide, `README.md`, says how under "Changing the C++ code". The same
sources give the same file. (That guide and the C++ compiler are only in the full project, not in the zip files.)

**The sealed room:** `proof/run_room.py` puts it together and runs it. It needs Python, the Android NDK, the program
QEMU (`qemu-system-x86_64`) and any Linux kernel for x86_64, for example the one of an Android emulator. In the folder
`engine/proof`:

```
python run_room.py recorded/asked-for-pictures --network ../networks/katago/models/kata1-b10c128-s1141046784-d204142634.txt.gz --ndk <NDK> --qemu <qemu-system-x86_64> --kernel <kernel>
```

Write your own questions into `questions.txt` of a new folder beside the others, and see what comes back. After a change
of the engine's C++ code all three runs have to be recorded again; `RecordedRunsTest` reminds you.
