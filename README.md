
curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64



chmod +x ./kind


sudo mv ./kind /usr/local/bin/kind










# MovieApp 

MovieApp is an Android application developed using **Kotlin** and **Jetpack Compose** as part of a Mobile Development assignment.



m


FROM python:3.12-slim

WORKDIR /app

COPY main.py .

RUN pip install --no-cache-dir "fastapi[standard]"

EXPOSE 8000

CMD ["fastapi", "run", "main.py", "--host", "0.0.0.0", "--port", "8000"]




## Features
- Splash Screen
- Home Screen
- Bottom Navigation:
  - Movies
  - Favourites
  - Watchlist
- Movie list UI
- Movie detail screen UI
- Play button with in-app notification

## Tech Stack
- Kotlin
- Jetpack Compose
- Material 3
- Android Studio

## How to Run
1. Clone the repository
2. Open in Android Studio
3. Sync Gradle
4. Run on Emulator or Physical Device

## Notes
- Movie data is mocked for demonstration.
- TMDB API integration can be added as a future enhancement.
  
## Assumptions
- The app uses static/dummy data for movies.
- No authentication is implemented as per assignment instructions.
- Internet permission is not required for the current implementation.


## Author
Gaargi N
