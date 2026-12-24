---
layout: post
title: "Wasting time: Bad Street Brawler Remade"
image: /assets/img/bsb-brawler-face.png
tags: ai agents decompilation reverse-engineering assembly dos games typescript nostalgia
---

While most developers are out to build yet another harness, cool 3D videos built from code, and WebGL-powered games, I decided to take the other path and rebuild one of my favorite childhood games: **Bad Street Brawler**, a 1987 DOS beat-'em-up from Beam Software, published by Mindscape.

The whole game is seven files. `badstr.exe` is 45K bytes, then there are a few `.dat` and `.pic` files with the graphics and a text file with some notes. That's it. You play as a shirtless blond man in yellow underpants, you walk right, and everybody on the street wants a piece of you.

![The original game, EGA mode](/assets/img/bsb-original-ega.jpg)

I did not want to simply put the binary in an emulator, as that has been done before and it's not fun. So I took that `.exe` apart, and then I rebuilt the game in TypeScript so it runs in a browser, on a plain canvas -- a new game that has to **play like the old one**.

# Decompilation

The first weeks of this project were the decompilation, and they were not very exciting. A bunch of Ghidra scripts, a bunch of Python that checks what Ghidra spit out, and a catalogue of every routine that came out.

The result was a map. The original executable is a plain MZ DOS program, no packer. Entry point at `0000:834C`, `10021` recovered instructions, `298` routines and fragments that all needed a contract and a reason to exist. Ghidra also gave C-like pseudo-code for everything which was synthesized from assembly. **In most cases it was just wrong**.

The fact that I still remember my 8086 assembly helped. A compiled DOS program does things that do not survive being turned into C:

- a routine at `8264` that pops its own return address, copies four inline bytes that sit right after the `CALL`, and pushes the advanced address back. The arguments live in the code stream. Call it through the thunk at `7ADD` and you resume seven bytes after the start of the `CALL`, not three,
- an `INT 21h` with `AH=4Ch` at `8364`, followed by what looks like code and is in fact an error message,
- dispatch tables the decompiler cannot see, and callbacks assembled at runtime out of entity state (63 literal script callbacks had to be seeded into the analysis),
- a Ghidra language definition that prints the register operands of opcode `8E /r` in reverse order. The semantics were right, the listing was backwards,
- `void(void)` functions whose real return value is the **flags register**.

The agents did a huge amount of the grinding: tracing readers and writers of every global, writing probes that run the original instructions with controlled inputs, annotating, documenting.

I have since dropped all the intermediary artifacts but what I was given was a big chunk of json, markdown and assembly files with some sprinkles of C.

![The original sprites, as extracted](/assets/img/bsb-original-sprites.png)

# Enforcing faithfulness

The decompilation process resulted in me having a bunch of code, but it did not prove that the game **felt** the same, and "feels the same" was a core premise of my effort.

**So I recorded the original.** I ran the game in DOSBox-X and recorded the gameplay, meticulously, so the remake had something to be measured against that at each and every step afterwards. And the same `badstr.exe` also ran instruction by instruction under an x86 emulator (Unicorn) that acted as a test oracle.

The recordings then became replays. This is the opening fight used in the tests, as a tape of key presses and the frame each one lands on:

```js
// Input edges are applied immediately after the numbered stage frame has been presented.
const fight = [
  [1, 'ArrowRight', true],
  [25, 'Enter', true],
  [112, 'Enter', false],
  [112, 'ArrowRight', false],
  [118, 'ArrowUp', true],
  [118, 'Enter', true],
  [144, 'Enter', false],
  [144, 'ArrowUp', false],
];
```

I could replay this "tape" with the new TypeScript version, same clock, same random seed, and then compare:
* **Every byte** of video memory: 16 KiB of packed CGA, or all 64K color indices of EGA,
* **Game state** with all its variables,
* **Speaker** output that matched the expected original.

It got a bit out of hand, to be honest. 600 frames across all ten stage variants in both graphics profiles. Death-and-continue routes for the deep levels. The title menu and the attract demo. Two-player games, the stage cards, the end of a game, all ten level endings. But at least it wasn't me doing that -- **poor codex**...

The reason I had this setup was to keep a **correct baseline to compare against**. I have tried a few times to refactor parts of the game and in all cases the agents would go off script and change things that broke the combat, or unit spawns or the music. Having this consistent replay gave me the peace of mind that things won't just get broken randomly.

