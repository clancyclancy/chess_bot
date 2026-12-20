# Simple mailbox chess engine 

- 6 million node per second move gen
- 250k position evaluation per second 


# Notable Features:

- Iterative deepening
- Null move pruning
- Futility Pruning 
- Late Move Reduction
- Aspiration Windows
- Quiescence Search
- Static Exchange Evaluation for move ordering and qsearch
- 2 killer move trackers     for move ordering
- move history heuristic     for move ordering
- hand drawn sprites :p


# Position Evaluation Features:

- Piece-Square lookup tables 
- Pawn structure (doubled, isolated, protected, passed)
- Piece Mobility 
- King Safety
- Enemy king move restriction for finding mates in endgame
- King to King distance       for finding mates in endgame


# Minor Potential Improvements:

- fail-high and fail-low aspiration window updates
- depth extension for piece sacrifices (engine doesn't properly evaluate rook for knight/bishop to weaken king safety)
- more tapered opening-mid-end evaluation
- trapped piece eval


# Major Potential Improvements:

- Transposition Tables for faster search
- Magic Bitboards      for faster search
- Opening Library
- NNUE position evaluation

- This engine is my v0 proof of concept

# Fixes: 
- SEE ignoring last capture of exchange
- king safety ignored when not all pieces on board
- an adjacent enemy pawn stopped pawn from counting as passed
- eval returned garbage at end of game
- the previous best move should only be used at the root
- pass the board by ref to stop remaking and deleting it, 50ns per board copy, up to 0.5s of savings in tactical positions


# License:
MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.