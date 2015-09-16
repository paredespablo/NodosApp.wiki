## Obtaining data from Twitter
#### Search API

The Search API of Twitter is a powerful tool that allows you to download up to 7 days of data for specific terms or hashtags. NodosApp makes use of this API and exports the results as a text file with fourteen variables:

* **Tweet id**: the tweet's id in Twitter.
* **Screen name**: The visible username of the tweeter.
* **Name**: The name given by the tweeter (it may be real or not).
* **Username Id**: The username's id in Twitter
* **register_time**: The initial sign up date of the user in Twitter
* **followers**: Number of followers of the user.
* **following**: Number of people being followed by the user.
* **statuses**: Number of tweets written by the user.
* **location**: Location given by the user (it may be real or not).
* **timestamp**: Timestamp of the tweet.
* **geo**: Geographical coordinates (only if the user is using that feature).
* **source**: Device used by the user to send the tweet.
* **language**: Identified language used by the user to send the tweet.
* **tweet**: Tweet's text

**Input**: Typing a keyword on the main GUI.

**Output**: A text file of tweets with fourteen variables

#### Streaming API
Streaming API is a tool provided by Twitter that allows you to download real time data up to 400 keywords. To use this feature in NodosApp, you have to prepare a text file with keywords separated by comma, that will be required by the program to run this function. The final data has the same format of the Search API with fourteen variables.

**Input**: A textfile with keywords (up to 400)

**Output**: A text file of tweets with fourteen variables

#### Georeferenced Streaming API
Georeferenced Streaming API is basically a Streaming API with geographic boundaries. It works in a similar way, but it previously requires to set a number of coordinated to start the scanning. You may do this from the main GUI in Tools > Georeferencing area

**Input**: A defined georeferencing area

**Output**: A text file of tweets with fourteen variables


#### Timeline from a specific user
This is an specific function to download the last 3200 tweets from an specific account. The final data has the same format of the Search API with fourteen variables.

**Input**: Username

**Output**: A text file of tweets with fourteen variables