# IWP-EarlyWarning

Early warning for an industrial water pump (IWP): raise an alarm before the pump breaks, using its 1-minute sensor readings.

The data covers April to August 2018, with 52 sensors and only 7 failures. That is too few to train a classifier on. So the models learn what normal running looks like and raise an alarm when the readings stop looking normal. They are never trained on a failure.

Everything is in [water_pump_early_warning.ipynb](water_pump_early_warning.ipynb), with its outputs saved.

There is also a 3D walk-through of the model in [visualization](visualization). To open it, run `python -m http.server` in that folder and go to http://localhost:8000.

## How it works

The main model is called focused surprise. Each sensor is compared with its own last 6 hours, and gets a score for how rare its current reading is. The alarm goes off when a few sensors are very surprised at the same time. If many sensors move together, it is probably a change in how the pump is being run, so the model stays quiet.

The baseline is an Isolation Forest, trained and tested on exactly the same minutes.

Both are tested walk-forward. After each repair the model learns normal again, using only data from before that point, and is then tested on what comes next. The alarm level is set on past normal running, at no more than one alarm per full month.

## Results

A warning counts only if the alarm starts 1 to 60 minutes before the failure.

| Model | Failures warned | Warning time | False alarms per 30 days |
|---|---|---|---|
| Isolation Forest | 4 of 7 | 1 to 52 min | 5.8 |
| Focused surprise | 5 of 7 | 4 to 56 min | 8.1 |

On 28 June (the 56 minutes) the pump had probably stopped about 6 hours before the failure was logged, so I don't count that one as a real early warning. The other four came 4 to 15 minutes ahead. Without 28 June both models warned 4, so these failures alone don't show which model is better.

Most of the false alarms come in April and May, when there is little history to learn from. From June to August focused surprise has about 2.5 per 30 days.

## Limits

- 7 failures on one pump is a small test.
- I tried other models on the same failures before settling on this one, so the result may be a little flattering.
- The warnings are short. Leaving out 28 June, they came 4 to 15 minutes ahead.
- Slow wear over days is missed, because the model only looks back 6 hours.
- In a separate test with artificial failures on sensors that had never failed before, focused surprise warned 28% and the Isolation Forest 3%, so about 7 in 10 were still missed. That test is not in this repo.

## Run it

```
pip install -r requirements.txt
jupyter notebook water_pump_early_warning.ipynb
```

The full data is not included here. Download `sensor.csv` from [pump_sensor_data on Kaggle](https://www.kaggle.com/datasets/nphantawee/pump-sensor-data) and put it in this folder. Without it, the notebook reads a copy from Hugging Face. A full run takes a minute or two.
