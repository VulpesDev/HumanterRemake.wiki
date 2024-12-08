Here I will imitate the movement style of the original Humanter (super quick)

We can simplify it into dividing the control's features into simple rules:
- There is point P (Player's location)
- There is point T (Target location)
- P always tries to reach T in a smooth normalized linear interpolation
- P always rotates (smoothly) in the direction of T "looks at it"
- T can change at any given moment

Linear interpolation
Godot already has functions which take care of interpolation, however I wanted to dive deeper into the topic, for you would have more understanding and freedom to alter the algorithm after reading this post (<a href="https://docs.godotengine.org/en/stable/tutorials/math/interpolation.html">Learn about Godot Interpolation</a>)

The concept is really easy.
We subtract T - P, we get the direction from T to P
<img src=https://github.com/user-attachments/assets/86e6b9a3-ddcf-4d25-a23e-c24e3cea9c8b alt="image" width="750">
To move point Z to be somewhere along the vector from T to P we just have to modify the formula to T + (T - P)
<img src=https://github.com/user-attachments/assets/dea7b299-9d7e-496b-a1ea-914fa91a6dc6 alt="image" width="750">
Now point Z is on top of point P, we can interpolate through the vector by multiplying the direction by t (value 0.0-1.0)
Then point Z would be exactly in the middle of the vector if t is 0.5
<img src=https://github.com/user-attachments/assets/68439fa2-77fc-4f93-b631-f7b9e0f30530 alt="image" width="750">

This was simple enough, however we are not done,
the current formula works however it's not normalized.
Let's say our t value is 0.1, 
