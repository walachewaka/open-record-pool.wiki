Here are the initial user stories for this project.

# Launch the application easily
## Criteria
- Setup a Docker image
- Allow to configure the

# Basic project setup
## Criteria
- with Python 3, FastAPI, Jinja2, Docker Compose, PostgreSQL, Vue.js 3, Bootstrap, Tortoise ORM

# Read files from a specific path on the host computer
## Criteria
- Read files from a specific path on the host computer
- Specifiy the path via the docker-compose.override.yml or .env file

# Parse the tags of an MP3 file
## Criteria
- Parse the tags of an MP3 file
- Use puddletag to parse the tags

# Store the info about an MP3 file in PostgreSQL
## Criteria
- Store the informations about an MP3 file in PostgreSQL
- We do this once we have parsed the info about one file.

# View the list of all songs
## Criteria
- View the list of all songs in the library (only the first 300)
- I can see details listed below about each song.
## Technical details
- A background task parses the data for all the songs and stores it to the database.
## Details about each song
- Title
- Artist
- BPM
- Genre
- Album
- Key
- Tags
- Other fileds:
  - Remix vs Original

# Log in
## Criteria
- A login form allows me to fill up my email and password
- If my email and password match those of an existing user, I can log in as them.
- The credentials (email and password) of the first user is configured via Docker Compose environment variables.
- Once I am logged in, I can see the email of the user at the top right of the window, plus a "Log out" link.
- Once logged in, a JWT token is stored on the client.

# Log out
## Criteria
- Clicking on the "Log out" link logs me out.
- The client then forgets the JWT token, and the server invalidates it.

# Eliminate song duplicates
## Criteria
- When we parse a song file, the system avoids to inser the song's details if they match another song that we already have.

# Search a song in the library
## Criteria
- I can enter a free text in a text field
- Clicking on a submit button filters search results so that their title or any of their tags loosely fits the text I've entered.

# Listen to the sample of a song
## Criteria
- Each song has a play button next to it.
- Clicking on the play button plays the song.
- We use an HTML 5 player to play the song.

# Continue listening to a song while navigating
## Criteria
- The audio playback controls are always visible at the bottom of the Web page.
- I can see the title of the song that is playing and its duration.
- Pressing pause pauses the playback.
- Pressing play next to a song changes the current song and starts playing it.
- I can see how much of the song has elapsed. (MM:SS)

# Download a song
## Criteria
- Each song has a download link next to it.
- Clicking on the download link downloads the song to the Web client.

# Improve the look of the basic layout theme
## Criteria
- Implement the details of the theme described below
## Details of the theme
- TBD