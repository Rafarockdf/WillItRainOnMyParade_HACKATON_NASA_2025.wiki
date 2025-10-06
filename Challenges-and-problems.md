## Challenges and Motivation for Database Architecture

Our main challenge is optimizing the execution time of the forecasting model. Due to limitations in the meteorological data collection API (NASA Giovanni), it is not possible to obtain complete information for all latitude and longitude combinations worldwide. When attempting large-scale data collection for global model pre-training, the API becomes overloaded or returns errors, making it impossible to build a comprehensive global database.

As a result, we are forced to train the model individually for each user request, using only the data available for that specific location and time period. This process significantly increases the API response time, negatively impacting user experience and system scalability.

To address this bottleneck, we designed an architecture centered around a PostgreSQL database. This enables several optimization strategies:
- **Caching and Preprocessing:** Storing previously calculated forecasts and trained models to avoid redundant computation.
- **Prediction Storage:** Saving forecasts for specific locations and times, allowing quick retrieval for repeated queries.
- **Model Storage:** Persisting Prophet models for each variable type, so they can be reused and updated as more data becomes available.
- **Efficient Data Flow:** Reducing the need for repeated API calls and model retraining, making the system more responsive and scalable.

This approach aims to make the system more efficient and user-friendly, even with the restrictions imposed by the data source. The database acts as a central hub for storing models, forecasts, and raw data, supporting future improvements such as global model training, batch updates, and advanced caching strategies.