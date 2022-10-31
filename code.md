for row_num in range(BOARD_SIZE):
        for col_num in range(BOARD_SIZE):
            if board[row_num][col_num] != EMPTY:
                if row_num - 1 > 0 and col_num + 1 < BOARD_SIZE - 1:
                    if board[row_num][col_num] == \
                    board[row_num - 1][col_num + 1]== \
                    board[row_num - 2][col_num + 2]:
                        return board[row_num][col_num]

    for row_num in range(BOARD_SIZE):
        for col_num in range(BOARD_SIZE):
            if board[row_num][col_num] != EMPTY:
                if row_num + 1 < BOARD_SIZE - 1 and col_num + 1 < BOARD_SIZE - 1:
                    if board[row_num][col_num] == \
                    board[row_num + 1][col_num + 1]== \
                    board[row_num + 2][col_num + 2]:
                    
                        return board[row_num][col_num]