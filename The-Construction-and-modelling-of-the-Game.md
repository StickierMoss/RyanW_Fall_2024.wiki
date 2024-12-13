during the coding phase of this project, we found the easiest way to implement the conditions we wanted was to code each platform directly. This means every individual platform can be modified and regenerated with different values if desired. 

For the platform that are blue and hollow, they allow collision from above them but not from underneath, this allows the player to jump through them but not fall through them once they land. 
![image](https://github.com/user-attachments/assets/8020c51f-6fea-4f1d-9e4f-e3251719d37e)


for platforms that are solid blue, there is collision for all sides, preventing a player from jumping through them but also allowing the player to jump from atop them.

for the green cannons, They increase the acceleration temporarily for the player, allowing the player to shoot themselves high into the air before they fall back down due to a gravity vector. 


for platforms that are hollow greens, They prevent the player from jumping by setting their vertical acceleration to 0 when the player is on them. preventing jumps

finally, for platforms that are gold, They have a collision detector that informs the program to advance to the next level once the player's model crosses their threshold. 