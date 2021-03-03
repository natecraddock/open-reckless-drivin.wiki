The game is packaged with 10 images stored in [QuickDraw](https://en.wikipedia.org/wiki/QuickDraw) format. These are loaded from memory with the `GetResource("PPic", number)` call. These are used for the menu, help screen, and other parts of the game.
* Images 1000 through 1008 are represented using `DirectBitsRect` or in the case of PPic 1006, `PackBitsRect`. These formats store raster image pixels directly.
* Image 1009 makes use of the QuickDraw opcodes to display text and other information at runtime, so the image is not stored as a raster image directly.

### PPic 1000
The main menu of the game

![1000](https://user-images.githubusercontent.com/7967463/109867788-2b2d7b80-7c24-11eb-84dc-53c179eb94db.jpg)

### PPic 1001
The hover state of the buttons on the menu

![1001](https://user-images.githubusercontent.com/7967463/109868047-6cbe2680-7c24-11eb-9522-82b7ec32ef5c.jpg)

### PPic 1002
The click state of the buttons on the menu

![1002](https://user-images.githubusercontent.com/7967463/109868114-7e9fc980-7c24-11eb-83b6-18e7144b8095.jpg)

### PPic 1003
The loading screen

![1003](https://user-images.githubusercontent.com/7967463/109868178-911a0300-7c24-11eb-8a3f-80a75dcca27b.jpg)

### PPic 1004
High Scores screen

![1004](https://user-images.githubusercontent.com/7967463/109868230-a131e280-7c24-11eb-87f7-465a78b7a52a.jpg)

### PPic 1005
End of unregistered play screen

![1005](https://user-images.githubusercontent.com/7967463/109868277-ab53e100-7c24-11eb-8d04-b66f2799c6e9.jpg)

### PPic 1006
Game paused

![1006](https://user-images.githubusercontent.com/7967463/109868357-c0307480-7c24-11eb-83c4-345bbde51b91.jpg)

### PPic 1007
Help page one

![1007](https://user-images.githubusercontent.com/7967463/109868382-c6265580-7c24-11eb-9c7e-2a5a58f4aaf6.jpg)

### PPic 1008
Help page two

![1008](https://user-images.githubusercontent.com/7967463/109868418-cfafbd80-7c24-11eb-91ce-893e9915cc58.jpg)

### PPic 1009
*TODO: Not yet implemented in quickdraw.c*