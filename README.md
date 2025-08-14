# 2-player-RPS-game
#Simple 2-player Rock, Paper, Scissors game
#Here is the Code:
print("ROCK🥔 PAPER📃 SCISSORS✂ BATTLE")
#PlayerOne Input (Their response)
player1_move = input("Player 1, Please select your move (Rock, Paper,Scissors:)") 
print ("Player 1 has chosen:", player1_move)
#PlayerTwo Input (Their response)
player2_move = input("Player 2, Please select your move (Rock, Paper,Scissors:)")
print ("Player 2 has chosen:", player2_move)
#GameLogic
if player1_move == player2_move:
  print("It's a tie! 😐")
elif (player1_move == "Rock" and player2_move == "Scissors"): 
  print("Player 1 wins! 🎉😎")
elif (player1_move == "Paper" and player2_move == "Rock") :
  print("Player 1 wins! 🎉😎")
elif (player1_move == "Scissors" and player2_move == "Paper"):
  print("Player 1 wins! 🎉😎")
  #Player2Conditions
elif (player2_move == "Rock" and player1_move == ""):
  print("Player 2 wins! 🎉😎")
elif (player2_move == "Paper" and player1_move == "Rock"):
  print("Player 2 wins! 🎉😎")
elif (player2_move == "Scissors" and player1_move == "Paper"):
  print("Player 2 wins! 🎉😎")
else:
  print("Invalid input! Please choose rock, paper, or scissors")


        



    
