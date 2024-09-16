# Vacuum cleaner
For this project now I'm using the bumper, if the bumper detects  the vacuum hit a wall or something the value is 1 and otherwise is 0.

Knowing that the vacuum hited something or someone now we can see if the hit was detected in the center, in the right or in the left.

I designed an algorythm that the first iteration goes straight and when it hits something in the middle of the bumper it moves backwardsand turns left or right, the type of turn depends or a random number between 0 and 1, if the number is less than 0.5 it turns to the right and it is bigger tha 0.5 turns to the left.

If it hits something in the left it turns to de right and vice versa.