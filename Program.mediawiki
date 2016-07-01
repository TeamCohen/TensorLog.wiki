A Tensorlog PROGRAM usually has extension .ppr.  Some examples:

 predict(X,Pos) :- assign(Pos,pos) {all(F): hasWord(X,W),posPair(W,F)}.
 predict(X,Neg) :- assign(Neg,neg) {all(F): hasWord(X,W),negPair(W,F)}.

 match(R,S) :- fname(R,FR),fmatch(FR,FS),fname(S,FS) {f}.
 match(R,S) :- lname(R,LR),lmatch(LR,LS),lname(S,LS) {l}.
 match(R,S) :- addr(R,AR),amatch(AR,AS),addr(S,AS) {a}.

If you use the ProPPR-style rule features (in the curly braces) you
should

# make sure any constants appearing there are in the database.  My convention is to
create a unary 'ruleid' relation in a .cfacts file.
# load the rule file as 'proppr' format, which is NOT the default.

There's no serialized form of a program.