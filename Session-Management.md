# Session Management
Runs by default at [http:localhost:4321](http:localhost:4321)

It uses:
`node v9.9.0`, `npm v6.13.7`, `mongo v4.2.3`
***

## Detailed instructions for the first-time install

- Make a `.env` file in `/session-management` directory
- Put this code inside:

> DATABASE_URL = mongodb://localhost:27017/ads-project
>
> PORT = 4321

This is done to ensure that confidential information is not exposed when the project starts using access keys, passwords etc. A common `.env` file will later be enforced for all microservices.

- Run `node` server
  - Check if you have `node.js` and `npm` installed on your system using `node --version` and `npm --version`. If not, please install.
  - `cd session-management`
  - `npm install`
  - `npm run dev` for starting a `node` server on port `4321`

The `node` server uses `nodemon` and so, doesn't need to be restarted after code changes.

- Run `MongoDB` local instance
  - Open a separate terminal
  - Install `mongodb`
  - Run `mongo` command from terminal

The last command is supposed to start both the `mongo` and `mongod` service. For `Windows` users, the environment path needs to be updated to use `mongo` command from the command-line. If path is not updated, go to `C:\Program Files\MongoDB\Server\4.2\bin` path or wherever you have chosen to install it. Now run both `mongo.exe` and `mongod.exe` using double click.

Please make sure that you have completed all the above steps before moving to the next ones.
***

## Quick run

Terminal 1:
- `npm run dev`

Terminal 2:
- `mongo`
