I aim to get better understanging of different programming techniques and broaden my knowleage.

Prolog - Family Tree
A simple declarative model of family relationships in Prolog, solving queries for siblings, sisters, cousins, and other relations based on parent facts

Language: SWI-Prolog

Problem: Models a 4-generation family (grandparents, parents, children). Finds David's cousins.

Key Concepts: Facts (otec/2, matka/2), rules (sourozenci/2, sestrenice/2), query program/0

What can be added
Add great-grandparents: pradedecek(X,Y) :- dedecek(X,Z), otec(Z,Y)
Graph output: Python script to export to DOT/Graphviz
