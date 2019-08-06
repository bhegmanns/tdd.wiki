# Welcome to the tdd wiki!


This would be a short step-by-step desccription for the practical.

Here is the job-description:

We want to create a match manager, like a program for a ping-pong-competition.

NOTE:
 There is no need to make the complete software.
 You only have to make the "backend"-services.
 Instead of using a database use common classes/objects.
  (In unit-tests you have to mock them.)

 
This are the requirements of the match-manager-application (MaNaCa):
(Note, these are not steps for TDD,
 these are full requirements. For each step you have to make TDD-steps)

(1) The main-referee can create a new account by defining a name and a password.
    (it's a new competition)
    He can give these credentials othere referees, so that they can manage the games too.

(2) When logged in for the competition, the players for the first round can be added to the game.
    The input is pairwise for the pair who play in the first round against each other.
	Note that it is not permittet to add same names!
	
(3) The result of each match can be defined by declaring the winner.
    The result of each math is declared by input the players name and input the winners name.
	(for this, the winners name have to be one of the players name)
	
(4) When all matches are done a list with all winners can be outputtet.
    Note that there is a precondition, that the list can only be generated after all matches done.
	
	
Your JOB:
 Create a solution for the problem.
  You have to develop/solve with TEST DRIVEN DESIGN