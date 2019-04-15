# Usage/API

## Classes

* HighScore

### Methods
* HighScore() - Constructor that creates the highscore table with a length of 10 scores/players.

* HighScore(int lenght) - Constructor that creates the highscore table with the length you want.

* void addScore(float score, string name) - Adds one score/player to the list and order it.

* Scores getScore(int pos) - returns the score/player of the determinated position(starts on 0, not 1). Use getScore(pos).player to get player's name and getScore(pos).score to get the score.

# Example

`#include <iostream>`
`#include "highScore.h"`
`using namespace std;`
`using namespace highScore;`

`void main()`
`{`

	`HighScore* hS = new HighScore(15);`

	`hS->addScore(15, "pepe");`
	`hS->addScore(20, "pipo");`
	`hS->addScore(13, "juan");`
	`hS->addScore(18, "ana");`
	`hS->addScore(4, "juan");`

	`for (int i = 0; i < 5; i++)`
	`{`
		`cout<<hS->getScore(i).player.c_str()<<" "<< hS->getScore(i).score<<"pts"<<endl;`
	`}`

	`cin.get();`
`}`

* **The output will be:**

juan 4

juan 13

pepe 15

ana 18

pipo 20