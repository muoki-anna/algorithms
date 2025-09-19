This algorithm processes a sentence character by character and calculates three key metrics:

Total number of characters (including the terminating point)

Number of words in the sentence

Number of vowels in the sentence

**Algorithm Description**
The algorithm reads input character by character until it encounters a point ('.'), which signifies the end of the sentence. It uses three counters to track the required metrics and a state variable to manage word boundaries.

**Key Features**
Character-by-character processing: Each input character is processed individually

Space-separated words: Words are assumed to be separated by single spaces

Case-insensitive vowel detection: Recognizes both uppercase and lowercase vowels (A, E, I, O, U)

Point termination: The point character '.' marks the end of input

Variables Used
length_counter: Counts all characters including the terminating point

word_counter: Counts the number of words in the sentence

vowel_counter: Counts the number of vowel characters

in_word: Boolean flag to track if currently processing a word

current_char: Stores the current character being processed
