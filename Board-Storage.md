When a board is stored or pulled from the database, there will be a string of X characters that can be read to determine
1.  what pieces are placed on the board
2.  their respective locations

### Potential storage encryption

Lets think of a simple example, where there are 5 possible places to place the entity, and 5 different entities to chose from

A(1,1)_0(1,2)_B(1,3)_0(1,4)_C(1,5)__1 => This is a very basic example, where the numbers inside the brackets is where the piece is placed, and the letter represents the "type" of piece that is placed, obviously with more complex boards and a larger variety of pieces, this string could get very long. the last two __ and number represents the difficulty of the board. 