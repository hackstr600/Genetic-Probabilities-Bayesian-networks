This project was completed as part of Harvard's CS50 AI with Python course  
Most of the structure code was provided, but I implemented the probability logic

1. The Goal:  
The goal is to figure out the probability that each person has a certain number of genes  
and whether they show a trait, based on family data  
It's basically just joint probability

2. The Structure:  
There are two main files  
- heredity.py — all the code for probability and logic  
- data/family0.csv (or family1.csv...) - the input file that tells who's related to who, and who has a trait

3. Implementation:  

- load_data():  
Reads the CSV and stores names, mother, father, and trait info in a dictionary  

- powerset():  
Returns all possible subsets of a set — used to generate combinations of people with/without genes or traits  

- joint_probability():  
This is the core function that
calculates the joint probability of a specific setup of people having genes and traits  
Takes into account inheritance from parents, mutation probability, and if the person has a known trait  

- update():  
Updates the running probabilities dictionary with the newly calculated joint probability    

- normalize():  
Makes sure all the probabilities in the dictionary add up to 1  

4. Result:  
When you run heredity.py data/family0.csv, it prints the final probabilities for each person:  
- how likely they are to have 0, 1, or 2 copies of the gene  
- and how likely they are to show the trait  
