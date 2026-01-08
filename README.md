import tkinter as tk
from tkinter import messagebox
import random


current_player = "X"
player_names = {"X": "Player X", "O": "Player O"}
player_scores = {"X": 0, "O": 0}
buttons = []
game_mode = "2P"


window = tk.Tk()
window.title("tic tac toe")
window.geometry("600x700")
window.resizable(False, False)

def select_mode():
    global game_mode
    game_mode = mode_var.get()
    mode_frame.pack_forget()
    show_name_input()

def show_name_input():
    if game_mode == "1P":
        label_o.grid_remove()
        entry_o.grid_remove()
    else:
        label_o.grid()
        entry_o.grid()
    name_frame.pack(pady=20)

def go_back_to_mode():
    name_frame.pack_forget()
    mode_frame.pack(pady=20)

def start_game():
    name_x = entry_x.get().strip()
    name_o = entry_o.get().strip()

    if game_mode == "2P" and (name_x == "" or name_o == ""):
        messagebox.showwarning("Error", "Please enter both player names.")
        return
    elif game_mode == "1P" and name_x == "":
        messagebox.showwarning("Error", "Please enter your name.")
        return

    player_names["X"] = name_x
    player_names["O"] = name_o if game_mode == "2P" else "Computer"

    name_frame.pack_forget()
    create_game_board()

def create_game_board():
    global buttons, score_label_x, score_label_o

    score_frame = tk.Frame(window)
    score_frame.pack(pady=10)

    score_label_x = tk.Label(score_frame, text=f"{player_names['X']}: 0", font=("Arial", 16), fg="red")
    score_label_x.grid(row=0, column=0, padx=30)

    score_label_o = tk.Label(score_frame, text=f"{player_names['O']}: 0", font=("Arial", 16), fg="blue")
    score_label_o.grid(row=0, column=1, padx=30)

    buttons.clear()
    buttons.extend([[None for _ in range(3)] for _ in range(3)])
    game_frame = tk.Frame(window)
    game_frame.pack(pady=10)

    for i in range(3):
        for j in range(3):
            btn = tk.Button(game_frame, text="", width=8, height=4, font=("Arial", 24),
                            command=lambda x=i, y=j: on_click(x, y))
            btn.grid(row=i, column=j, padx=5, pady=5)
            buttons[i][j] = btn

    reset_btn = tk.Button(window, text="Reset", font=("Arial", 14), width=15, command=reset_game)
    reset_btn.pack(pady=10)

def on_click(x, y):
    global current_player
    if buttons[x][y]['text'] == "":
        buttons[x][y]['text'] = current_player
        buttons[x][y]['fg'] = "red" if current_player == "X" else "blue"

        if check_winner():
            player_scores[current_player] += 1
            update_scoreboard()
            winner_name = player_names[current_player]
            messagebox.showinfo("Game Over", f"{winner_name} wins!")
            reset_game()
        elif is_draw():
            messagebox.showinfo("Game Over", "It's a draw!")
            reset_game()
        else:
            current_player = "O" if current_player == "X" else "X"
            if game_mode == "1P" and current_player == "O":
                window.after(500, computer_move)

def computer_move():
    empty_cells = [(i, j) for i in range(3) for j in range(3) if buttons[i][j]['text'] == ""]
    if empty_cells:
        x, y = random.choice(empty_cells)
        on_click(x, y)

def update_scoreboard():
    score_label_x.config(text=f"{player_names['X']}: {player_scores['X']}")
    score_label_o.config(text=f"{player_names['O']}: {player_scores['O']}")

def check_winner():
   
    for i in range(3):
        if buttons[i][0]['text'] == buttons[i][1]['text'] == buttons[i][2]['text'] != "":
            for j in range(3):
                buttons[i][j].config(bg="lightgreen")
            return True
    
    for i in range(3):
        if buttons[0][i]['text'] == buttons[1][i]['text'] == buttons[2][i]['text'] != "":
            for j in range(3):
                buttons[j][i].config(bg="lightgreen")
            return True
    
    if buttons[0][0]['text'] == buttons[1][1]['text'] == buttons[2][2]['text'] != "":
        for i in range(3):
        if buttons[0][2]['text'] == buttons[1][1]['text'] == buttons[2][0]['text'] != "":
        for i in range(3):
            buttons[i][2 - i].config(bg="lightgreen")
        return True
    return False

def is_draw():
    return all(btn['text'] != "" for row in buttons for btn in row)

def reset_game():
    global current_player
    current_player = "X"
    for row in buttons:
        for btn in row:
            btn.config(text="", fg="black", bg="SystemButtonFace")


mode_frame = tk.Frame(window)
mode_frame.pack(pady=40)

tk.Label(mode_frame, text="Select Game Mode:", font=("Arial", 16)).pack(pady=10)
mode_var = tk.StringVar(value="2P")
tk.Radiobutton(mode_frame, text="2 Players", variable=mode_var, value="2P", font=("Arial", 14)).pack(anchor="w", padx=20)
tk.Radiobutton(mode_frame, text="1 Player vs Computer", variable=mode_var, value="1P", font=("Arial", 14)).pack(anchor="w", padx=20)

mode_btn = tk.Button(mode_frame, text="Next", font=("Arial", 14), width=12, command=select_mode)
mode_btn.pack(pady=15)


name_frame = tk.Frame(window)

label_x = tk.Label(name_frame, text="Player X Name:", font=("Arial", 14))
label_x.grid(row=0, column=0, padx=10, pady=5, sticky="e")
entry_x = tk.Entry(name_frame, font=("Arial", 14))
entry_x.grid(row=0, column=1, pady=5)

label_o = tk.Label(name_frame, text="Player O Name:", font=("Arial", 14))
label_o.grid(row=1, column=0, padx=10, pady=5, sticky="e")
entry_o = tk.Entry(name_frame, font=("Arial", 14))
entry_o.grid(row=1, column=1, pady=5)

start_btn = tk.Button(name_frame, text="Start Game", font=("Arial", 14), width=15, command=start_game)
start_btn.grid(row=2, column=0, columnspan=2, pady=10)

back_btn = tk.Button(name_frame, text="back", font=("Arial", 12), width=10, command=go_back_to_mode)
back_btn.grid(row=3, column=0, columnspan=2)


window.mainloop()
            buttons[i][i].config(bg="lightgreen")
        return True
