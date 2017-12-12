# Get started

***

## Installation 

### Run the project with node

1. Get the repository : `git clone git@github.com:Polytech-Codev/Back-NodeJs.git`
2. Install dependance : `npm install`
3. Set the config file 
```js
module.exports = {
    'secret': 'cowboybepopestmoinsbienquesteinsgate',
    'database': 'mongodb://localhost:27017/db'
};
```
Secret is a passphrase used to encrypt and decrypt the Json web token. Change it if you want to reset all sessions.
The project needs a mongo database, you need to set the key database to connect the app with the database.
4. Run the project    : `npm run prod` or `npm start` with you have nodemon 

### Run the project with docker compose
⚠️  This step is not fully finished  ⚠️  

1. (optional) if the containers are already running, stop them : `docker-compose down`
2. Pull the image (update image) : `docker-compose pull` 
3. (TO DO) set config file :
```js
module.exports = {
    'secret': 'cowboybepopestmoinsbienquesteinsgate',
    'database': 'mongodb://mongo:27017/prod' // do not change
};
```
The docker-compose.yml include the node container and the Mongo database. You don't need to change the database key.
