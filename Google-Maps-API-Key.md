##How to get your own Google Maps key and use it for this project
This project uses Google Maps. The API is necessary for the bot to track PokeStop locations and set paths to them.

### How to use Google Maps API:
1. Go to [Google API Console](https://console.developers.google.com/)
2. If it's the first time, click 'Next' on a bunch of pop-ups or just click somewhere where the pop-ups aren't
3. Create Credentials

 ![Credentials](http://i.imgur.com/rTzIfVp.png)
   - Select a project: Create a project
   - Project name: Anything you want
   - Yes/No for email
   - Yes to agree to ToS
   - Click create.

4. Get your API Key
   - Click on Credentials again
   - Click Create --> API
   - Choose 'Server Key'
   - Click 'Create' and then copy the API Key somewhere
   
   ![API Server Key](http://i.imgur.com/csEFWKd.png)

   ![API Server Key](http://i.imgur.com/0vuswBR.png)

5. Enable the following Google Maps API
   - Google Maps Directions API Service - Enables Google Direction Services
     - Click on 'Library'
     - Click 'More' Under Google Maps APIs
     - Choose Google Maps Directions API
     - Click 'ENABLE'

*Note: Creating a project for each bot gives each bot its own request quota. This allows for multiple bots without quickly using up their quota.

### Configuration of API Key
Inside your `config.json` file you need to put this key in between the quotes after `"GMAPS_API_KEY": "KEY_GOES_HERE",`

*This area borrowed from [PokemonGo-Map](https://github.com/AHAAAAAAA/PokemonGo-Map/wiki/Google-Maps-API-Key) and edited for our use.