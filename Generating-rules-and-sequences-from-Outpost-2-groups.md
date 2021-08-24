Outpost 2 has an unusual way of defining its sprites, with many separate overlaid images forming a single animation. The sprites are defined in the Outpost 2 file `op2_art.prt`. It would be lot of work for us to convert this data manually to OpenRA's sequence format, so instead we have a mapping file and a utility command that reads the mapping file and `op2_art.prt`, and spits out OpenRA compatible sequence yaml (and rules yaml too).

The mapping file is the one you'll be working with - it's located at:
```
mods\openop2\op2-groups.yaml
```

Edit this file, and run the file `create-sequences.cmd` (Windows only), or run the utility command:
```
--create-sequences
```

This will read your modified `mods\openop2\op2-groups.yaml` and the Outpost 2 file `op2_art.prt` and generate several output files:

- `sequences/sequences-generated.yaml`
- `rules/rules-generated.yaml`
- `rules/rules-example.yaml`

You shouldn't edit these files directly! You will need to modify the mapping file instead. If there's something output to these files that you don't want to happen, you might want to talk to me on Discord and I'll see if I can sort out what you need.

### Getting an Outpost 2 group into OpenOP2

![op2art viewer](https://drogoganor.net/op2/wiki/op2artviewer.png)

To add or modify a unit, first you'll need to find the art using the `op2art Viewer`, an Output 2 utility which can be found elsewhere. Find it and make note of the group ID (in the image above, it's 1845).

Then, edit your mapping file `mods\openop2\op2-groups.yaml` and search for that ID:

```yaml
eden-command-center:
	ActorType: Building
	CreateBaseActor: True
	CreateExampleActor: False
	Sets:
		Sequence: idle
			Start: 1845
			Length: 1
			OffsetX: 1
		Sequence: damaged
			Start: 61
			Length: 1
			OffsetX: 1
		Sequence: damaged2
			Start: 62
			Length: 1
			OffsetX: 1
		Sequence: make
			Start: 70
			Length: 1
			OffsetX: 1
		Sequence: die
			Start: 194
			Length: 1
			OffsetX: 1
		Sequence: icon
			Start: 1108
			Length: 1
			OffsetX: -23
			OffsetY: -23
```

Here we can see the Eden command center is already defined as `eden-command-center`, and this animation is used in Sequence: idle: `Start: 1845`.

If you can't find your group ID, you might have to add your own block like the above, titled however you like. `eden-command-center` is the actor and also sequence name.

### Group flags

```yaml
eden-command-center:
	ActorType: Building
	CreateBaseActor: True
	CreateExampleActor: False
...
```

- `CreateBaseActor`: Whether to create a template actor of the form `^eden-command-center-generated`. This will be output to the rules file `rules-generated.yaml`. This will not appear in game or the editor unless you inherit from it. (See `rules/vehicles.yaml` for an example.) You generally want this set to true always.
- `ActorType`: Building/Vehicle/Decoration - This is used when generating an example actor (see below), to determine what type of unit it should behave like. If you set `CreateExampleActor` to false, this doesn't do anything.
- `CreateExampleActor`: Whether to create an example actor that will appear in the editor and in-game. This actor is output to `rules/rules-example.yaml`. If you want to properly fill out your actor, you will set this to false and manually define your actor in `rules/vehicles.yaml` or similar.

### Sequence flags

```yaml
...
Sequence: icon
	Start: 1108
	Length: 1
	OffsetX: -23
	OffsetY: -23
...
```

- `Start`: Refers to the Group ID you obtained from the op2art viewer for your sprite.
- `Length`: Not the number of frames, but the number of directions for that sprite. If a sprite has 8 facings, set `Length` to 8.
- `StartOffset`: Confusingly named (and not shown in this example), this is an angle offset for directional sprites. For Outpost 2 sprites, this is one quarter of the number of facings. So if your sprite has 16 facings, set `StartOffset` to 4, for 8 facings, set it to 2, etc.
- `OffsetX`, `OffsetY`, `OffsetZ`: Manual world offsets if you need them.
- `UseFile`: The name of a png file compatible with the OpenRA PngSheet specification. This will make `Start` be the frame offset in the png sheet and the `Length` be the length of the animation. `StartOffset` isn't required if you specify `UseFile`. This was required to include an `icon` sequence for each buildable actor, and might be useful to externalize other sequences.

### Regenerating the sequences and rules

Once you've edited your `mods\openop2\op2-groups.yaml` file, always remember to generate the sequences and rules files.

You can do this by running `utility.cmd` and entering the command `--create-sequences`, or you can run Windows cmdlet at: `mods\openop2\create-sequences.cmd`.

If your syntax is all good it should report it's written files to:

- `sequences/sequences-generated.yaml`
- `rules/rules-generated.yaml`
- `rules/rules-example.yaml`

Start OpenOP2, and you should see your changes in-game.