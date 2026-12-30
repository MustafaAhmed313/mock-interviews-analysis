### Roles:

1. Sohpie `Interviewer`.
2. Dan `Interviewee`.

### Level : 
**Senior**

### Question :

Given a dictionary of words, implement the following two procedures :

```js
input = ["cat", "dog", "bar"]
function setup(input) // initializes the Dictionary
function isInDic(word) // returns true for existing word o.w returns false
```

We need to implement the `setup` function so that `isInDic` is as optitmized as possible?


### Solution :

1. _Dan_ asks for the purpose of `setup` function ***"why do we need `setup` ?"***.

	 a. _Sohpie_ explained the `setup` functionallity just to initiate a dictionary and she said that _Dan_  can consider building class as an option for implementation

> ***Note:***  _Dan_ question's purpose was for is the `setup` a globlal function or it has a meaning to have it. It appears that setup may initialize a dictionary instance that has the behavior of initialize it self.

2. _Dan_ chooses to encapsulate the 2 behaviors in a [class] which is for the dictionary instance uses a [Set] as data structure for his instance. (He considers this as cheating using the ability of distinct elements of the [Set]).

```js
class Dictionary {
	constructor(wordsArray) {
		this.dict = new Set(wordsArray);
	}
	
	isInDict(word) {
		return this.dict.has(word);		
	}
}
```
		
3. _Sophie_ demand was raised by checking the **widcard** strings :

```js
input = ["car", "cat", "bar"]
isInDict("*at") // true "cat" matching the wildcard 
isInDict("cr*") // false nothing match the wildcard
```
   
4. _Dan_ suggested using regex templates for a speed matching and depends on the [Array] instead of [Set] :

```js
class Dictionary {
	constructor(wordsArray) {
		this.dict = wordsArray;
	}
	
	isInDict(word) {
		return this.dict.some((dictWord) => {
			const regexTemplate = word.replaceAll('*', '.');
			const regex = neww RegExp(`^${regexTemplate}$`);
			return regex.test(dictWord);
		});		
	}
}
```

5. _Sophie_ asked for the **Complexity** of the new structure they have for now.

	a. _Dan_ said that the space complexity we have is constant regardless of the dictionary structure it self and for  `isInDict`  is [O(wordsArrays.length)] which is asymptotically O(n) then he said that doesn't know about the complexity of the regex processing.

> ***Note:***  _Dan_ didn't assumed that the regex processing cost asymptotically a constant time ( i.e _He answer with his honest opinion even if it's wrong answer_  ).

6. _Sophie_ asked if you can do it without regex and in addition we need to shift the work to the constructor which is representing the  `setup` function then optimize our constructor hence that `isInDict` is optimized as will. She suggested that we can store the words in some structure what ever it is as an enhancement hint. 
	
	a.  _Dan_ suggested to convert the wordsArray to a [Map] that even duplicate words will reduced to the same  `{key: value}` pair and that makes the searching about words not conttain wildcards cost a runtime.
	
```js
class Dictionary {
	constructor(wordsArray) {
		const wordMap = wordsArray.reduce((acc, word) => {
			acc[word] = word;
			return acc;
		}, {});
		this.dict = wordMap;
	}
	
	isInDict(word) {
		if (this.dict[word] !== undefined) {
			return true;
		}
		
		if (!word.includes('*')) {
			return false;
		}
	
		return Object.values(this.dict).some((dictWord) => {
			const regexTemplate = word.replaceAll('*', '.');
			const regex = neww RegExp(`^${regexTemplate}$`);
			return regex.test(dictWord);
		});		
	}
}	
```

7. _Sohpie_ asked for the runtime complexity of the new version of `isInDict`.

	a. _Dan_ answered that in case of the word is in the dict so it costs a constant time then if it's not and doesn't have a wildcard it costs asymptoticaly [O(word.length)] and for the regex processing part the runtime complexity [O(wordMap.size + regex processing runtime)].

> ***Note:*** _Dan_ included the **regex processing** runtime as a factor although he dosen't know about it.

8. _Sophie_ asked for an optimized version for the case of a word contains wildcards with the assumption of guaranteeing `1 wildcard per word` if it helps.

9. _Dan_ suggested that if we can use a [Tree] the searching runtime may cost the length of the map but, he got stuck while thinking and asks for a hint.

	a. _Sophie_ said that ***"with a 1 wildcard per word, how many possible words in the original dictonary match the wildcard pattern?"***. She typed the following comment :

```js
/*
{
	c: {
		a: {
			t,
			r,
		},
	},
}
*/
```

> ***Note:*** _Dan_ didn't say that he can't solve it instead he asked for help that means he can do collaborate with his peer for inspiring new ideas to think of.

10. _Dan_ got a link up with the idea and the comment and said that the constructor shoud be initialized with all possible [permutaions] for the wildcard.

	 a. _Sophie_ asked for the runtime complexity of the algorithm 
	 
	 b. _Dan_ answers that the algorithm check for all permutations of the letters of the word which is asymptotically [O(wordsArray.length*(word.length^2))].

```js
class Dictionary {
	constructor(wordsArray) {
		const wordMap = wordsArray.reduce((acc, word) => {
			acc[word] = true;
			
			word.split('').forEach((letter, i) => {
				const start = word.slice(0, i);
				const end = word.slice(i);
				
				const partialWord = `${start}*${end}`;
				
				acc[partialWord] = true;
			})
			
			return acc;
		}, {});
		this.dict = wordMap;
	}
	
	isInDict(word) {
		return this.dict[word];	
	}
}
```

11. _Sophie_ said that ***"How can we support multiple wildcards?"***.

12. _Dan_ said that we can include the permutaion of each letter as a wildcard and not one and that solve it.

---
