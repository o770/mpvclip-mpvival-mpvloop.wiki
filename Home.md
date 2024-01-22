# MPVLOOP & MPVCLIP
MPVLOOP and MPVCLIP are bash scripts that execute MPV with playback options for loops, start and end times set according to a pattern in file names, a playlist or the command line.

## Usage
```
mpvloop {[<mpv profile,...>] [<loop pattern> | --ll] [path/]filename | --lpat <timestamp range>... | [--help | --version]}
mpvclip {[<mpv profile,...>] [<loop pattern> | --ll] [path/]filename | --lpat <timestamp range>... | [--help | --version]}
```

## Description
MPVLOOP runs MPV with any combination of the options: --start, --ab-loop-a, --ab-loop-b, --loop-file.

MPVCLIP runs MPV with any combination or none of the options: --start, --end.

MPV profile names are parsed and MPV is run according to: --profile.

MPV is only invoked to play a file with a loop pattern and is executed once for each loop pattern; otherwise the files are skipped. Input directories are expanded recursively. The line is read from left to right. If a key is pressed within one second before MPV runs again, the script may exit or continue after confirmation.

Status messages report clip patterns and MPV options used, clip duration, invalid inputs such as a file name without a pattern, and the number of successful iterations.

Except for time options and informational messages, both scripts share the same code and run independently of each other.

## Clip/Loop Pattern
Recognized patterns are formed with an initial letter A followed by numbers next to an intermediate letter B followed by numbers.

Letters are matched regardless of the case. Numbers are positive integers or zero and represent time in deciseconds, that is, tenths of a second. Zero disables each time point.

Patterns are converted to seconds with one decimal place and translated into time settings for loop playback from points A to B in MPVLOOP or playback start and end points in MPVCLIP.

| Pattern | Timestamp | Seconds |
| --- | --- | --- |
| a1b2 | from 00:00:00.1 to 00:00:00.2 | from 0.1 seconds to 0.2 seconds |
| a10b20 | from 00:00:01 to 00:00:02 | from 1 second to 2 seconds |
| A1234B5678 | from 00:02:03.4 to 00:09:27.8 | from 123.4 seconds to 567.8 seconds |
| a0b123 | from 00:00:00 to 00:00:12.3 | from start of file to 12.3 seconds |
| a123b0 | from 00:00:12.3 | from 12.3 seconds to end of file |
| a0b0 | from 00:00:00 | from the beginning to the end of the file |

#### Examples
For MPVLOOP command line:
```
$ mpvloop foo-a1b2-a10b20.mp4
```
How MPV is run:
```
$ mpv --start=0.1 --ab-loop-a=0.1 --ab-loop-b=0.2 foo-a1b2-a10b20.mp4 ; \
mpv --start=1 --ab-loop-a=1 --ab-loop-b=2 foo-a1b2-a10b20.mp4
```

For MPVCLIP command line:
```
$ mpvclip foo-a1b2-a10b20.mp4
```
How MPV is run:
```
$ mpv --start=0.1 --end=0.2 foo-a1b2-a10b20.mp4 ; \
mpv --start=1 --end=2 foo-a1b2-a10b20.mp4
```

## Options
MPV profile names and a single loop pattern can be entered without flags on the command line. Usage is printed if no arguments are given.

### \<mpv profile,...\>
Name of the MPV profile to use.

#### Examples
For MPVLOOP command line:
```
$ mpvloop gpu-hq foo-a1b2.mp4
```
How MPV is run:
```
$ mpv --start=0.1 --ab-loop-a=0.1 --ab-loop-b=0.2 --profile=gpu-hq foo-a1b2.mp4
```

For MPVCLIP command line:
```
$ mpvclip gpu-hq foo-a1b2.mp4
```
How MPV is run:
```
$ mpv --start=0.1 --end=0.2 --profile=gpu-hq foo-a1b2.mp4
```

### \<loop pattern\>
Play files according to this optional pattern. Other patterns in filenames, if any, are ignored.

#### Examples
For MPVLOOP command line:
```
$ mpvloop a10b20 foo-a1b2.mp4
```
How MPV is run:
```
$ mpv --start=1 --ab-loop-a=1 --ab-loop-b=2 foo-a1b2.mp4
```
For MPVCLIP command line:
```
$ mpvclip a10b20 foo-a1b2.mp4
```
How MPV is run:
```
$ mpv --start=1 --end=2 foo-a1b2.mp4
```

### --ll file
Plaintext playlist with commas to separate a single file followed by any number of associated patterns on each line. Patterns in filenames, if any, are ignored.

A line which does not satisfy all of the conditions below is also ignored:
- There is comma.
- There is loop/clip pattern.
- There are no blank spaces.
- The first field is a regular file.

