The NLP Matcher is a powerful tool that harnesses the capabilities of the RoBERTa Large model to provide text-based alerting and search operations. Exposed through Flask, this API is designed to match a specific phrase with a set of other phrases, determining if any of them convey the same meaning as the main input phrase. 

#### Endpoints

- `post /match_percentage` - Returns how much each sentence is likely to match the input phrase

  - Body:
    ```json
    {
      "input_phrase": "Wild fire",
      "matchers": {
        "forest_fire": "forest fire",
        "floods": "Floods",
        "trees": "Trees Burning",
        "deforestation": "Deforestation"
      }
    }
    ```
  - Response when successful:
    ```json
    {
      "results": {
        "deforestation": 32.03085660934448,
        "floods": 17.262618243694305,
        "forest_fire": 73.00673723220825,
        "trees_burning": 66.37373566627502
      },
      "success": true
    }
    ```

- `post /match_bool` - Returns true if a sentence matches the input phrase in meaning (sensitivity can be adjusted by increasing or decreasing `SIMILARITY_THRESHOLD`).
  
  - Body:
    ```json
    {
      "input_phrase": "Wild fire",
      "matchers": {
        "forest_fire": "forest fire",
        "floods": "Floods",
        "trees_burning": "Trees Burning",
        "deforestation": "Deforestation"
      }
    }
    ```
  - Response when successful:
    ```json
    {
      "results": {
        "deforestation": 32.03085660934448,
        "floods": 17.262618243694305,
        "forest_fire": 73.00673723220825,
        "trees_burning": 66.37373566627502
      },
      "success": true
    }
    ```
