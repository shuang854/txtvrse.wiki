# Parser

The command parser is essentially a function that takes in a string of a natural language command and returns a verb phrase abstract syntax tree of that command.

## Language

The abstract syntax tree is structured with 5 parts of speech and 3 phrase types

### Parts of Speech

- Determiners [Det] (like "the", "a", "some")
- Adjectives [Adj] (like "green", "big", "old")
- Nouns [N] (like "sword", "cat", strings and names)
- Prepositions [P] (like "with", "to", "at", "in")
- Verbs [V] (like "go", "say", "take")

### Phrases

- Verb Phrase [VP] (commands, like "go west", "eat the food")
- Noun Phrase [NP] (things, like "the large sword", "the cat in the hat")
- Prepositional Phrase [PP] (modifiers, like "in the hat", "on the table")

### Structure

the structure is formatted recursively, written in backus-naur form:

VP ::= V (NP) (PP) (Adv)

NP ::= (Det) (Adj) N (PP)

PP ::= P (NP)

## Implementation

The lexer takes the largest string it can find from the dictionary for each word it finds, left to right, and adds it to the token list. A token contains the information about which word it is, and which part of speech the word is.

The token list is then passed to the parser, where it looks at each token in the token list left to right and adds it to the abstract syntax tree if it is valid. Once it either has parsed the full token list or has found the token list to not match the grammar it returns the syntax tree or error respectively.