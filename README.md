This is Flabby CMD, my terminal version of the famous game Flabby Bird.
The game was built using python and styled with textual library and basic css code. 
## To run this game:
You can either clone the repo or download the runnable version.
### Downloading the .exe file
Just open up the releases of this repo, and download the last available .exe release here (v1.1).
### Cloning (if you're a nerd as me)
Before cloning, make sure you got a +3.10 python version in your environment, with Git clearly. Don't forget to also install both textual & rich.py libraries. Then:
    git clone https://github.com/MuhammadEltokhy/Flabby-CMD.git
    cd Flabby-CMD
    pip install textual rich
    python main.py
Simple and easy!
## Controls
- Space, Up arrow, W, or a mouse click: flap (or jump, technically)
- P: pause or resume
- R: restart
- Q: quit
## How to play
Like are we fr? Flabby Bird is surly more famous than I am, and who doesn't know how to play it? 
Just trolling...
- You pass through gaps between pipes. Each pipe passed gives one point.
- Every 5 points raises the level, shown as Lv at the top of the screen.
- The game speeds up, the gaps get narrower, pipes are spaced closer together, and you will face more obstacles as the level rises (NO SPOILARS HERE HAAHAA).
- Do your best to not die!
## TL;DR
### Dev process
It was built by firstly covering the basics of the game environment, including the sky, ground, bird shape (cutie), gravity, mechanism of flabs, pipes, scores, death, pause and restart, and ofc the saved best. Then, came the system of levels and moving pipes. Although the main logic was already complete at this point, I wanted to advance it a bit more, so I made a function where the pipes themselves start moving slightly up and down (ngl, it looked bad in the terminal), then worked on a fireball (was worser lol), followed by the flood (my best design oat).
### Some issues I faced (don't do my mistakes bro)
- When I was writing the movement logic for the background of the bird and pipes with (speed * dt, dt for difference of time), I found the pipe jumping past the bird by what seemed to be one frame; turned out to be an issue that happens when the terminal stalls. After careless thinking, I just capped dt by 0.1s in `tick` function, and it kinda worked.
- Another issue (that I also thought it may happen) while working on the flood system was the pipe gaps being inside the flood itself, and boom ur dead (if it wasn't for `_fit` tho).
