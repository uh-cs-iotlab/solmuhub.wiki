# Getting started

Start by cloning the repository and install node dependencies. You may also want to install dev dependencies. To compile client files, run `npm run-script build`. If you are in development environment, the build will not end because it is watching for changes in source files.

Run IoTHub with `node .`. If it is the first time you run the hub, you will be asked to enter admin credentials. A user will be created in database. Remember you can also store credentials inside a JSON file and specify the path to the file in `server/config.json` with the key **adminCredentials**. The format of this file must be this one:

```
{
   "email": YOUREMAIL,
   "username": YOURUSERNAME,
   "password": YOURPASSWORD
}
```
Note that **username** key is optional.

You can now access the documentation of the hub API at `/doc`.

If you run the hub in development environment and if you specified an admin user either with a file or via the assistant, you will be logged in automatically and the access token will be printed in the console.