### Level is being represented by dictionary containing following elements:
* **levelName** - string,
* **levelCreator** - string,
* **levelTags** - list containing simple tags describing level,
* **blockPlacement** - matrix of numbers (block IDs) that represents 2d board,
* **blockAdditionalData** - matrix of dictionaries, that can contain additional data necessary for the corresponding block. Data can differ within different block types,
* **snakeData** - list of dictionaries, each containing one snake's data. Snake data contains:
    * name - string,
    * type - integer,
    * color - string,
    * placement - list of pairs (coordinates) of snake body parts from tail to head,
    * direction - direction in which snake will continue to move (N, S, E, W).


```
{
"levelName": "example level", 
"levelCreator": "don shakadeemaz", 
"levelTags": ["simple", "tricky"], 
"blockPlacement": [
    [1, 2, 3], 
    [2, 4, 4], 
    [2, 2, 2]
], 
"blockAdditionalData": [
    [{"below": [[1, 1], [1, 2]]}, {}, {}], 
    [{}, {"above": [0, 0]}, {"above": [0, 0]}], 
    [{}, {}, {}]
], 
"snakeData": [
    {"name": "blueSnake", "type": 0, "color": "blue", "placement": [[2, 2], [2, 3]], "direction": "N"}, 
    {"name": "redSnake", "type": 1, "color": "red", "placement": [[1, 2], [1, 3]], "direction": "W"}
]
}
```