# One change at a time

My first attempts were the obvious ones: take everything the decompilation gave me and have the agents rewrite it as native TypeScript, in one go. But then I found that colours were off, level openings were wrong, death behaved differently, a bomb and an extra life dropped at the same time (the original never does that), and the sound was broken. And all the tests were green, because they did not cover any of that.

So I threw that away. The repo has a note about it dated the 15th of October: _"The broad native actor/level/Canvas rewrite was reverted."_ From there on the rule was **one component per step**. The process became iterative: capture what the component does today, run the old and the new implementation with the same input, the same random seeds and the same clock, compare frame pixels, game events and sound requests, and only remove the old code after they match. Then a checkpoint, then the next one.

The rule ended up written down in `AGENTS.md`, where the agents read it every single time:

> Keep a recoverable Git checkpoint for each accepted change. Reproduce the affected behavior before editing. Use the same input, clock and random choices when comparing results. Check the first changed event and its effects on timing, visible poses, score and sound.

and

> Preserve update order, facing at refresh, linked follow-ups, suspended generators, mutually exclusive drops, checkpoints and sound sequencing. Trace the consumers of a stored value before removing it.

An agent that was not asked to touch the combat should not touch the combat, and the replays are what made that enforceable.

# The original has a scripting engine inside

Something I did not expect after the reconstruction in my "*Typescript-ish C-like Assembly*" port: the game is not really one program. It is a small engine and a lot of data that tells the engine what to do. The levels are streams of commands that the engine interprets (spawn this enemy, wait until the camera passes that mark, hold the screen until everybody is down), and so are the enemies' behaviours. The recovered analysis has separate lists of opcodes for stages and for entities, and callbacks assembled at runtime from the state of those entities.

I took this idea and came up with a solution that would satisfy my own requirements - to make things readable. It's a state machine so let's use JavaScript's `yield` functionality to help out.

```ts
*play(scene) {
  yield* scene.spawn(thug, 'First opponent', fromRight);
  yield scene.waitPast('reinforcements');
  yield* scene.spawn(thug, 'Reinforcement', fromRight);
  yield* scene.arriveAt('granny-pair');
  yield* scene.spawn(thug, 'Thug with granny', fromRight);
  yield* scene.spawn(granny, 'Granny', fromRight);
  yield* scene.arriveAt('first-guard');
  yield* scene.focus('Newsstand guard', function* (focus) {
    yield* focus.spawn(thug, 'Newsstand guard', rushFromRight);
    yield focus.waitForEnemies(thug, 'Clear the newsstand', fromRight);
  });
},
```

Each `yield` is a state of the state machine that the old bytecode kept in tables of cursors and saved return addresses. 

Enemies went the same way: their behaviours are generators too, which is why the guide insists that same-update continuation, next-update pauses, retries and cancellation are all **preserved** -- those are the places where a generator can quietly do something that the original did not.

# From blobs, to BMPs, to PNGs

The original graphics are packed raster data inside the DOS files, drawn straight into video memory in CGA or EGA format. The first step was to get them out as individual indexed BMP files: `476` of them, named after what they show. The reconstructed game still drew the way DOS did, with packed spans and a cache of tiles in memory, but at least I could open every picture in an image viewer.

The city scenery went next. The original builds the street out of `256` little tiles, painted column by column by dedicated routines. Those were replaced by five authored panoramas, baked from the original viewports, with small patches for the checkpoints, and all 256 city bitmaps were removed. The game now draws into one indexed picture and presents it. Then the sprites became **indexed PNGs**, where a pixel is simply the colour it is drawn in and one index means *transparent*.

After that, the sprites were repainted at full resolution (edges smoothed with Scale2x, shaded from the upper left) -- but the **original sprites were kept** in the tests, because the checks against the DOS recordings still drew them.

# Pulling it all apart

The original DOS game that draws straight into video memory and has no reason to separate rendering from gameplay. In order to get this game maintainble I needed to break apart all its components into clear and separated modules, Getting there took many refactors, done internally again and again. The rule at the end is simple: drawing, resizing and waiting on a still screen must never advance a street. One `Renderer` draws a list of layers, and the game decides when to run a turn.

