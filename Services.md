# third party
* rabbitmq
* logstash
* elastic search
* kibana

# solver services
* most-solved: for each cell-changed fact, tries to solve the word with the most solved cells (by percentage or absolute number?)
* longest-word: for each cell-changed fact, tries to solve the longest, unsolved word on the board
* shortest-word: for each cell-changed fact, tries to solve the shorest, unsolved word on the board

Each solver services publishes cell-changed facts