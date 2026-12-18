# Space Invaders Recreation in Unreal
<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/bfb74060-0cb1-42dc-b706-72303e6c427d" />
For my recreation of space invaders inside unreal engine, I used the factory for bullet spawning, a UI manager for as singleton, a score changer for
observer, win and lose screens as stage changes and lastly bullet spawning again with object pooling and dirty flag for bullet enabling and disabling.

# Singleton & Factory
<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/ee63d277-25fc-423e-9426-a5322552b8e3" />
For my singleton I made a game instance that creates a controls and enemy tracker widget. This now gets created inside the level blueprint and the 
game instance becomes persistent through all levels. The game instance also stores a reference to the widget so it can be manipulated later on.
<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/b30c8cd3-ce97-4c71-bfe4-11efcf303eac" />
For factory, I'm spawning the bullet projectile for the player at a specific position whenever the left mouse button is clicked. Whenever the bullet
hits the enemy the enemy gets destroyed.
<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/4b22c975-de4c-43fd-a9a4-15ee72c39449" />

# Observer & State
For observer I made the score UI track if the player has killed an enemy and the widget waits to see if this action has happened. If so it increments
the stored number and sets that number to be the UI text
<img width="1540" height="569" alt="image" src="https://github.com/user-attachments/assets/253aa16e-dd70-4de2-8f34-c95343399915" />
As state changes I'm checking to see if the player has killed all enemies and if so it enables the win screen. If the player gets hit by the enemy
projectile then they end up losing and having to restart the game.
<img width="1118" height="345" alt="image" src="https://github.com/user-attachments/assets/5f78f9a9-711b-4616-b604-e70897fd639d" />
<img width="971" height="491" alt="image" src="https://github.com/user-attachments/assets/925c5c81-f882-4da7-b071-f2844490e2a6" />
<img width="858" height="471" alt="image" src="https://github.com/user-attachments/assets/934de952-3564-4907-a247-838a2655dc80" />
I've also added a small patrol state for the enemy allowing it to move to specific locations and shoot bullets. This acts as a state change for
the enemy and will stay the same throughout the game.

# Dirty Flag & Object pooling
For dirty flag I check to see if the bullet projectile is active or not active and enable and disable it based on this boolean. This boolean
allows the bullet to act as a proper object pool that only disables the bullet when its needed.
<img width="1373" height="172" alt="image" src="https://github.com/user-attachments/assets/dd2d19de-c438-4fa4-8925-a85eeef8bd5d" />
<img width="1700" height="432" alt="image" src="https://github.com/user-attachments/assets/60839b7f-f1c1-4405-a107-f0d3eadba1af" />


# Plugins used
<img width="1919" height="946" alt="image" src="https://github.com/user-attachments/assets/87b8c827-70b6-4fe2-b4ff-3633f6deeb3f" />
For plugins I used the PCG plugin that helped me create the environment I wanted very fast. I was also able to apply any materials or customize
how I wanted the enemies to move through this environment very fast.

