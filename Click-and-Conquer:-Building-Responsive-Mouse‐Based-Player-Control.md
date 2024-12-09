<section>
  <h2>Movement Mechanics</h2>
  <p>
    In this section, I will imitate the movement style of the original 
    <em>Humanter</em> (super quick).
  </p>
  <p>We can simplify the mechanics into five simple rules:</p>
  <ul>
    <li><strong>P</strong> is the player's current location.</li>
    <li><strong>T</strong> is the target location.</li>
    <li><strong>P</strong> always moves toward <strong>T</strong> with smooth, normalized linear interpolation.</li>
    <li><strong>P</strong> rotates smoothly to face <strong>T</strong> ("looks at it").</li>
    <li><strong>T</strong> can change at any moment.</li>
  </ul>
  
  <h3>Linear Interpolation</h3>
  <p>
    Linear interpolation is finding a value between two known points by drawing a straight line between them. While Godot provides built-in functions for this, understanding the math offers more freedom to tweak the algorithm. 
    You can read more about Godot's interpolation functions 
    <a href="https://docs.godotengine.org/en/stable/tutorials/math/interpolation.html" target="_blank">here</a>.
  </p>

  <h4>Visualizing Points <strong>T</strong> and <strong>P</strong></h4>
  <p>Here are the points <strong>T</strong> (target) and <strong>P</strong> (player):</p>
  <img src="https://github.com/user-attachments/assets/dd463cd3-3e23-410e-902d-276372e8f460" alt="Visualization of Points T and P" width="750">

  <p>To find the direction from <strong>P</strong> to <strong>T</strong>, we calculate:</p>
  <pre><code>Direction = T - P</code></pre>
  <p>Here’s how it looks:</p>
  <img src="https://github.com/user-attachments/assets/333829f6-5024-4e9d-99e8-c0314909b78e" alt="Visualization of Direction" width="750">

  <h4>Moving Along the Vector</h4>
  <p>
    To move a new point <strong>Z</strong> along the vector from <strong>P</strong> to <strong>T</strong>, 
    we use this formula:
  </p>
  <pre><code>Z = P + (T - P)</code></pre>
  <p>This places <strong>Z</strong> at <strong>T</strong>, as shown below:</p>
  <img src="https://github.com/user-attachments/assets/fec2b354-21c3-4170-9ddc-cf2d44c808e3" alt="Z Moving Along Vector" width="750">

  <p>To interpolate <strong>Z</strong> along the vector, we scale the direction by a value <code>t</code> 
    (where <code>0.0 ≤ t ≤ 1.0</code>):
  </p>
  <pre><code>Z = P + t * (T - P)</code></pre>
  <p>
    For example, if <code>t = 0.5</code>, <strong>Z</strong> will be exactly in the middle of the vector:
  </p>
  <img src="https://github.com/user-attachments/assets/26633152-c36b-4baa-afd6-fca723665a0a" alt="Z Interpolated in the Middle" width="750">

  <h4>Normalizing the Vector</h4>
  <p>
    While this formula works, it doesn’t normalize the vector. This means the movement speed varies based on the distance between <strong>P</strong> and <strong>T</strong>. To normalize, we divide the vector by its magnitude (length):
  </p>
  <pre><code>Normalized Direction = (T - P) / |T - P|</code></pre>
  <p>
    To control the movement speed, we multiply the normalized direction by a constant speed <code>S</code> and 
    <code>Δt</code> (time step):
  </p>
  <pre><code>Z = P + Normalized Direction * S * Δt</code></pre>
  <p>
    This ensures <strong>P</strong> moves smoothly toward <strong>T</strong> at a consistent speed, regardless of distance. Adding <code>S</code> as a variable gives flexibility in controlling the speed of <strong>P</strong>.
  </p>
</section>
