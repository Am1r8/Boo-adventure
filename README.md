# Boo adventure

A scary story for two people and two computers, played in the terminal. Your friend is missing, there's blood in the sink, and what you type decides how it ends. Built in May 2022 with plain Python.

One computer is the host and shows the story. The other one types the choices.

## Play it

Both computers need Python 3 and have to be on the same network. There is nothing to install.

```
git clone https://github.com/Am1r8/Boo-adventure
cd Boo-adventure
```

1. On the first computer, run `python server.py` and enter a name. It shows its IP address.
2. On the second computer, run `python client.py`, enter that IP address and a name.
3. Guess the number between 1 and 10 that starts the game. Then type the choices exactly as the story shows them, like `13`, `Y` or `garden`.

You can also play on one computer with two terminal windows. On Mac and Linux the command may be `python3`. Type `help` for the other commands.

If the second computer can't connect, allow Python through the first computer's firewall. The game uses port 8080.

At the end it says "there is a Problem in the script!". That's only how it closes.

In December 2026 one story was played to the end on Linux, with both programs on the same computer.

Amir Soleimanian
