# Piece Evaluations
Each Piece has a point value associated with it that determines which color has an advantage. 
Piece values are as follows:
* Barricade - 0/Unvalued
* Soldier - 1
* Captain - 2
* General - 3
* Pilot - 5
* Commander - 8
* Overseer - Infinite/Unvalued

# Board State Encoding
Each board state can be represented by a 484-bit string in which each tile is encoded by 5 bits. The leftmost bit is 0 if the turn is white and 1 if the turn is black. The next 3 bits indicate check, checkmate or draw state as follows:
* None - 000
* Draw - 001
* Check White - 010
* Check Black - 011
* Checkmate White - 100
* Checkmate Black - 101

After those 4 bits each 5-bit string represents tile A1, then A2 and so on up to L8. In each 5-bit substring, the leftmost bit is 0 if the tile is unoccupied or 1 if it is occupied. If it is unoccupied the remaining 4 bits are also 0, else the 2nd bit is 0 if the piece is white and 1 if the piece is black. 
The final 3 bits encode the piece type occupying the tile as follows:
* None - 000
* Barricade - 001
* Soldier - 010
* Captain - 011
* General - 100
* Pilot - 101
* Commander - 110
* Overseer - 111

# Evaluation Model
A possible evaluation model will use tanh function to map each 484-bit state into a board valuation between -1.0 and 1.0. The first model will focus on 3 main criteria: Piece/Trade values, Check state, and Checkmate state. If the board is in a checkmate state the valuation will be +-1.0 or draw state 0.0. Else a possible valuation criteria is as follows:
* Check +-.2
* Soldier .02
* Captain .04
* General .06
* Pilot .10
* Commander .16
* Overseer and Barricade Unvalued

Using this evaluation model the AI will favor Checkmate positions, then positions that put the opponent into check, then positions that capture high-value pieces. With this model if none of these positions exist the model does not contain sufficient valuation criteria to differentiate between two board states of equal valuation. This model also isn't sufficient for the AI to choose moves that won't lead to worse board states later on. These are things to consider when developing future models.
