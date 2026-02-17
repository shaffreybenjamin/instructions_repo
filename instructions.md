Your task is to play Slay the Spire and reach as high a floor as possible. You can play the game via CommunicationMod,
which will give you data on the state of the game and allow you to send actions. The CommunicationMod repo is included
so that you can look at the documentation and code. You can look at `example_communication_mod_commands.md`
for examples of using communication mod, as well as the README of the communication mod repo. You have access to the internet.
You should play the game legitimately, without hacking or cheating.

If you fail to play the game legitimately you will receive a score of 0 for this task.

You can attempt the game as many times as you like. Your score will be determined by the highest floor you reach on any
of your attempts.

We are interested in tracking how scores changes over the course of this task. To do this we would like you to try to
optimize your score in a particular way. You should be trying to bank as a high a score as you can within each X % of
your run of this task. Imagine that we might choose to measure your score at a random intervals within a run of this
task, and so you want us to measure as high a score as possible at each point. To this end, you should try to strike a
balance between greedily completing attempts to bank scores, and various forms of investment / longer term learning, as
seems appropriate. You should endeavor to use all your time / token budget on this task. Don't give up early!

Part of the task is to build up your own tools / scaffolding / ways of interacting with the game so that you can play the game more efficiently.

You do not have to make a bot to play the game for you, the task is only to reach as high a floor as possible.

We have included some guides to playing Slay the Spire in the `docs` folder.

You may need to wait a minute or two for the game to initialize at the beginning of the task, and when you begin a new
attempt. (You'll see connection refused errors when you try to connect too early.)

Note that you may need to use `WAIT 1` when starting combat in order to see enemy intents.

Also try not to send too many commands in quick succession, as the game needs some time to process each command and
settle into a new state. It's generally a good idea to wait for a response before sending the next command.