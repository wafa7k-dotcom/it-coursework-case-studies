# Machine Learning for IoT Data

Summary of a team presentation.

**Main idea:** connected devices produce more data than people can read. Machine learning can find patterns in it, but small devices often cannot run large models.

## Uses

- Predicting equipment failure from vibration and other sensor readings
- Spotting unusual behaviour
- Adapting to a user's habits

## Problems and common answers

| Problem | Common answer |
|---|---|
| Little processing power, memory and battery | Smaller models, or sending work to a nearby edge server |
| Cloud is too far away for instant decisions | Decide at the edge, train in the cloud |
| Noisy or missing readings | Clean the data before using it |
| Behaviour changes over time | Update the model regularly |
| Sensitive data | Encryption, and federated learning, which keeps raw data on the device |

One case study in the presentation, a multiplayer game, reported delay falling from about 120 ms with the cloud to under 20 ms with edge servers.

## Team

Wafaa Alluhidan, Reema Ibrahim Al-Oraini and Razan Faris Al-harbi.