Streets went the same way. A street is one file, one `street()` call, with its units, time limit, attacks, panorama, marks, checkpoints and its generator scripts. Then the street got its own playfield: slots, roster, spawner, camera, shake. Units went further. Every enemy, prop and projectile is declared with its own artwork, behaviour, attacks and reactions in its own folder, with its own `tuning.ts` for odds and lap counts.

By the end I had things well separated so that meant I can write tests against each individual component. The new tests captured the functionality that was current, but the fact that I had the old recording tests guaranteed that the new tests would capture the correct assumptions.

# Not every quirk deserves to live

The original has bugs. Real ones, and a lot of quirks that only exist because of how a 1987 DOS program has to squeeze everything into bytes. At the start I preserved all of them, because they were in the original and the replays said so. Later I decided that "it was in the original" is not a good enough reason to keep something, and I removed the ones that only added complexity.

A few examples that the repo documents:

- a freshly cancelled counted command that advances **into the middle of an instruction operand**,
- a negative byte used as a sentinel value in the spawn cursor,
- reads outside of the seven-column pool, and writes into code and lookup bytes,
- positions and clocks that wrap at 256 because that is how big a byte is, and a counter that stores "time remaining" as an encoded negative number,
- the punch sound that never plays, because of a priority mix-up.

None of that is _gameplay_. Nobody ever played Bad Street Brawler for the sake of a wrapping byte. And every one of them dragged some extra code behind it to stay compatible, so removing them made the code shorter and a lot easier to read: plain numbers instead of wrapped bytes, and a saved position and a positive count instead of a negative encoding. The replays had to learn about each departure too, so that they still compare what matters.

# The sound took many tries

Sound turned out to be the hardest thing to get right. The original is a PC speaker: one square wave, a timer chip, and a sequencer that switches between voices fast enough to pretend there are more. Comparing bytes does not tell you whether a punch sounds like a punch.

So we iterated. A lot. The agents would try something, I would listen and either approve it or ask for changes (slower, rounder, more thump, less beep), and they would go again. Some of the changes were departures from the original that I approved on purpose -- the original's punches, for one, never sounded at all, because of a priority bug. The replays take those departures back before comparing, so the rest stays honest.

The last big change was moving the effects to **WAV files**. They were synthesised in the page when first asked for, and on a busy machine that stalled the game. Now they are baked from their scores ahead of time, and the scores are still in the repo if you want to edit one.

# And then I changed everything

With the baseline in place, I could start changing things on purpose. The remake is **not** the original anymore, the first line of its `AGENTS.md` says so:

> This is its own game, inspired by Bad Street Brawler. It does not have to match the original.

What I really wanted to keep was the **feel** of the original, and the feel of Bad Street Brawler is that it is _ridiculous_. So I wrote down what can and can't be in the game. The art direction document is called "Everything has to be ridiculous": every character, prop and screen gets a joke (the scoreboard loses teeth when you get hit), art is ink outlines, broad shapes and loud flat colours, and glossy tournament poses, cinematic lighting and neon gradients are out.

I also redid the `AGENTS.md` and added **skills** that the agents have to follow whenever they add something new: one for units, one for streets, one for UI, one for sounds and one for verifying gameplay. Adding new artwork or a new level goes through them, so a new enemy comes out with the same rules, standard tests and sense of humour as the old ones.

So the art was redone (illustrations made with OpenAI ImageGen and adapted for the game). There is a cat that jumps on your face. There are fourteen streets instead of ten. And there is a **Punch Lab**, a little gym where you can try every move on every enemy and listen to every sound. The core of the fighting is still the original's.

![A gorilla, a banana and a clown](/assets/img/bsb-remake-gorilla.png)

![The cat is on his face and the cat lady is calling it](/assets/img/bsb-remake-cat.png)

![A kick that lands on a thug and on Granny, who shouts BRUTE!](/assets/img/bsb-remake-granny.png)

And the fourteen streets, one after another:

![The fourteen streets](/assets/img/bsb-streets.webp)

# See it move

Here is the trailer, with sound if you want it:

<video controls preload="metadata" poster="/assets/img/bsb-remake-gorilla.png" style="width:100%;max-width:100%;height:auto;">
  <source src="/assets/video/bsb-trailer.mp4" type="video/mp4">
  Your browser does not do video, but the game link below should still work.
</video>

# Now what?

Go play it at [pavkam.dev/bsb](https://pavkam.dev/bsb/), press **Enter**, and try not to hit old people.

**Cheerios!**
