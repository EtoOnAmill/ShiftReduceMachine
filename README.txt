This parser is a rework of the canonical LR(1) parser by Donald Knuth.
It brings a few advantages over the classic LR(1) parsing algorithm and table creation while keeping only one item of lookahead during parsing, at the cost of a higher memory footprint caused by the greater table size.
It also loses the strict left-to-right limitation of canonical LR, so I'll be calling it a shift reduce machine; SRM for short.

The algorithm for parsing is as follow:
    - Given an input as a list of items
    - Append the Eof symbol to the tail of the input
    - Given a stack for holding states
    - Given a parsing table that matches lookahead with action given a state
    - If the parsing table matches the lookahead to an action execute it, else fail parsing
    - If the action is Shift(New_state), remove the head of the input list and push on the state stack New_state.
    - If the action is Reduce(N, Intermediate), pop N states from the state stack, append Intermediate to the input list
    - If the action is Accept, the input has correctly parsed and matches a string of the grammar
    

The algorithm for generating a parsing table is as follow:
Example grammar 
    S ::= D
    S ::= a
    D ::= S a


    0) Create the extended grammar like with canonical LR with root symbol S, and it's own symbol S' not in Intermediates nor Terminals set
        S' ::= S
        S ::= D
        S ::= a
        D ::= S a
    1) Let state `0` start with Production State `S' -> . S (~)`, where the dot represents the Progress in the production, '~' represents the Eof symbol, all comma separated lists of symbols in the parenthesis are the lookahead
        0
            S' -> . S (~)
    2) If the item on the right of Progress is an intermediate, add all production(without creating duplicates) of that intermediate, with lookahead equal to all items right of Progress+1 and the production lookahead up to the first Terminal item; repeat for all Production States added
        0
            S' -> . S (~)
            S -> . D (~)
            S -> . a (~)
            D -> . S a (~)
            S -> . D (a)    # this doesn't create a duplicate because the lookahead is different
            S -> . a (a)
            D -> . S a (a)  # if we didn't stop at the first terminal symbol here we would start creating Production State with equal cores and increasingly more 'a's in the lookahead
    3) Merge all Production states that have equal cores, the lookaheads coexisting equally:
        0
            S' -> . S (~)
            S -> . D (~,a)
            S -> . a (~,a)
            D -> . S a (~,a)
    4) For every Progress+1 item that is a lookahead in a Production State for intermediate Intermediate, create a reduction rule of Reduce(Progress, Intermediate)
    5) For every Progress+1 item that is part of the Production add a shift action Shift(Tot_states+1), and generate a state of ID=Tot_states+1, of which content is every Production State in the current state for which the Progress+1 item is equal, with their own progress increased by one
        0
            S' -> . S (~)
            S -> . D (~,a)
            S -> . a (~,a)
            D -> . S a (~,a)
            S: s1
            D: s2
            a: s3
        1
            S' -> S . (~)
            D -> S . a (~,a)
        2
            S -> D . (~,a)
        3
            S -> a . (~,a)
    6) Once every expected item has an action go to Curr_state+1, repeat from step 2
    7) Stop when Curr_state>Tot_states

Here is another example that more clearly shows how lookahead works:
S' ::= S
S ::= A B x
S ::= B A y
A ::= c
B ::= c

0
    S' -> . S    (~)
    S -> . A B x (~)
    S -> . B A y (~)
    A -> . c     (B x) # this isn't 'B' or 'x', it's 'B' then 'x', it'll be clearer in state 4
    B -> . c     (A y)
    S: s1
    A: s2
    B: s3
    c: s4
1
    S' -> S .    (~)
    ~: accept
2
    S -> A . B x (~)
    B -> . c     (x)
    B: s5
    c: s6
3
    S -> B . A y (~)
    A -> . c     (y)
    A: s7
    c: s8
4
    A -> c .     (B x)
    B -> c .     (A y)
    B -> . c     (x) # derived from (A -> C . (B x)), equivalent to (A -> C B . (x))
    A -> . c     (y)
    B: r1 A
    A: r1 B
    c: s9
5
    S -> A B . x (~)
    x: s10
6 # can be joined to state 9 since it is it's subset
    B -> c .     (x)
    x: r1 B
7
    S -> B A . y (~)
    y: s11
8 # can be joined to state 9 since it is it's subset
    A -> c .     (y)
    y: r1 A
9
    B -> c .     (x)
    A -> c .     (y)
    x: r1 B
    y: r1 A
10
    S -> B A y . (~)
    ~: r3 S
11
    S -> B A y . (~)
    ~: r3 S

Those advantages are:
    - Left recursion can be extracted to a separate intermediate token. For example the grammar
        S' ::= S
        S ::= D
        S ::= a
        D ::= S a
      With canonical LR the only valid strings are 'a' and 'aa', while SRM will accept any string of one or more 'a'. 
    - Conflict resolution is delayed and solved through reduction chains. Given the grammar
        S' ::= S
        S ::= A B x
        S ::= B A y
        A ::= c
        B ::= c
      The input 'ccx', while in state 'c.cx' the state stack looks like this (0 4), in LR parsing you would have to chose between shift or reduce, reducing is undecidable, and shifting blocks you from reducing later, SRM insteads can shift state 9 ('cc.x') then reduce B to go back to state stack (0 4); this time with input 'c.Bx' SRM can correctly reduce A and keep going with the parsing to accept the string

