for row_num in range(BOARD_SIZE):
        for col_num in (0,1,):
            if board[row_num][col_num] != EMPTY:
                if board[row_num][col_num] == \
                board[row_num][col_num + 1]== \
                board[row_num][col_num + 2]:
                    return board[row_num][col_num]