#### Example
For playlist file foo.txt which contains the following two lines:
```
path/to/foo1.mp4,a1b2,a123b0
foo2.mp4,a0b123
```
How MPVLOOP runs MPV:
```
$ mpv --start=0.1 --ab-loop-a=0.1 --ab-loop-b=0.2 path/to/foo1.mp4 ; \
mpv --start=12.3 --ab-loop-a=12.3 --ab-loop-b=no path/to/foo1.mp4 ; \
mpv --ab-loop-a=no --ab-loop-b=12.3 foo2.mp4
```
How MPVCLIP runs MPV:
```
$ mpv --start=0.1 --end=0.2 path/to/foo1.mp4 ; \
mpv --start=12.3 path/to/foo1.mp4 ; mpv --end=12.3 foo2.mp4
```

### --lpat \<timestamp range\>...
Print loop patterns equivalent to the timestamp ranges entered in any of the following three formats. Decisecond place is optional. A single missing timestamp translates to zero in the loop pattern:
1. HH:MM:SS[.n]-HH:MM:SS[.n]
2. HH:MM:SS[.n]-
3. -HH:MM:SS[.n]

#### Example
```
$ mpvloop --lpat '00:02:03.4-00:09:27.8' '-00:00:12.3' '00:00:12.3-'
a1234b5678      (00:02:03.4-00:09:27.8)
a0b123          (-00:00:12.3)
a123b0          (00:00:12.3-)
```

### --version
Display version information.

### --help
Print help summary.

## Dependencies
- Awk
- file (command)
- GNU Bourne-Again SHell (Bash)
- GNU Coreutils (basename, cut, echo, paste, realpath, tail, tr, wc)
- GNU Grep
- mpv

# MPVCLIPF & MPVLOOPF
MPVCLIPF and MPVLOOPF are bash scripts that run MPVCLIP and MPVLOOP to play tagged clips and loops in a playlist or directory tree.

## Usage
```
mpvclipf {[<mpv profile,...>] <tag> [--ll] pathname | [--help | --version]}
mpvloopf {[<mpv profile,...>] <tag> [--ll] pathname | [--help | --version]}
```

## Description
Once for each tagged clip/loop pattern associated with a file and an optional MPV profile:

MPVCLIPF executes MPVCLIP; MPVLOOPF executes MPVLOOP; the file plays according to the tagged pattern.

Entered directories are searched recursively. The line is read from left to right. If a key is pressed within one second before MPVCLIP or MPVLOOP is executed again, the script may exit or continue after confirmation.

Status messages report the specified tag, invalid inputs, and the number of successful iterations. Both scripts run independently of each other.

## Tagged Clip/Loop Pattern
A tag is defined if a match to a regular expression specified on the command line is found at the end of a clip/loop pattern in file names or a playlist.

## Options
MPV profile names and a single tag without flags can be entered on the command line. Usage is printed if no arguments are given. The command line examples below only show MPVLOOPF running MPVLOOP with the same options as those with which MPVCLIPF runs MPVCLIP.

### \<tag\>
Search input directories, file names, or a playlist for a match to tag at the end of a clip/loop pattern. Tag, as specified on the command line, is a regular expression. Found clips or loops are played sequentially.

#### Example
For MPVLOOPF command line:
```
$ mpvloopf Earth path/to
```
How MPVLOOP is run:
```
$ mpvloop a12b34 path/to/foo-a12b34Earth-a23b45Mars.mp4
```

### \<mpv profile,...\>
Name of the MPV profile to use.

#### Example
For MPVLOOPF command line:
```
$ mpvloopf gpu-hq Pluto path/to
```
How MPVLOOP is run:
```
$ mpvloop a1b2 --profile=gpu-hq path/to/foo-a1b2Pluto.mp4
```

### --ll file
Plaintext playlist with commas to separate a single file followed by any number of associated patterns on each line. A tagged clip or loop plays if it matches the specified tag. Patterns in file names, if any, are ignored.

A line which does not satisfy all of the conditions below is also ignored:
- There is comma.
- There is clip/loop pattern.
- There are no blank spaces.
- The first field is a regular file.

#### Example
For playlist file foo.txt which contains the following two lines:
```
path/to/foo1.mp4,a1b2Neptune,a123b0
foo2.mp4,a0b123Neptune
```
How MPVLOOPF runs MPVLOOP:
```
$ mpvloop a1b2 path/to/foo1.mp4 ; mpvloop a0b123 foo2.mp4
```

### --version
Display version information.

### --help
Print help summary.

## Dependencies
- file (command)
- GNU Bourne-Again SHell (Bash)
- GNU Coreutils (basename, cut, echo, tr)
- GNU Findutils (find)
- GNU Grep
- mpv

One or the other in a $PATH location:
- mpvclip (MPVCLIPF)
- mpvloop (MPVLOOPF)

