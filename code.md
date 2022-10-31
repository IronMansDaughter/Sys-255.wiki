for col_num in range(BOARD_SIZE):
        for row_num in (0,1,):
            if board[row_num][col_num] != EMPTY:
                if board[row_num][col_num] == \
                board[row_num + 1][col_num]== \
                board[row_num + 2][col_num]:
                    return board[row_num][col_num]