# FrmBattle.cs
The battle window, initialized with an instance of Enemy.
***

## Class Variables:
* instance (FrmBattle)
* enemy (Enemy)
* player (Player)
## Methods:
* Setup(): Initializes the battle.
* SetupForBossBattle(): Initializes an instance of FrmBattle for a boss character.
* GetInstance(Enemy enemy): Returns an instance of FrmBattle for enemy.
* UpdateHealthBars(): Updates the on-screen health bars to match the player's and enemy's' health.
* btnAttack_Click(object sender, EventArgs e): Allows the user to attack the enemy.
* btnHeal_Click(object sender, EventArgs e): Allows the user to heal.
* Enemyturn(): Processes an attack from the enemy to the player.
* EnemyDamage(int amount): Removes amount from the enemy's health.
* PlayerDamage(int amount): Removes amount from the player's health.
* tmrFinalBattle_Tick(object sender, EventArgs e): Transitions from the boss battle screen to the battle screen.
* btnRun_Click(object sender, EventArgs e): Allows the player to exit the fight.