import tkinter as tk
from tkinter import messagebox
import random


start_window = tk.Tk()
start_window.title("START GAME")
start_window.geometry("300x300")


player_choice = tk.StringVar(value="X")
opponent_choice = tk.StringVar(value="Player")
player_name = tk.StringVar(value="you")
current_player = "X"
buttons = []
game_window = None


def start_game():
    global current_player, game_window, buttons, opponent_choice

    current_player = player_choice.get()
    player_symbol = player_choice.get()
    opponent = opponent_choice.get()
    name = player_name.get()

    start_window.destroy()

   
    game_window = tk.Tk()
    game_window.title("tic tac toe")
    game_window.geometry("300x350")

    buttons.clear()

    def check_winner():
        for combo in [
            [0, 1, 2], [3, 4, 5], [6, 7, 8],
            [0, 3, 6], [1, 4, 7], [2, 5, 8],
            [0, 4, 8], [2, 4, 6]
        ]:
            if (buttons[combo[0]]["text"] == buttons[combo[1]]["text"] == buttons[combo[2]]["text"] != ""):
                for index in combo:
                    buttons[index].config(bg="lightgreen")
                return buttons[combo[0]]["text"]
        return None

    def bot_move():
        empty_indices = [i for i, btn in enumerate(buttons) if btn["text"] == ""]
        if empty_indices:
            move = random.choice(empty_indices)
            buttons[move]["text"] = "O" if player_symbol == "X" else "X"
            winner = check_winner()
            if winner:
                messagebox.showinfo("end game", f"{'computer' if winner != player_symbol else name} win!")
                reset_game()
            elif all(button["text"] != "" for button in buttons):
                messagebox.showinfo("draw , game ended in a draw")
                reset_game()

    def on_click(i):
        nonlocal current_player
        if buttons[i]["text"] == "":
            buttons[i]["text"] = current_player
            winner = check_winner()
            if winner:
                messagebox.showinfo("end game", f"{name if winner == player_symbol else 'computer'} win!")
                reset_game()
                return
            elif all(button["text"] != "" for button in buttons):
                messagebox.showinfo("draw , game ended in a draw")
                reset_game()
                return

          
            current_player = "O" if current_player == "X" else "X"

          
            if opponent == "Bot" and current_player != player_symbol:
                game_window.after(500, bot_move)
                current_player = player_symbol  

    def reset_game():
        nonlocal current_player
        for btn in buttons:
            btn["text"] = ""
            btn["bg"] = "SystemButtonFace"
        current_player = player_symbol
        if opponent == "Bot" and current_player != player_symbol:
            game_window.after(500, bot_move)

    
    title_label = tk.Label(game_window, text="tic tac toe", font=("Arial", 16))
    title_label.grid(row=0, column=0, columnspan=3, pady=5)

   
    for i in range(9):
        btn = tk.Button(game_window, text="", font=("Arial", 24), width=5, height=2,
                        command=lambda i=i: on_click(i))
        btn.grid(row=(i // 3) + 1, column=i % 3)
        buttons.append(btn)

    
    reset_btn = tk.Button(game_window, text="play again", command=reset_game)
    reset_btn.grid(row=4, column=0, columnspan=3, sticky="we", pady=10)

    game_window.mainloop()


title_label = tk.Label(start_window, text="select settings", font=("Arial", 14))
title_label.pack(pady=10)


name_label = tk.Label(start_window, text="your name:")
name_label.pack()
name_entry = tk.Entry(start_window, textvariable=player_name)
name_entry.pack(pady=5)

# اختيار X أو O
xo_label = tk.Label(start_window, text="select symbol:")
xo_label.pack()
x_radio = tk.Radiobutton(start_window, text="X", variable=player_choice, value="X")
o_radio = tk.Radiobutton(start_window, text="O", variable=player_choice, value="O")
x_radio.pack()
o_radio.pack()
opponent_label.pack()
player_radio = tk.Radiobutton(start_window, text="another player", variable=opponent_choice, value="Player")
bot_radio = tk.Radiobutton(start_window, text="computer", variable=opponent_choice, value="Bot")
player_radio.pack()
bot_radio.pack()


start_btn = tk.Button(start_window, text="start game", font=("Arial", 12), command=start_game)
start_btn.pack(pady=20)

start_window.mainloop()


opponent_label = tk.Label(start_window, text="select opponent:")
