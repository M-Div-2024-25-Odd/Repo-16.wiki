
# Motor selection 
Mass = 50g

Force = Mass * Acceleration due to gravity = 50 * 9.8 = 490

Torque = Force * Radius * 1.5 = 490 * 0.007 * 1.5 = 5.145 
(1.5 is a factor of safety constant)

The torque is 5.145 so we need a 200rpm DC Motor  

# Adapter Selection 
I apologize for that. Let's go through the calculations again to make sure everything is correct:

1. Given:
   - Mass (m) = 50g = 0.05 kg
   - Acceleration due to gravity (g) = 9.8 m/s²
   - Radius (r) = 0.007 m
   - Constant (c) = 1.5

2. Calculate Force (F):
   F = m * g 
   F = 0.05 * 9.8 
   F = 0.49 N

3. Calculate Torque :
   Torque= F * r * c 
   Torque = 0.49 * 0.007 *5 
   Torque = 0.005145 Nm

4. Given RPM = 200, convert RPM to Angular Velocity :
   Angular Velocity = (N * 2* pi)/60
   Angular Velocity = (200 * 2* pi)/60
   Angular Velocity = 400 * pi)/60
   Angular Velocity = 20.94 rad/s

5. Calculate Power (P):
   P = Torque * Angular Velocity
   P = 0.005145* 20.94 
   P = 0.10771 W

6. Given Voltage V = 12V, calculate Current I
   I = P/V
   I = 0.10771/12
   I = 0.00898 A

## Conclusion:
For a 12V adapter, you would need an adapter capable of providing approximately 0.009A of current to meet the requirements for a 200 RPM DC motor with the given torque. Always make sure to check the motor specifications and factor in some safety margin.




