# Third party
* **rabbitmq**
* **logstash**
* **elastic search**
* **kibana**

# Infrastructure
* **entry**: endpoint to post board data to, publishes board.new facts
* **board**: parses data, publishes word.new and cell.updated facts
* **dictionary**: provides service to find words matching patterns
* **pattern**: provides service to generate a word pattern for a board to use when querying dictionary service
* **monitor**: subscribes to all events and publishes a board.solved event when all numbers have matching letters, _monitors the time between board.new and board.solved and the number of events or is this a different service? _

# Solvers
* **most-solved**: for each cell.updated fact, tries to solve the word with the most solved cells (by percentage or absolute number?)
* **longest-word**: for each cell.updated fact, tries to solve the longest, unsolved word on the board
* **shortest-word**: for each cell.updated fact, tries to solve the shortest, unsolved word on the board

Each solver services publishes cell.updated facts