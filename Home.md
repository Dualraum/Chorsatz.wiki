Welcome to the [Chorsatz](http://dualraum.github.io/Chorsatz) wiki!

## Inputs

In the input fields, you can specify a series of chords, which can be either triads or quadrains.
The exact syntax on how to specify your desired chords is described in [[Chord input syntax]].

## Generation

In each time slot, the notes of the quadrain need to be assigned to the voices.
In the case of a quadrain, there are 24 different possibilities, and in the event of a triad one note is duplicated for the base for a total of 18 possibilities.
Of course, if you manually specify a base note (see [[Chord input syntax#manual base note]]), the number of possibilities goes down a bit.
On the other hand, there are often multplice choices for the pitch of a note even within a voice (for example, there are two Cs in soprano) which increases the number of possible choices each step.

The programm then builds a tree out of all of these choices with number of levels equal to the number of chords specified.
If at any point during the generation of the tree the current branch satisfies any of the [[Exclusion criteria]], the generation of this branch is aborted, reducing the required time.
After the tree has been completed, all full tree-leaf branch consist of a series of 4-note blocks, wehre each block consists of four notes along with their octave/pitch, one for each voice.

All of these series are then scored according the the [[Scoring criteria]] and displayed in order, with lower scores ('better' series) showing up higher.
These results are shown both as sheet as music and as a table of notes.
