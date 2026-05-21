## General
The match detector is mostly a helper class that is use to see if there is a match anywhere on the board, and to see if there is a possible move on the board. It can get a random match 3 profile that does not instantly match. This is needed when we want to reshuffle the grid or want to create new block profiles when the board is collapsing. 

#### `MatchDetector.cs code explanation`
| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| Directions | Readonly vector2Int[] | Private | A variable were we can easily store the direction to go up and to the right | 

| Method name | Parameters | Return type | Access modifier | Explanation |
|------ |------|------|------|------|
| GetRandomValidMatch3Profile() | Match3BlockProfile[], GridObject[,], Int, Int | Match3BlockProfile | Public | This method is used to return a random match 3 profile without making a direct match on the given x and y grid position |
| CheckForAllMatches() |  | | | | 
