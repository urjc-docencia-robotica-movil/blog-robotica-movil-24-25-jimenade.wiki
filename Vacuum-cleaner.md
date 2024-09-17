# Vacuum cleaner
For this project now I'm using the bumper, if the bumper detects  the vacuum hit a wall or something the value is 1 and otherwise is 0.

Knowing that the vacuum hited something or someone now we can see if the hit was detected in the center, in the right or in the left.

I designed an algorithm that the first iteration goes straight and when it hits something in the middle of the bumper it moves backwards and turns left or right, the type of turn depends or a random number between 0 and 1, if the number is less than 0.5 it turns to the right and it is bigger than 0.5 turns to the left.

If it hits something in the left it turns to de right and vice versa.

I changed my mind, now when something hits in the middle only turns to the right, because the random turn makes the robot vacuum the same area more than once and also makes the robot get stucked more easily.

When the robot doesn't hit anything I make it do a spiral movement so can go through more area, the angular velocity is: ang_vel = linear_vel / radius, the radius starts in 0.3 and increases in 0.2 in each iteration.