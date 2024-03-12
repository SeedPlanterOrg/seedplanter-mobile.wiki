## Frontend .env Example:

Add a .env in the following format in the /Frontend.
Use EXPO_PUBLIC so that expo can read env variables.

`EXPO_PUBLIC_PORT="3000"`<br>
`EXPO_PUBLIC_IP="http://10.0.0.12"` (your IPv4)<br>
`EXPO_PUBlIC_DEPLOYMENT="deployment.url"`<br>
`EXPO_PUBLIC_LOCALHOST="http://localhost"`<br>

example usage (no imports needed):

`const PORT = process.env.EXPO_PUBLIC_PORT;`

## Backend .env Example:

Add a .env in the following format in /Backend folder.

`PLANTDB_URL="mongodb+srv://user.your/mongo/url"`<br>
`OPENAI_API_KEY=""`<br>
`OPENAI_ORG_KEY=""`<br>
`JWT_SECRET="secret"`<br>
`PORT="3000"`<br>
`IP="http://10.0.0.12"` (your IPv4)<br>
`DEPLOYMENT="deployment.url"`<br>
`LOCALHOST="http://localhost"`

example usage:

`require("dotenv").config();`<br>
`const PORT process.env.PORT`