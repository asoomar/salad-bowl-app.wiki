### Overview
The Nyx CLI allows developers to easily switch between development and production mode while making changes to an expo project. There are a some configs that need to change when preparing for a release and using nyx commands can make this process super easy and efficient. Some configs that are updated include a Mode.js file and fields in the app.json. This project uses firebase, so it allows us to test in a development firebase project instead of the production firebase project.

### Other Uses
Because Nyx sets the production or development state in the Mode.js file, you can reference this variable in the code as well. This allows you to have separate behavior when testing (allows you to be more efficient if needed). 

Ex: This is used to reduce the number of players needed from 4 players (production) to 2 players(development), making it easier/quicker to test.

### Commands
|Commands|Description|
|---|---|
| `nyx mode` | Check which mode your project is in (development/production) |
| `nyx dev` | Switch your project to development mode |
| `nyx prod` | Switch your project to production mode |
| `nyx fix` | Fix the corrupted Mode.js file |
| `nyx` | See the list of commands available |

