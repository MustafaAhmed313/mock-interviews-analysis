
### Roles:

1. Daniel `Interviewer`.
2. Brian `Interviewee`.

### Level : 
**Senior**

### Question :

Given a `word` (_**lowercase letters only**_), and a set of `tiles`  that can be used to make a word (_**also a string, each tile is one lowercase letter or ' _ '**_), determine the point value possible for the word. The **' _ '** represents a blank tile that can stand in for any letter but has a zero point value.

```js
/* 
points per tile: [
	a:1, b:3, c:3, d:2, e:1, f:4, g:2, h:4, i:1, j:8, k:5, l:1, m:3,
	n:1, o:1, p:3, q:10, r:1, s:1, t:1, u:1, v:4, w:4, x:8, y:4, z:10,
	_:0
]
*/

//Example 1
word = "cat";
tiles = "tmoca";
result = 5; //(3 + 1 + 1)

//Example 2
word = "cat";
tiles = "tmoa_";
result = 2; //(1 + 1)
```


### Solution :

1. _Brian_ asked _**"is each tile reusable?"**_.
	
	a. _Daniel_ said that's a good question and admitted that each tile is consumable so that if you have 2 `'a'` you need to two tiles to get their point values (**a tile used once**).

2. _Brian_ asked _**"what if the word can't use enough tiles?"**_.
	
	a. _Daniel_ said that's a good question and in this case the word value is 0 because it can't be evaluated due to the lake of tiles.

3. _Brian_ think of the following steps :

```js
/*
make frequency map of tiles
for each letter in word 
	if tiles remaining, subtract tiles and add value to score
	otherwise
		if underscores remaining, subtract underscore
		if no underscores remaining, return 0
*/

const letterValues = {
	'a':1, 'b':3, 'c':3, 'd':2, 'e':1, 'f':4, 'g':2, 'h':4, 'i':1, 'j':8,         'k':5, 'l':1, 'm':3, 'n':1, 'o':1, 'p':3, 'q':10, 'r':1, 's':1, 't':1,        'u':1, 'v':4, 'w':4, 'x':8, 'y':4, 'z':10, '_':0,
};

function FrequencyMap(str) {
	for (const letter of str) {
		this[letter] ??= 0;
		this[letter]++;
	}
}

function scoreWord(word, tiles) {
	let score = 0;
	const tileMap = new FrequencyMap(tiles)
	
	for (const letter of word) {
		if (letter in tileMap && tileMap[letter] > 0) {
			tileMap[letter]--;
			score += letterValues[letter];
		} else if ('_' in tileMap && tileMap['_'] > 0) {
			tileMap['_']--;
		} else {
			return 0;
		}
	}

	return score;
}
```

4. _Brian_ assumed that the length of the tiles is [m] and the word is [n] so that the time complexity is [O(n + m)] and we hold only the frequency map as an extra storage so the space complexity is [O(m)].

5. _Daniel_ is amazed by the _Brian's_ solution and raised the difficulty of the problem as follows :

```js
/*
PROBLEM 2:
Given a list of valid words and a set of tiles (same restrictions as previous, all lowercase, tiles include underscores), what is the highest score that can be achieved and with what word?
*/
```

6. _Brian_ knows that is an optimization problem so we don't need to go through every word. If we can't get `'dog'` so we can't get `'dogs'` which is previously evaluated as 0 points.
	
	a. _Daniel_ admitted that it's a good idea. you can **skip unnecessary evaluations** for the 0 point value words. you can think of it as a list of unchanged words and many trials of tiles and you can not calculate a an existing word cause it's valid from before. It's a [class] that has a [function] for applying new tiles for each turn and then score the maximum word in the list.

7. _Brian_ adopted the idea and suggests creating the words as a `data structure` contains the functionality of the maximum score in the words list. 
	
	a. _Daniel_  suggested that you should know the max possible score for each word, means that any word can be valid if i have underscores equal to its length,

	b. _Brian_ got inspired and said that if i can sort them with the maximum possible scores like a heap, then i can dispatch only the one with maximum possibility with the current set of tiles.

	c. _Daniel_ admitted that _Brian_ is on the write way of thinking it's actually a [sorting] problem so you can dispatch the possible valid words.

8. _Brian_ suggested using a sort in  array-like structure so the max possible scores will be array of pairs `[word, maxPossibleScore]`.

```js
class Solution {
	maxPossibleScores = [];
	
	constructor(words) {
		for (const word of words) {
			let score = 0;
			
			for (const letter of word) {
				score += letterValues[letter];
			}
			
			this.maxPossibleScores.push([word, score]);
		}
	
		this.maxPossibleScores.sort((a, b) => b[1] - a[1]);
	}
	
	maxPossibleScore(tiles) {
		let maxScore = 0,
			maxWord;
			
		for (const [word, maxPossibleScore] of this.maxPossibleScores) {
			if (maxScore > maxPossibleScore) break
			
			const actualScore = scoreWord(word, tiles);
			
			if (actualScore >= maxScore) {
				maxScore = actualScore,
				maxWord = word, 
			} 
		}
		
		return [maxWord, maxScore];
	}
}
```


9. _Daniel_ ended the solution cause of time and it works good, but he asked _Brian_ **"You mentioned using a [Trie] as data structure but you moved on it very fast, why you rejected it?"**.
	
	a. _Brian_ said he didn't rejected it, but he feels safe with the hints of _Daniel_ and he picked the direction of it upon this conversation.

	b. _Daniel_ accepted it and said that was one of his techniques of testing collaboration skills of the interviewee to see if he is a capable of team work environments.

> ***Note :***  every conversation and a decision inside the interview is part of collaborative thinking so you should listen first then share your opinion without any bad attitude.


> ***Note :*** you don't need to think highly of the interviewer, just speak like a peer or work colleague. He may have a solution that is not good as yours.

10. _Daniel_ said that `leetcode` tends to train you to solve the most common questions in the interviews but, it doesn't improve your engineering skills like trade-offs for the solutions. 

---
