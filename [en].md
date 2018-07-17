    	
The [DYCI2 library](http://repmus.ircam.fr/downloads/docs/DYCI2_library/) was designed for improvisation and style imitation: it works on sequences of abstract labels (e.g. chord labels, etc.) matching segments of a memory. DYCI2 produces new sequences by recombinations of these memory segments, given a scenario expressed as a sequence of labels, and keeping some properties learned from the memory. 

<!-- A new aspect of this is that when you makes a new generation, you can drive this generation, with a lot of parameters, find the best correspondance between sequences, following a given scenario, so that is not completely randomized. You will find here some precisions about how using DYCI2 in OpenMusic. -->


# Basics

The main object in **om-dyci2** is **DYCI2GENERATOR**. It is initialized with a memory (list of "segments") and a sequence of labels indexing this memory (=> two lists of the same length).
Currently **DYCI2GENERATOR** only support strings as memory segments and labels.

In the simple example below the memory is a simple list of 9 segments ("s1", ..., "s9") indexed by an alphabet of 3 labels ("A", "B", or "C").
Once the generator is initialized, a query can be made using the **dyi2query** function, and a new list of labels driving the sequence called the _scenario_.

<img src="./Images/dyci2basic.png" align="middle" width=60%>

The patch _dyci2generator-basic_ provided with the library reproduces a similar example.


# Musical sequences

In most case with real musical sequences, the memory will simply consist in indices or time markers indicating the beginning and end time of each segment.
These markers can correspond from to the markers in an audio file, chords or other events in a MIDI sequence, etc. (see examples below).

Depending on the application at hand, a first trick will be to convert both the list of time markers and the corresponding labels into lists of strings suitablme to initalize a DYCI2Generator. A second trick will be to recombine a sequence from the new list of memory segments. 

Two cases are covered in teh library examples: a segmented and labelled audio file, and a MIDI file including text labels.

# Audio file

Let's start with an OM audio file (SOUND object) containing labelled markers.

<img src="./Images/sound-markers.png">

In o7, markers and labels can be set and extracted using the **:markers** inputs of the SOUND box. Labeled markers are output as a list of ((time "label") (time "label") ...). 
From this list needs to be gereated:
* A list of segments formatted as strings: ("(t1 t2)" "(t2 t3)" ...)
* A list of labels

<img src="./Images/markers-to-dyci2.png">

The result of a query is a new list of ("(ta ta+1)" ... "(tx tx+1)" ...).
From this list needs to be retrieved and sequenced segments if the original audio file.
This can also be done using standard OM audio tools.

=> See the patch _dyci2generator-audio_ provided in the library



# Get labeled memory from an audiofile

On a .wav file, use AudioSculpt in order to create by yourself markers and labels: so, in your markers information, fill the correspondant label (cmd + i), in the `Label` square. These labels can be for instance chords, notes, tones or shades. If many markers following each other have the same labels, you can only fill the first maker with the corresponding label and fill then the first marker whose label is different, OM will understand that empty labels are like the previous not empty. Save it then in a .sdif format.
![AudioScuplt example](Images/AudioSculpt.png "Markers & labels")




Loading memory in OM
-
### .wav file
![Loading memory](Images/Chargement.png "Loading memory")
Unlock these four boxes (b) and evaluate the `file chooser` boxes. On the first, which is connect to the `sdiffile` box, your .sdif file: the one you saved earlier. On the second, choose your audio file in a .wav format. Lock these boxes, evaluate the remaining boxes, then lock them.


### .midi file





Making a generator
-


### .wav file
#### Getting labels
With the `GetLabels` patch, whose two input are connected to the `sdiffile` box, you formate your .sdif file, then you collect in the first output your labels like `( ("nil" "nil" ... "C" "C" "A" "A" "G" "G" "G" ...)` for our example, and in the second your segments corresponding to your labels.  
![Labels output](Images/SortieLabels.png "GetLabels output")


#### Making a generator
We use for this the `dyci2generator` command. On the `MEMORY` spot, connect your segments list, formatted like `("(start1 end1)" "(start2 end2)"...)`. On the `LABLS` spot, connect your labels list, formatted like `("lab1" "lab2"...)`. This box gives us in the `self` spot an element from the DYCI2 Generator class which is made for queries.  
![Making a generator](Images/MakeGen.png "Making a generator")


### .midi file



Making queries
-
### Queries
In order to use the `dyci2query` command, connect on the `SELF` spot an element from the DYCI2 Generator class and on the `QUERY` a labels query formatted like `("lab1" "lab2"...)`. In fact, this query is the result of a patch whose input is your query on the `textbuffer` written like `lab1 lab2 lab3...` and where you have to avoid spaces and replace them by a '-' character. This box, `dyci2query`, returns a segments list that respects your contraints. It still must be formatted but that is your result.
![Making a query](Images/MakeQuery.png "Making a query")


###Setting parameters
We also have a lot of options with which you can drive your scenario generation: with the `dyci2setparam` command, you can connect on the `SELF` spot an element from the DYCI2 Generator class, on the `TYPE` spot type of your input (currently, only integers exist in), on the `PARAMETER` spot, the parameter you want to change (currently, only "avoid\_repetitions\_mode" and "max\_continuity" exist) and in the fourth spot, the `VALUE` spot, put the value of your parameter.  
![Setting parameters](Images/SetParam.png "Setting parameters")
+ `avoid\_repetitions\_mode` : 
    - set at 0: it avoids many use of the same segment from the memory in the output sequence.
    - set at 1: it favors the least used segments for the output sequence.
    - set at 2: it allows repetitions of every segments in the output sequence.
+ `max\_continuity` : the input must be a natural integer which represents the maximum length of a segments sequence from the memory in the output sequence.
 	   




