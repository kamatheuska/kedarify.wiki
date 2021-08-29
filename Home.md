Welcome to the kedarify wiki!


# Concept

## Architecture

The idea of this project is to have:

- An api in NodeJS service deployed as
  - **OPTION 1: Digital Ocean**
    - A dockerized api to a Digital Ocean Droplet.
    - MongoDB on Atlas
  - **OPTION #2: GCP**
    - An App Engine to a GCP Project.
    - Cloud Firestore as a DB.
- The frontend should be composed of different packages, build as a CRA app delivered via Netlify or Heroku
