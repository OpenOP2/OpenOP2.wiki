For the sake of getting OpenOP2 up and running, I have populated `mods\openop2\op2-groups.yaml` (the "mapping file") with a lot of group definitions to populate our generated sequences and rules files.

The mapping file is the main file you will want to work with for getting original sprites into OpenOP2. I have explained how to use this file in some capacity in [this wiki page](Generating-rules-and-sequences-from-Outpost-2-groups). But this page will show a typical example of how to take one of my generated "example" actors and customize it in it's own separate yaml file.

First, we will look at the Earthworker. In the current build, if you hover over the Earthworker you can see it's called "Example Vehicle":

![example vehicle](https://drogoganor.net/op2/wiki/example-vehicle.png)

### Where is this actor defined?

If we open the file `mods\openop2\rules\rules-example.yaml` and search for "earthworker", we find this entry:

```
eden-earthworker:
	Inherits@generated: ^eden-earthworker-generated
	Inherits: ^StubVehicle
```

This is where this actor is currently defined. The line:

```
	Inherits: ^StubVehicle
```

Refers to an template definition included at the top of this generated file:

```
^StubVehicle:
	Inherits: ^Vehicle
	Tooltip:
		Name: Example Vehicle
	Selectable:
		Class: E1
	Voiced:
		VoiceSet: GenericVoice
	Valued:
		Cost: 150
	Health:
		HP: 100
	RevealsShroud:
		Range: 8c0
	Mobile:
		Speed: 78
```

Note that you shouldn't edit this file. This is a generated file containing the bare minimum set of [traits](https://docs.openra.net/en/latest/release/traits/) needed to get this unit working in-game on a basic level.

### Getting rid of the example actor

So how do we customize our Earthworker? Make it move faster, change the cost, make it actually do something?? Well, we have to alter the mapping file (`mods\openop2\op2-groups.yaml`).

Open this file and search for "Earthworker":

```
eden-earthworker:
	ActorType: Vehicle
	CreateBaseActor: True
	CreateExampleActor: True
	GroupIndexRemapping: 0,2,1,3,6,7,5,4
	Sets:
		Sequence: idle
			Start: 1811
			StartOffset: 2
			Length: 8
		Sequence: idle2
			Start: 1146
			StartOffset: 2
			Length: 8
		Sequence: build
			Start: 1703
			StartOffset: 2
			Length: 8
```

Change this line:

```
	CreateExampleActor: True
```

To:

```
	CreateExampleActor: False
```

And then re-run the Utility command `--create-sequences` (by running `utility.cmd` in the root directory).

### Creating your own Earthworker actor

Next, you'll need to add a definition to the file `mods\openop2\rules\vehicles.yaml`. There are already definitions in this file that you can examine if you need a guide. For this example we will add an entry much like the example file actor earlier:

```
eden-earthworker:
	Inherits@generated: ^eden-earthworker-generated
	Inherits: ^Earthworker
```

Note that `^StubVehicle` is now `^Earthworker`. This is the template of how earthworkers will behave for both Eden and Plymouth. You'll need to create it. Go to the top of the file and create your own template for the earthworker, something like so:

```
^Earthworker:
	Inherits: ^Op2Vehicle
	Buildable:
		Queue: Vehicle
		BuildPaletteOrder: 30
		#Prerequisites: ~techlevel.infonly
		Prerequisites: ~vehicles
		Description: Can clear rough terrain so it can be built upon.
		IconPalette: 5
	Voiced:
		VoiceSet: EarthworkerVoice
	Valued:
		Cost: 400
	Tooltip:
		Name: Earthworker
	Health:
		HP: 5000
	RevealsShroud:
		Range: 7c0
	Mobile:
		Speed: 72
```

Now, you can customize this `^Earthworker` template as you need to. Try setting the Mobile: Speed property to something really high!

Later you will also need a block for the Plymouth earthworker, something like:

```
plymouth-earthworker:
	Inherits@generated: ^plymouth-earthworker-generated
	Inherits: ^Earthworker
```

And that's it! Your Earthworker should be available to be built in game, and will have the properties you set in the `^Earthworker` template.