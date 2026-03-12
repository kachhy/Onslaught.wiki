# Board Representation

Axiom uses a bitboard board representation. This means that for every chess piece (white pawns, black knights, etc.) the board stores a single 64 bit integer, where the active bits represent the locations of the pieces.

## Attack Generation

Attack generation is done via magic bitboards. We precompute attack tables at engine start to avoid any on-the-fly calculation of attacks during search or performance testing. There are many resources that can explain the workings of magic bitboards, such as [this page on the Chess Programming Wiki](https://www.chessprogramming.org/Magic_Bitboards).

# Move Generation

# Search

We use an [alpha-beta](https://www.chessprogramming.org/Alpha-Beta) [Negamax](https://www.chessprogramming.org/Negamax) framework for search.

# Evaluation