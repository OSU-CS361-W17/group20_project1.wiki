# User Story 1
**Card:** As a user, I want the AI and myself to be able to pick out coordinates to fire at, so that I can shoot at a specific square on the board.  

**Conversation:**  
* A loop should be used to simulate turns between AI and user, because both are required to get firing coordinates from different methods.
* On the user turn the coordinates will be received from the form on the web page, so that the user can pick where they want to fire.
* The AI can't think about where to fire at, but will instead pick random coordinates.

**Confirmation:**  


# User Story 2
**Card:** As a user, I want to know when hits or misses occur, so that I can see the results of my firing and know when the game has been won.  

**Conversation:**  

**Confirmation:**  


# User Story 3
**Card:** As a user, I want to be able to place my ships on the board, so that I can choose my ship placement strategy each time I play.  

**Conversation:**  

**Confirmation:**  


# User Story 4 - Random placement of AI ships
**Card:** As a user, I want the AI to place its ships randomly on the board for each game, so that the game is new and challenging each time I play.  

**Conversation:**  
* If the computer doesn't randomize its ships, the user will get bored very quickly because they will learn where the ships are after only a few playthroughs. So, randomizing the AI's board supports replayability.
* This doesn't have to be "true random" - so we can randomize based on the system clock, as is usual in programs.
* We'll need to make sure that the ships are actually hittable by the user (i.e. that they don't get placed halfway off the board or something), because if they can't be hit, the user will likely get frustrated.
* If we don't take care in placing the ships, the game could potentially be unwinnable for the user.
* In the same vein, ships shouldn't be allowed to overlap.
* One idea (if there is time) is to implement something to make sure all the ships aren't scrunched into a corner or all next to each other. On the other hand, we might not - it would be more "random" if we didn't. 
* The user shouldn't have to do anything to make the AI randomize - it should just do it (at the appropriate point) when the game starts.
* This functionality will probably never be seen or considered explicitly by the user, but it will support the user's experience in such a way that it is valuable and interesting to them.
* The user will benefit from this by getting a novel experience each time they play.

**Confirmation:**  
This user story will be confirmed by the following methods in our testing file: 
* TODO TODO TODO 
* TODO TODO TODO 
* TODO TODO TODO   

In addition, to verify that the feature is working correctly, we can perform the following interactive test:  
1. Start a new game of battleship. Note the position of ships on the AI's board.  
2. Kill off the game instance (this clears the board).  
3. Start another new game of battleship. Note the position of ships on the AI's board.  
4. Compare the placements.  
5. Repeat this cycle up to 10 more times, noting the placements each time.  
6. If the placements differ, we can consider it a success and we will know that the randomization function is working. If the placement of the ships is the same each time, we will know that the randomization functionality is failing and consider the feature broken. (Note: there is a very small chance that the ships could be placed the same way each time even if the randomization is working. However, this is unlikely to happen in practice.)  