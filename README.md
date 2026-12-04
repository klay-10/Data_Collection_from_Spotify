# Data_Collection_from_Spotify
This project demonstrates how to collect music metadata from Spotify playlists using the Spotify Web API and Python.
# Spotify Playlist Data Collection Using Python API

## Project Overview

This project demonstrates how to collect music metadata from Spotify playlists using the Spotify Web API and Python.

Using the Spotipy library, I implemented an OAuth 2.0 authentication workflow to access my Spotify account and retrieve playlist information. The project also demonstrates API pagination to collect all available playlist items rather than retrieving only the first page.

The collected information is transformed into a structured Pandas DataFrame and exported as a CSV file for further analysis.

## Objectives

- Understand how to interact with a third-party API using Python.
- Implement OAuth 2.0 authentication to access Spotify user data.
- Retrieve Spotify account and playlist information.
- Understand and implement API pagination.
- Extract relevant music metadata from playlist items.
- Transform API responses into a structured dataset.
- Export collected data into CSV format.

## Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| Spotify Web API | Source of music data |
| Spotipy | Python wrapper for Spotify API |
| Pandas | Data manipulation and transformation |
| urllib.parse | URL parsing and authorisation code extraction |

## Authentication and Authorisation

The project uses Spotify's OAuth 2.0 authorisation framework to access user-specific playlist information.

The authentication process involves:

1. Retrieving the Spotify Client ID and Client Secret from Google Colab Secrets.
2. Configuring the `SpotifyOAuth` authentication manager.
3. Specifying the redirect URI and required permission scope.
4. Generating an authorisation URL.
5. Authorising the application through a Spotify account.
6. Extracting the authorisation code from the redirected URL.
7. Exchanging the authorisation code for an access token.
8. Creating an authenticated Spotify client.

### Required Permission

`playlist-read-private`

This permission allows the application to read the authenticated user's private playlists.

### Credential Management

The Spotify Client ID and Client Secret are stored in Google Colab Secrets rather than being hardcoded into the notebook.

Authentication tokens are managed through Spotipy's authentication manager and cached during the Colab session.

## Data Collection Workflow

The project follows these main steps:

**1. Authentication**

Establish an authenticated connection to Spotify using OAuth 2.0.

**2. User Verification**

Retrieve the authenticated Spotify user's information using `sp.current_user()`.

**3. Playlist Metadata Retrieval**

Retrieve playlist information, including:

- Playlist ID
- Playlist name
- Owner's Spotify ID
- Owner's display name
- Public status
- Collaborative status

**4. Playlist Ownership Verification**

Compare the authenticated user's Spotify ID with the playlist owner's ID to determine whether the user owns the playlist.

**5. Track Retrieval**

Use `sp.playlist_items()` to retrieve playlist items, requesting up to 50 items per API request.

**6. Pagination**

Implement a `while` loop and Spotipy's `sp.next()` method to retrieve subsequent pages until no additional pages are available.

This ensures that the collection process is not restricted to the first 50 playlist items.

**7. Data Extraction**

Extract relevant information from each valid track and store it in a Python list of dictionaries.

**8. Data Transformation**

Convert the collected records into a Pandas DataFrame.

**9. Data Export**

Export the resulting dataset into a CSV file for further analysis.

## Dataset Description

The collected dataset contains the following nine columns:

| Column | Description |
|---|---|
| Track Name | Name of the music track |
| Artists | Artist or artists associated with the track |
| Album Name | Name of the album |
| Album ID | Unique Spotify identifier of the album |
| Track ID | Unique Spotify identifier of the track |
| Release Date | Album release date provided by Spotify |
| Duration (ms) | Track duration in milliseconds |
| Explicit | Indicates whether the track is marked as explicit |
| Spotify URL | Direct Spotify link to the track |

## API Pagination

Spotify returns playlist items in pages rather than necessarily returning the entire playlist in one request.

The project uses:

```python
playlist_tracks = sp.playlist_items(
    playlist_id,
    limit=50
)
```

The `limit=50` parameter specifies the maximum number of items requested per page.

The pagination process uses:

```python
if playlist_tracks["next"]:
    playlist_tracks = sp.next(playlist_tracks)
    page_number += 1
else:
    break
```

This checks whether another page exists and retrieves it when available.


## Data Output

The extracted music information is converted into a Pandas DataFrame:

```python
music_df = get_trending_playlist_data(playlist_id)
```

The dataset is exported using:

```python
music_df.to_csv(
    "DJ_Vandaro_musicdata.csv",
    index=False
)
```

The `index=False` parameter prevents Pandas from exporting the DataFrame index as an additional column.

### Output File

`DJ_Vandaro_musicdata.csv`

The CSV file can be used for further analysis with Python, Excel, Power BI, or other data analysis tools.

## Enjoy vandaro music!!!
If you're a fan of music...Here is the link to my Spotify playlist: https://open.spotify.com/playlist/5PPe3uic0mxr4E5xhhbG0Z?si=nKdW9MEzQQa9g5oDH_UmSA 

## Python Concepts Demonstrated

This project provided practical experience with:

- Python modules and imports
- Variables and data types
- Lists and dictionaries
- Functions, parameters and return statements
- Conditional statements
- For and while loops
- Dictionary methods such as `.get()` 
- List methods such as `.append()`
- String manipulation using `.join()`
- Exception handling
- URL parsing
- API authentication and authorisation
- API pagination
- Data transformation using Pandas
- Exporting datasets to CSV

## Challenges and Learning Outcomes

### 1. OAuth Authentication

Understanding how Spotify's OAuth workflow operates, particularly the difference between an authorisation code and an access token.

### 2. API Response Structure

Understanding the nested dictionaries and lists returned by Spotify and identifying the relevant fields for extraction.

### 3. API Pagination

Initially, retrieving the first page did not provide the complete playlist dataset. Implementing pagination with `sp.next()` made it possible to collect subsequent pages.

### 4. Data Extraction and Transformation

Learning how to extract relevant fields from nested API responses and organise them into a consistent tabular structure.

### 5. Authentication Management

Using Spotipy's authentication manager to handle access tokens and token refreshing rather than manually managing authentication headers for every API request.

## Future Improvements

Potential extensions to this project include:

- Performing exploratory data analysis on the collected music dataset.
- Investigating artist and album distributions.
- Analysing track durations and release-date trends.
- Identifying duplicate tracks.
- -Filtering PG track for kids.
- Handling missing and unavailable track information.
- Creating interactive visualisations using Plotly.
- Developing a dashboard to explore playlist characteristics.
- Collecting additional metadata from supported Spotify API endpoints.

## Conclusion

This project provided practical experience in integrating a third-party API with Python for data collection.

It strengthened my understanding of OAuth authentication, API requests, pagination, JSON-like response structures, data extraction, and Pandas data transformation.

The resulting dataset provides a foundation for further exploratory data analysis and music-related data analytics projects.

## Disclaimer

This project is intended for educational and personal data analytics purposes. It uses the Spotify Web API and is subject to Spotify's developer terms, API policies, and applicable access restrictions.
