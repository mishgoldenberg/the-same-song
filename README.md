# Make a 3D cartoon where the music is really played, with Claude

This is how "The same song" was made: a dad plays one song badly, every day, until the wedding, when he plays it right. Claude wrote the code for the people, the piano, the movement and the notes themselves.

You don't need to read music or know how to code.

## What you need

- **Claude Code**: Claude that can work with files on your computer. See [claude.com/claude-code](https://claude.com/claude-code).
- **Blender**: free 3D software from [blender.org](https://www.blender.org). Claude runs it for you.
- **FFmpeg**: free, joins pictures and sound, from [ffmpeg.org](https://ffmpeg.org).
- **A graphics card** if you want knitted jumpers and real-looking hair.

## Step 1: Find the sound your family can't escape

A song, a whistle, a phone ringtone, a joke told every Friday. Then decide when it finally matters.

> I want to make a one-minute vertical cartoon about my dad, who plays the same song on the piano every day, badly. Tell it from the son's side, in short spoken lines. Make it funny first, then warm. Something new must happen on every line. End with a choice between A and B for the viewers.

## Step 2: Write the tune before you animate

This is the trick in this film. The tune is a list of notes with times, and the same list moves the fingers. So the hands always match what you hear.

> Write a short, simple tune of our own, not an existing song. Save it as a list: which key, when, how long, which hand. Make two versions from the same list: a clumsy one with wrong keys and late notes, and a good one. Turn both into piano sound.

Use your own tune. A famous song belongs to somebody, even if you play it yourself.

## Step 3: Design the people, pictures only

> Build the dad and the son in Blender with Python scripts. Big round heads, large warm eyes, short round bodies, soft bright light. They are our own characters, so don't copy any existing ones. Show me three pictures: the dad at the piano, both together, and the wedding.

Check where the camera is. We first filmed the piano from behind, and it looked like a big green box. From the side you see the keys, the hands and both faces.

## Step 4: Let the notes move the hands

> Animate the dad from the note list. Each hand goes to its key just before the note, presses on the note, and lifts after it. His head and body move with the beat. Then make a small, rough preview of the whole film with sound.

Look for:

- fingers that go through the keys
- people standing inside each other at the wedding
- a face hidden behind a hat, a cake or the piano

## Step 5: Make the voice and mix the sound

> Make the voice with a free text-to-speech model that runs on my computer. Keep the piano quiet while somebody talks, and let it be louder in the gaps.

We used [Chatterbox](https://github.com/resemble-ai/chatterbox). Only copy a real person's voice if they said yes.

## Step 6: Make the final video

> Render the full film at 1080 by 1920 and 30 frames a second. Save every picture as its own file, so you can carry on if it stops. Then add the captions and the sound.

This can take hours, so leave it running overnight.

## Before you post

- Watch it once on your phone with sound, and once without.
- Label it as made with AI.
- If it is about your real dad, show him first.
