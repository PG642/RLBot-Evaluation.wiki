The test exercise is used to run predefined scenarios to log relevant game state information. Therefore a JSON file is needed that describes the scenario. Needed values / the file format of a such a scenario is as follows:
```json
  "time": 10.0,
  "name": "example",
  "startValues": [
    {
      "gameObject": "car",
      "position": {
        "x": 0.0,
        "y": 0.1852,
        "z": 0.0
      },
      "velocity": {
        "x": 0.0,
        "y": 0.0,
        "z": 0.0
      },
      "angularVelocity": {
        "x": 0.0,
        "y": 0.0,
        "z": 0.0
      },
      "rotation": {
        "x": 0.0,
        "y": 90.0,
        "z": 0.0
      }
    },
    {
      "gameObject": "ball",
      "position": {
        "x": 5.0,
        "y": 0.9275,
        "z": 0.0
      },
      "velocity": {
        "x": 0.0,
        "y": 0.0,
        "z": 0.0
      },
      "angularVelocity": {
        "x": 0.0,
        "y": 0.0,
        "z": 0.0
      },
      "rotation": {
        "x": 0.0,
        "y": 0.0,
        "z": 0.0
      }
    }
  ],
  "actions": [
    {
      "duration": 0.1,
      "inputs": [
        {
          "name": "jump",
          "value": 1.0
        }
      ]
    }]
}
```
This scenario file is loaded from a `settings.json` (referred to as **scenario_settings**) specifying all path information. This itself is loaded from the path specified in the `settings.json` in [exercise directory](https://github.com/PG642/RLBot/blob/main/src/scenarios/Test/settings.json).
By running the `test_runner.py` the currently specified scenario in the **scenario_settings** is loaded and run by the exercise / bot. All game packets received during runtime are then logged to a file created in the RLBot output directory specified in **scenario_settings** and named after the scenario name.