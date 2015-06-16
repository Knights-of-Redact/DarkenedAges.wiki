#### Terminology:
In this example, Alice is a woman who owns the `@alice` twister account, and plays the character `alice` in the `#DarkenedAges` game. In "reality", there's no `alice` in [players.csv](https://github.com/Knights-of-Redact/DarkenedAges/blob/master/players.csv). Although `bob` and `carol` are just as "unreal", the trusteed in this tale are "real" players. Nevertheless, the DMs (direct messages) mentioned in this example weren't actually sent to them, but you can pretend that they were and you have intercepted all or some of them.

#### Alice sends a message

    $ ./dasend.py -s "Rule proposal" alice bob carol < 1strule.txt
    # Pasting...
    # getting paste g27be
    # Hash Matches
    # Wrote file: darkive/DA14344363882728/g27be.json
    == Publicly twist:
    #Darkenedages #DA14344363882728 public: https://pastee.org/g27be#PNbp4epZjnoPvjAT3y7+fseVy+s=
    # Pasting...
    # getting paste b2ycp
    # Hash Matches
    # Wrote file: darkive/DA14344363882728/b2ycp.json
    [No need to DM NPC] bob:
    #Darkenedages #DA14344363882728 full: https://pastee.org/b2ycp#e1yUWJYVmjzbiG3j4T7xFKxMkQw=
    [No need to DM NPC] carol:
    #Darkenedages #DA14344363882728 full: https://pastee.org/b2ycp#e1yUWJYVmjzbiG3j4T7xFKxMkQw=
    # Pasting...
    == DM @black_puppydog:
    #Darkenedages #DA14344363882728 trustee daanii: https://pastee.org/qh8zg#ge6vQnlvtvA0CUQv+2Uep/W+lcs=
    # Pasting...
    == DM @sandyclaws:
    #Darkenedages #DA14344363882728 trustee sandyclaws: https://pastee.org/9rpv#FxJ44XALwcw8BhMTTT1x4jBg7tQ=
    # Pasting...
    == DM @thedod:
    #Darkenedages #DA14344363882728 trustee broyo: https://pastee.org/f9n47#aV4MCJi+B7VJcwZWb33SNKY1K0M=

Essentially, `dasend.py` creates a bunch of pastes at pastee.org, and tells Alice what to twist (as `@alice`), and DM others. Note that `bob` and `carol` don't have a `players.csv` and are called NPCs (non playing characters).

Whether Alice does all that or not, `dasend.py` also saved the messages in Alice's `./darkive` folder.

    $ ./unredact.py
    ...
    # ./unredact.py DA14344363882728
    # Scanning folder darkive/DA14344363882728
    msgid: DA14344363882728
    sender: alice
    recipients: ['bob', 'carol']
    trustees: ['daanii', 'broyo', 'sandyclaws']
    subject: Rule proposal

    # ./unredact.py DA1434...

To view the entire message, Alice copy/pastes the relevant `unredact` command

    $ ./unredact.py DA14344363882728
    # Scanning folder darkive/DA14344363882728
    msgid: DA14344363882728
    sender: alice
    recipients: ['bob', 'carol']
    trustees: ['daanii', 'broyo', 'sandyclaws']
    subject: Rule proposal

    First rule of fright club:
    Nobody talks about fright club,
    unless ███ ███████.

_**Note:** these are not "real" redactions. Alice is a prankster (this _is_ the original text)._

She can also see what `broyo` and `sandyclaws` would understand from this message if they shared information and [at least one of them] could do `./daget.py https://pastee.org/f9n47#aV4MCJi+B7VJcwZWb33SNKY1K0M=` and `./daget.py https://pastee.org/9rpv#FxJ44XALwcw8BhMTTT1x4jBg7tQ=`

    $ ./unredact.py DA14344363882728 broyo sandyclaws
    # Scanning folder darkive/DA14344363882728
    msgid: DA14344363882728
    ...

    First rule ██ ██████ club:
    Nobody talks about fright club,
    ██████ █████████ ███████.

*Note that the last word contains a `.` (that's a giveaway), while the word before it is longer that 3 characters (because utf-8), but nice try, Alice.*
#### Your turn

The pastee.org urls on this page are "real" (unless it's been a year already). Feel free to `./daget.py` them for practice.