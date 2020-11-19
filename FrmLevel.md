# FrmLevel.cs
The main game window.
***

## Class Variables:
* player (Player)
* walls (Character[])
* Enemies (List<Enemy>)
* timeBegin (DateTime)
* frmBattle (FrmBattle)
* frmInventory (FrmInventory)
* PlayerWalking (bool)
* DroppedLoot (List<Loot>)
## Methods:
* FrmLevel_Load(object sender, EventArgs e): Initializes the game UI.
* OnEnemyDeath(Enemy enemy): Removes a dead enemy from the game and triggers timer to load and dispose of death animation.
* CreatePosition(PictureBox pic): Returns the Vector2 location of pic.
* CreateCollider(PictureBox pic, int padding): Returns a collider at location pic of size padding.
* FrmLevel_KeyUp(object sender, EventArgs e): Stops the player's movement, stops movement animation.
* tmrUpdateInGameTime_Tick(object sender, EventArgs e): Updates the ingame clock every frame.
* trmPlayerMove_Tick(object sender, EventArgs e): Updates the player's position every frame.
* HitAWall(Character c): Detects if Character c is in contact with any of the walls.
* HitAChar(Character you, Character other): Detects if two Character are in contact.
* Fight(Enemy enemy): Initializes a FrmBattle with enemy.
* ShowInventory(): Shows the player's inventory in a separate frame.
* FrmLevel_KeyDown(object sender, EventArgs e): Detects keypress events in the game, which are used for player movement, animations and actions, and opening UI elements.
* OnGoldLooted(Enemy enemy): Adds gold to the players inventory and removes the looted gold from the screen.