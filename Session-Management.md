# Session Management
Runs by default at [http:localhost:4321](http:localhost:4321)

## Quick run

Terminal 1:
- `npm run dev`

Terminal 2:
- `mongo`

## Detailed instructions for first-time install

- Make a `.env` file in `/session-management` directory
- Put this code inside:

> DATABASE_URL = mongodb://localhost:27017/ads-project
>
> PORT = 4321

- Run Node server
  - Check if you have `node.js` and `npm` installed on your system using `node --version` and `npm --version`
  - Go to `/session-management` directory and run `npm install`
  - Run `npm run dev` for starting a `node` server on port `4321`

- Run `MongoDB` local instance
  - Open a separate terminal
  - Install `mongodb`
  - Run `mongo` command
