# Vacuum cleaner
For this project, I am currently using a bumper. If the bumper detects that the vacuum has hit a wall or object, the value is set to 1; otherwise, it remains 0.

Once we know that the vacuum has collided with something, we can determine if the impact occurred in the center, on the right, or on the left.

I designed an algorithm where, during the first iteration, the vacuum moves straight. If it hits something in the middle of the bumper, it reverses and then turns either left or right. The direction of the turn is based on a random number between 0 and 1: if the number is less than 0.5, it turns to the right; if it's greater than 0.5, it turns to the left.

If it hits something on the left side, it turns to the right, and vice versa.

I have since revised this approach. Now, when the vacuum hits something in the middle, it always turns to the right. The previous random turning behavior caused the vacuum to clean the same area multiple times and also made it more likely to get stuck.

When the vacuum doesn't encounter any obstacles, I programmed it to move in a spiral pattern to cover more area. The angular velocity is calculated as: ang_vel = linear_vel / radius, with the radius starting at 0.3 and increasing by 0.2 in each iteration.

However, with the previous setup, the robot often got stuck in corners. To address this, I implemented an emergency mode, which relies on two variables: the number of times the robot hits a wall with the bumper, and whether it is currently in an emergency state. I decided that 20 hits would trigger the emergency state, as 10 was too easy to reach with frequent collisions. Through experimentation, 20 hits seemed like a good threshold.

In emergency mode, the robot measures the distance at 45-degree angles from the front-right and front-left of the robot, calculates the average of those distances, and if the average is less than 3 meters, the robot turns to the left and remains in the emergency state. Otherwise, the emergency state is deactivated, and the robot can continue vacuuming normally.

I realized that in the spiral pattern if I change the radius to 0.5 and I decrease the radium instead of increasing it it goes much better I also created an if for the radius less than 0.1 restore in 1.
I also increase the lineal velocity to 3.

The following image is how the vacuum works in 5 minutes.

![imagen](https://github.com/user-attachments/assets/1b7bdf44-0e25-4369-a7cd-f567a954b752)

After some tests, I decided to reduce the linear velocity to 1.5.
And this is the result after cleaning for 5 minutes:

![image](https://github.com/user-attachments/assets/87cef94a-e7af-4e57-ad55-ade95acc53f2)

Here is the video showing how it works:

(The video is in x3)

https://urjc-my.sharepoint.com/:v:/g/personal/j_delatorre_2020_alumnos_urjc_es/EY_cJMQfIutGoQpLRGIHOL8BychPH1O69Z-nSqrfh9Pu_g?e=fI8GNy&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D
