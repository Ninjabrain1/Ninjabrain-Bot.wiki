## Stronghold

Gets information relating to finding the stronghold, such as current stronghold predictions and eye measurements.

**URL** : `/api/v1/stronghold`

**Method** : `GET`

### Response format

#### Root
| Name           |  Data type          | Description |
|----------------|---------------------|-------------|
| eyeThrows      | List[EyeThrowDto]   | List of all eye throw measurements made by the player. |
| resultType     | string              | The [result type](#Result-type) currently being shown in the calculator.|
| playerPosition | PlayerPositionDto   | The last known position of the player since the calculator was reset, or `{}` if no position has been recorded yet. |
| predictions    | List[PredictionDto] | List of all stronghold predictions. |

#### EyeThrowDto
| Name                   |  Data type          | Description |
|------------------------|---------------------|-------------|
| xInOverworld           | double              | The player's x-coordinate at the time of the eye throw. |
| zInOverworld           | double              | The player's z-coordinate at the time of the eye throw. |
| angle                  | double              | The player's angle at the time of the eye throw, including manual corrections made by the user. |
| angleWithoutCorrection | double              | The player's angle at the time of the eye throw, excluding manual corrections made by the user. |
| correction             | double              | The manual angle corrections made by the user. |
| error                  | double              | The angle error, assuming the top stronghold prediction is correct. Will be 0 if there is no top prediction. |

#### PlayerPositionDto
| Name            | Data type | Description |
|-----------------|-----------|-------------|
| xInOverworld    | double    | The player's x-coordinate in the overworld. If the player is in the nether this will be 8x the recorded position. |
| zInOverworld    | double    | The player's z-coordinate in the overworld. If the player is in the nether this will be 8x the recorded position. |
| horizontalAngle | double    | The player's horizontal angle. |
| isInOverworld   | boolean   | `true` if the player is in the overworld, `false` otherwise |
| isInNether      | boolean   | `true` if the player is in the nether, `false` otherwise |

#### PredictionDto
| Name              | Data type | Description |
|-------------------|-----------|-------------|
| chunkX            | int       | The x-coordinate of the stronghold prediction, in chunk coordinates. |
| chunkZ            | int       | The z-coordinate of the stronghold prediction, in chunk coordinates. |
| certainty         | double    | The certainty of the prediction, in the interval [0, 1]. |
| overworldDistance | double    | The distance measured in the overworld, from the last known player position. |

#### Result type
The result type field can have the following values:
* NONE, if nothing if shown in the calculator, e.g. if it is reset.
* TRIANGULATION, if stronghold predictions are shown.
* FAILED, if the calculator failed to determine the stronghold position.
* BLIND, if a blind travel calculation is shown, e.g. after doing F3+C in the nether.
* DIVINE, if divine coordinates are shown.
* ALL_ADVANCEMENTS, if all advancements mode is enabled.

<details>
 <summary><code>Example request and response</code></summary>

##### Request

`localhost:52533/api/v1/stronghold`

##### Response
```javascript
{
    "eyeThrows": [
        {
            "xInOverworld": 1203.32,
            "angleWithoutCorrection": -161.27926116778568,
            "zInOverworld": -135.18,
            "angle": -161.28926116778567,
            "correction": -0.01,
            "error": -0.0014298619286137182
        },
        {
            "xInOverworld": 1199.63,
            "angleWithoutCorrection": -161.14926034190884,
            "zInOverworld": -139.09,
            "angle": -161.13926034190885,
            "correction": 0.01,
            "error": 0.005895937620380209
        }
    ],
    "resultType": "TRIANGULATION",
    "playerPosition": {
        "xInOverworld": 1199.63,
        "isInOverworld": true,
        "isInNether": false,
        "horizontalAngle": -161.15,
        "zInOverworld": -139.09
    },
    "predictions": [
        {
            "overworldDistance": 1909.7519223710706,
            "certainty": 0.7504618404883429,
            "chunkX": 113,
            "chunkZ": -122
        },
        {
            "overworldDistance": 1859.1560464361241,
            "certainty": 0.2476530881736551,
            "chunkX": 112,
            "chunkZ": -119
        },
        {
            "overworldDistance": 1960.3478275551001,
            "certainty": 0.0018663374963372734,
            "chunkX": 114,
            "chunkZ": -125
        },
        {
            "overworldDistance": 1808.560202205058,
            "certainty": 1.8725544053740943E-5,
            "chunkX": 111,
            "chunkZ": -116
        },
        {
            "overworldDistance": 2010.943759780467,
            "certainty": 8.29753293875164E-9,
            "chunkX": 115,
            "chunkZ": -128
        }
    ]
}
```