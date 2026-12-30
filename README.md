# Embodied AI Notes

These notes explore how a robot can learn from the consequences of its own actions. We start with one motorized joint and use mechanics, control theory and machine learning to study how a robot predicts motion and chooses actions.

## [1. Learning the dynamics of a robotic finger](01-learning-the-dynamics-of-a-robotic-finger.md)

A motor applies a constant torque for ten milliseconds. Where will the finger be at the end of that interval, and how fast will it be moving? We derive the answer from the equations of motion, then ask how to learn the same prediction from measured transitions.

- [1.1. From one second-order equation to two first-order equations](01-learning-the-dynamics-of-a-robotic-finger.md#11-from-one-second-order-equation-to-two-first-order-equations)
- [1.2. What is F?](01-learning-the-dynamics-of-a-robotic-finger.md#12-what-is-f)
- [1.3. From an instantaneous derivative to the next state](01-learning-the-dynamics-of-a-robotic-finger.md#13-from-an-instantaneous-derivative-to-the-next-state)
- [1.4. What can we learn from measurements?](01-learning-the-dynamics-of-a-robotic-finger.md#14-what-can-we-learn-from-measurements)
- [1.5. Choosing a family of functions and a loss](01-learning-the-dynamics-of-a-robotic-finger.md#15-choosing-a-family-of-functions-and-a-loss)
- [1.6. Which function is the robot learning?](01-learning-the-dynamics-of-a-robotic-finger.md#16-which-function-is-the-robot-learning)

**Next question.** Which measurements let us determine all six coefficients of the linear model uniquely?
