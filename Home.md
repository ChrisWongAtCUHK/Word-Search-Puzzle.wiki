Welcome to the Word-Search-Puzzle wiki!  

1. Read Japanese words  
    1. User input from UI
        1. Fancybox
    1. Property:  
        1. Hiragana  
        1. Kanji  
        1. Color 
    1. Space is not allowed  
    1. Length of Hiragana: 2~10  
1. List the Kanji at the right hand side  
    1. One line one word
1. Generate a 10x10 grid at the left hand side  
    1. Placed the words(Hirakana) into the grid  
        1. Foreach word:  
            1. Random direction of 8  
            1. Random x-coordinate  
            1. Random y-coordinate  
            1. Place the word  
                1. Start from (x, y), regarding to the direction  
                    1. Check the length of the word, if it is over the grid, it fail  
                    1. For each cell to be placed a character, check if it is empty  
                        1. If it is empty, next character  
                        1. If it is not empty, check the equality  
                        1. If they are equal, next character, if not, it fail  
                1. If successful, next word  
                1. If failed, do a to c again  
    1. After all words are placed, check if duplicate answer(optional)
