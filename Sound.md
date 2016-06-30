# Game Audio System

The audio was designed to provide an immersive experience to the player. In order to do this, the audio system was designed so that each time the game is played, the sounds listened by the player are unique. Furthermore, different sounds play whether it's day or night.

Here's the example of the implementation of forest night animals sound cue:

![Audio System 1](http://i529.photobucket.com/albums/dd332/JPMMaia/DJCO/AudioSystem1_zpsppv7sma2.png)

In this example, for each 3 to 7 seconds (delay node), a new sound is selected (random node). This sound is modified by the modulator mode which varies its pitch in the range [0.5, 1.5] and its volume in [0.95, 2.0].

In addition to this sound cue, there's a main ambient sound cue which is playing in loop.

Some sounds have samples like [this forest sound sample](https://web.fe.up.pt/~ei11103/The%20Forest%20Guardian/Sounds/forest%20sample.wav).

# Sounds list

## Ambients

### Forest

Day:
* [Birds (singing)](https://web.fe.up.pt/~ei11103/The%20Forest%20Guardian/Sounds/Ambients/Forest/Day/SW_Birds.wav)
* [Birds (flapping)](https://web.fe.up.pt/~ei11103/The%20Forest%20Guardian/Sounds/Ambients/Forest/Day/SW_BirdsFlapping.wav)
* [Crows (1)](https://web.fe.up.pt/~ei11103/The%20Forest%20Guardian/Sounds/Ambients/Forest/Day/SW_Crows1.wav)
* [Crows (2)](https://web.fe.up.pt/~ei11103/The%20Forest%20Guardian/Sounds/Ambients/Forest/Day/SW_Crows2.wav)
* [Eagle](https://web.fe.up.pt/~ei11103/The%20Forest%20Guardian/Sounds/Ambients/Forest/Day/SW_Eagle.wav)
* [Woodpecker (1)](https://web.fe.up.pt/~ei11103/The%20Forest%20Guardian/Sounds/Ambients/Forest/Day/SW_Woodpecker1.wav)
* [Woodpecker (2)](https://web.fe.up.pt/~ei11103/The%20Forest%20Guardian/Sounds/Ambients/Forest/Day/SW_Woodpecker2.wav)
* Wind
* [Forest day ambient](https://web.fe.up.pt/~ei11103/The%20Forest%20Guardian/Sounds/Ambients/Forest/Day/SW_MainForestDay.wav)

Night:
* Bats (2)
* Birds (2)
* Fox
* Owls (2)
* Squirrel (2)
* Wolfs (2)
* Forest night ambient

### Lake

Day:
* Ducks (2)
* Swans (2)
* Lake day ambient

Night:
* Frogs (3)
* Lake night ambient

## Characters

### Tork

* Dying
* Fainting
* Grass walk footsteps (4)
* Grass run footsteps (4)
* Stone walk footsteps (4)
* Stone run footsteps (4)

### Enemies

* Dying (3)
* Scream (5)
* Grass walk footsteps (4)
* Grass run footsteps (4)
* Stone walk footsteps (4)
* Stone run footsteps (4)

## Items

* Pickup item

### Bow

* Bow fly (2)
* Bow hit
* Bow pull
* Bow release (3)
* Bow shoot (3)

### Sword

* Sword attack (3)
* Sword hit (13)
* Sword pickup
* Sword swipe

### Portal

* Portal presence
* Portal destruction

### Checkpoint

* Checkpoint presence
* Checkpoint disappear (2)

## User Interface

* Open inventory
* Close inventory
* Button hover
* Button click

[baseURL]: https://web.fe.up.pt/~ei11103/The%20Forest%20Guardian/Sounds/