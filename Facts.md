# board.new
A new board with a unique id has entered the system

    { 
      board: id,
      name: "board.new",
      data : {
        body : {
            board: [[]],
            solved: {21: "r", 11: "s"}
            },
        type: "application/json"
      }
    }

# word.new
A new word has been extracted from a board

    { 
      board:id,
      name: "word.new",
      data: {
        body: [1,4,21,16,2,7],
        type: "application/json"
        }
    }

# cell.updated
cell has a number (1-26) and a single solved letter (a-z)
words contain multiple cells

    { 
      board: id,
      name: "cell.updated",
      data : {
        body : {
            number: 15,
            letter: "j"
            },
        type: "application/json"
      }
    }

# board.solved
Sent when all cells for a board have been solved

    { 
      board: id,
      name: "board.solved"
    }
