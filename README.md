# python-gates_of_olympus_sim.py
import random  def spin():     multipliers = [2, 3, 5, 10, 15, 25, 50, 100, 250, 500]     weights =    [30000, 20000, 10000, 5000, 2500, 1000, 500, 50, 10, 1]  # 500x çok nadir     multiplier = random.choices(multipliers, weights=weights, k=1)[0]     return multiplier  def play_round(bet):     multiplier = spin()     win = bet * multi
