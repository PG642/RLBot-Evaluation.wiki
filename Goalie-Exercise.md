The second step was to implement a goalie exercise in which the bot would have to stop a ball from entering its own goal. Its physical parameters are the same as for the goalie exercise in RoboLeague.

# Setup

As setup we used the following `GameState`:
```python
target = Vec3(rng.uniform(-800, 800), -5800, 0)
ball_location = Vec3(rng.uniform(-800, 800), 0, 100)
ball_velocity = (target - ball_location).normalized() * rng.uniform(3000, 3000)

gs = GameState(
    ball=BallState(
        physics=Physics(
            location=ball_location.to_game_state_vector(),
            velocity=ball_velocity.to_game_state_vector(),
            angular_velocity=Vector3(0, 0, 0)
        )
    ),
    cars={
        0: CarState(
            physics=Physics(
                location=Vector3(0, -5800, 0),
                rotation=Rotator(0, pi / 2, 0),
                velocity=Vector3(0, 0, 0),
                angular_velocity=Vector3(0, 0, 0)
            )
        )
    },
)
```
This `GameState` shoots the ball randomly towards the goal and spawns the bot in its own goal.

# Grader

We used three types of graders defining if a bot passed the scenario:
```python
PassOnGoalForAllyTeam(Grader)
PassOnBallGoingAwayFromGoal(Grader)
PassOnTimeout(FailOnTimeout)
```
These graders test if a goal was scored or if there was a timeout (ball should not be rolling towards goal anymore).
If the bot is successfull in defending its own goal the scenario passes. Otherwise it fails. 

# Bot

First we used our intial bot which would drive towards the ball if it was near it or predict its path and try to intercept it.

But since we wanted to use a bot that was trained beforehand we implemented the [model bot](https://github.com/PG642/RLBot/wiki/Model-Bot).