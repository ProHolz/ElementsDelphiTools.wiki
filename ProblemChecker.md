# What it is
ProblemChecker is a Tool to find possible problems in Delphi-Sources before the move to Oxygene.

# How it works
ProblemChecker will parse all the contained Files from a Delphi-Project and builds an AST (Abstract Syntax Tree). With the help from the AST it will check for problems to solve before converting to Oxygene

# How to use it
1. Prepare the project to hold all Files you want to convert. It can be a *.dpk or *.dpr. 
2. Define the Information for your Project 