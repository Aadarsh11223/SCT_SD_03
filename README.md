# SCT_SD_03
This project is a Java-based Sudoku Solver that uses the backtracking algorithm to automatically solve unsolved Sudoku puzzles. The program takes a 9x9 grid with missing values, checks constraints for rows, columns, and subgrids, and fills in valid numbers until the puzzle is solved successfully.

public class SudokuSolver {

    // Size of Sudoku
    static final int SIZE = 9;

    // Function to print Sudoku board
    static void printBoard(int[][] board) {
        for (int row = 0; row < SIZE; row++) {
            for (int col = 0; col < SIZE; col++) {
                System.out.print(board[row][col] + " ");
            }
            System.out.println();
        }
    }

    // Function to check if placing a number is valid
    static boolean isSafe(int[][] board, int row, int col, int num) {
        // Row check
        for (int x = 0; x < SIZE; x++) {
            if (board[row][x] == num) {
                return false;
            }
        }

        // Column check
        for (int x = 0; x < SIZE; x++) {
            if (board[x][col] == num) {
                return false;
            }
        }

        // 3x3 subgrid check
        int startRow = row - row % 3;
        int startCol = col - col % 3;
        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++) {
                if (board[i + startRow][j + startCol] == num) {
                    return false;
                }
            }
        }
        return true;
    }

    // Backtracking function to solve Sudoku
    static boolean solveSudoku(int[][] board, int row, int col) {
        // If reached end, puzzle is solved
        if (row == SIZE - 1 && col == SIZE) {
            return true;
        }

        // Move to next row
        if (col == SIZE) {
            row++;
            col = 0;
        }

        // Skip already filled cells
        if (board[row][col] != 0) {
            return solveSudoku(board, row, col + 1);
        }

        // Try digits 1-9
        for (int num = 1; num <= SIZE; num++) {
            if (isSafe(board, row, col, num)) {
                board[row][col] = num;

                // Recursively try filling next cells
                if (solveSudoku(board, row, col + 1)) {
                    return true;
                }
            }
            // Undo choice (backtrack)
            board[row][col] = 0;
        }
        return false;
    }

    public static void main(String[] args) {
        // Example Sudoku puzzle (0 = empty cell)
        int[][] board = {
            {3, 0, 6, 5, 0, 8, 4, 0, 0},
            {5, 2, 0, 0, 0, 0, 0, 0, 0},
            {0, 8, 7, 0, 0, 0, 0, 3, 1},
            {0, 0, 3, 0, 0, 0, 0, 6, 8},
            {9, 0, 0, 8, 6, 3, 0, 0, 5},
            {0, 5, 0, 0, 9, 0, 6, 0, 0},
            {1, 3, 0, 0, 0, 0, 2, 5, 0},
            {0, 0, 0, 0, 0, 0, 0, 7, 4},
            {0, 0, 5, 2, 0, 6, 3, 0, 0}
        };

        System.out.println("Original Sudoku Puzzle:");
        printBoard(board);

        if (solveSudoku(board, 0, 0)) {
            System.out.println("\nSolved Sudoku Puzzle:");
            printBoard(board);
        } else {
            System.out.println("No solution exists!");
        }
    }
}
