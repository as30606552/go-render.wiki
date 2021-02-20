The Tokenizer operates using a finite state machine. 
The end of the token is determined by reaching the end of the file or reaching the initial state. 

The finite state machine table looks like this:

|   |   |start|skip line|EOL|space|slash|minus|dot|int|float|word|unknown|
|:-:|:-:|:---:|:-------:|:-------:|:---------:|:---------:|:---------:|:-------:|:-------:|:-------:|:---------:|:--------:|
| |#|**0**|**1**|**2**|**3**|**4**|**5**|**6**|**7**|**8**|**9**|**10**|
|`\n`|**0**|*2*|*0*|*0*|*0*|*0*|*0*|*0*|*0*|*0*|*0*|*0*|*0*|
|` `, `\t`|**1**|*3*|*1*|*0*|*3*|*0*|*0*|*0*|*0*|*0*|*0*|*0*|
|`#`|**2**|*1*|*1*|*0*|*0*|*0*|*0*|*0*|*0*|*0*|*0*|*0*|
|`/`|**3**|*4*|*1*|*0*|*0*|*0*|*0*|*0*|*0*|*0*|*0*|*0*|
|`-`|**4**|*5*|*1*|*0*|*0*|*0*|*10*|*10*|*10*|*10*|*10*|*10*|
|`.`|**5**|*10*|*1*|*0*|*0*|*0*|*10*|*10*|*6*|*10*|*10*|*10*|
|`0-9`|**6**|*7*|*1*|*0*|*0*|*0*|*7*|*8*|*7*|*8*|*9*|*10*|
|`_`, `a-z`, `A-Z`|**7**|*9*|*1*|*0*|*0*|*0*|*10*|*10*|*10*|*10*|*9*|*10*|
|other|**8**|*10*|*1*|*0*|*0*|*0*|*10*|*10*|*10*|*10*|*10*|*10*|

After getting the next character, the Tokenizer finds the next state in the table using that character and its current state.
Having reached the end of the token, the Tokenizer can uniquely determine the type of the read token based on its last state.
This allows you to split a sequence of characters into tokens in one pass.