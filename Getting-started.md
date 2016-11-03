To make music with Muselang, you only need a text editor and a Muselang interpreter (and Java to run Muselang interpreter). Text editor is probably already installed on your computer and a Muselang interpteter can be downloaded from [releases section](https://github.com/DraggonFantasy/muselang/releases) on GitHub.

_It's assumed that downloaded Muselang file is called **Muselang.jar**. That's the name will be used in terminal commands etc. If your file is called differently - just replace **Muselang.jar** with your file name._

Go to directory where your Muselang.jar is located. Create there a text file and call it, for example, `test.mus` (extension really doesn't matter, it's just a good habit to name your files with proper extension). Open that file with your favorite text editor and write next to it:
```mus
C
C#
D
D#
E
F
F#
G
G#
A
A#
B
C6
```
Now open a terminal (console) in the same directory as `Muselang.jar` and `test.mus` and run next command:
```
java -jar Muselang.jar play test.mus
```
You should hear the notes you've wrote in `test.mus` :smile:   
If you run just
```
java -jar Muselang.jar
```
You will see little help like:
```
> java -jar Muselang.jar
Welcome to Muselang!
Usage:
	play {sourcefile.mus}
	save {sourcefile.mus} {destfile.mid}
```
You may notice, that you may not just play melodies written in Musesang, but also 'compile' them to midi! Try next command:
```
java -jar Muselang.jar save test.mus test.mid
```
Now you should see `test.mid` file appeared in the same folder as `test.mus` and `Muselang.jar`!