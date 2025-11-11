import streamlit as st

# Initialize board state
if "board" not in st.session_state:
    st.session_state.board = [""] * 9
if "player" not in st.session_state:
    st.session_state.player = "X"
if "winner" not in st.session_state:
    st.session_state.winner = None

st.set_page_config(page_title="Tic Tac Toe", page_icon="🎮", layout="centered")

st.title("🎮 Tic Tac Toe – Streamlit Version")
st.write("Player X starts the game.")

# Function to check winner
def check_winner(board):
    winning_combos = [
        (0,1,2), (3,4,5), (6,7,8),  # rows
        (0,3,6), (1,4,7), (2,5,8),  # columns
        (0,4,8), (2,4,6)            # diagonals
    ]
    for a,b,c in winning_combos:
        if board[a] == board[b] == board[c] != "":
            return board[a]
    return None

# Function to handle a move
def play_move(index):
    if st.session_state.board[index] == "" and st.session_state.winner is None:
        st.session_state.board[index] = st.session_state.player
        st.session_state.winner = check_winner(st.session_state.board)
        if st.session_state.winner is None:
            st.session_state.player = "O" if st.session_state.player == "X" else "X"

# Function to restart game
def restart_game():
    st.session_state.board = [""] * 9
    st.session_state.player = "X"
    st.session_state.winner = None

# UI Grid (3×3)
cols = st.columns(3)

for i in range(9):
    with cols[i % 3]:
        if st.button(st.session_state.board[i] or " ", key=f"cell_{i}", help="Click to play"):
            play_move(i)

# Status
if st.session_state.winner:
    st.success(f"🎉 Player {st.session_state.winner} wins!")
elif "" not in st.session_state.board:
    st.warning("It's a draw!")
else:
    st.info(f"Player **{st.session_state.player}** turn")

# Restart Button
st.button("🔄 Restart Game", on_click=restart_game)
