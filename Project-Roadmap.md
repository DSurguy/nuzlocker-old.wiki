The purpose of this application is to provide a cross-platform and accessible solution for pokemon players to track their nuzlocke runs. 

The key points the app should hit are the following:
- Track encounters by route
- Track caught pokemon
- Track achivements (custom)
- Apply rulesets to runs
- Track pokemon stats

Most of these datapoints are optional for most runs/players, but the framework should support it.

Rough deliverables by version
- __0.1.0__
  - client app skeleton
  - web server skeleton (api and static)
  - pokeapi proxy cache
- __0.2.0__
  - Some style/design
  - authentication and registration
  - basic database/store architecture
- __0.3.0__
  - Load game data from pokeapi and allow run creation
    - Pokemon Red/Blue for Game Boy
  - Initial cleanup
  - publish to server
- __0.4.0__
  - Track encounters by route
- __0.5.0__
  - Update pokemon status
    - Alive status
    - Metadata (name, stats, moves, etc)
- __0.6.0__
  - Apply rules to runs
- __0.7.0__
  - Guiding content (next routes, next goal, rules)
- __0.8.0__
  - Cross-platform work
- __0.9.0__
  - Cleanup, presentation
- __1.0.0__
  - Launch

Ideally, 1.0 launch allows users to register and track runs for pokemon red/blue from a web browser on any device.