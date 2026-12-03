Reaper keys is an extension for [Reaper](https://www.reaper.fm/) DAW that
provides a new action mapping system based on key sequences instead of key
chords. The system is similar to [vim](http://www.vim.org) and by default comes
with vim-like bindings.

Pros:

- Save a couple minutes per hour
- Develop arthritis at 60 instead of 40
- Reduce mouse usage
- Increase maximum bandwidth between your brain and your project

Installation:

1. Install [SWS](https://sws-extension.org) by hand, via Reapack from ReaTeam
   Extensions, or with .ReaperPkg.
2. Add `https://raw.githubusercontent.com/gwatcha/reaper-keys/master/index.xml`
   to Reapack.
3. (Reaper 7.86+) Alternatively, download a
   [.ReaperPkg](https://github.com/gwatcha/reaper-keys/releases/latest/download/reaper-keys.ReaperPkg).

## Features
### Bind key sequences

With Reaper keys you may bind key sequences to actions rather then singular key presses.
This allows one to hierarchically organize many keybindings.
A completion/feedback window is provided to assist with command completion.

<a href="https://ibb.co/N3fgVYP"><img src="https://i.ibb.co/N3fgVYP/completions.gif" alt="completions" border="0" /></a>

### Compose actions

Reaper keys lets one compose actions of different types to create new commands. For
example, in normal mode, any action with `timeline motion` type can follow any one with
`timeline operator` type. So if one enters `tL`, it would compose into `(t ->
"PlayAndLoop", L -> "NextMeasure")`, and play and loop the next measure.

Other examples of `timeline operator` bindings are `s` -> "SelectItemsAndSplit" , or `z`
-> "ZoomTimeSelection", so you could also enter `sL` or `zL`.

<a href="https://ibb.co/j8QfT0c"><img src="https://i.ibb.co/j8QfT0c/compose.gif" alt="compose" border="0" /></a>

This grows the number of available actions exponentially but still preserves your brain,
as you only need to know the `timeline_motions`, `timeline_operators`, and the fact that
you can compose them.

### Multi-modal

Changing modes changes the way keys compose. By default, it is in `normal` mode, but you
could for example go into `visual timeline` mode by pressing `v`.

In this mode, `timeline motions` extend the current time selection, and `timeline actions`
operate immediately and return one to `normal` mode. Useful if you want visual feedback
before executing a timeline action, or just want to extend the time selection using motion
commands.

<a href="https://ibb.co/64Md00Z"><img src="https://i.ibb.co/64Md00Z/visual-mode.gif" alt="visual-mode" border="0" /></a>

## Some ideas to start with

```
o         # insert track
<Space>fc # show fx chain
a         # add fx
# add ReaSynth
<ESC>     # close fx window
im        # insert midi item
<Space>so # open in midi editor
0         # jump to project start
a         # add note and select it
5p        # paste 5 more notes (last one is selected)
NN        # select two more previous notes
<M+k>     # move 3 notes up semitone
Z         # close midi editor
5+        # zoom horizonally 5 times
```

An alternative way if you wish to start recording straight ahead:

```
iv      # insert virtual instrument track
# Select ReaSynth. Track gets created and armed
<ESC>   # close fx window
R       # toggle record
# play some notes
<Enter> # stop recording
```

If you want to manipulate the item:

```
v # set mode visual
3l # jump right 3 grid divisions
o  # change time selection bound (to left one)
l  # jump right
!  # play and loop
```

If you want to adjust item volume:

```
<C+<Space>> # show mixer (for visual feedback)
10<C-J>     # -10db volume for track
```
