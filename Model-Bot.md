This page describes the implementation process of our model bot.

# ONNX

The first step was to create a class that would allow the bot to run interference on the trained model. As the [ml-agents](https://github.com/Unity-Technologies/ml-agents) output the model in ONNX format as well as pytorch format we could choose between these to. 
We chose the ONNX format since it contains the network structure. For Pytorch we would have to have knowledge about about our network structure, limiting its portability.

To run interference on a ONNX model we used the [onnxruntime](https://www.onnxruntime.ai/). This allowed us to pass observations from our bot to the model and obtain the output of the model.

# Observation parsing

On of the problems in using the model for our bot was to create the observations. Since our model was trained with [ml-agents](https://github.com/Unity-Technologies/ml-agents) in unity the coordinate systems did not match each other.

The [RLBot PythonExample]([ml-agents](https://github.com/RLBot/RLBotPythonExample) already contained a vector class which allowed typical vector operations. However we created subclasses of our Vector and implemented a unit conversions between the Unity and Unreal Coordinate System. This proved to be more difficult than we anticipated since neither the axes nor the scale were consistent. In addition to that RoboLeague was not yet properly oriented which led to reoccuring problems.

After some trial-and-error the right vector conversions were implemented and we could reproduce the output of our model in RLBot.

# Action parsing

The output is to be interpreted as the actions of our bot. As the vector classes were not yet properly implemented (although we didn't knew that) we thought something was wrong with the mapping of our output to the actions. But after the correct implementation of our vector conversions we were able to use the output as actions.

The original RoboLeague implementation used three types of jump input. These were not consistent with the usage in RocketLeague which led to inconsistent mapping of the jumping logic. By now the RoboLeague implementation was fixed and the jumping is only defined by a single output.
