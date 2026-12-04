# bone-native
A React Native Expo managed skeleton project configured for use with Bone Framework Oauth2 API.
## requirements
- Expo CLI https://docs.expo.dev/get-started/installation/
- Expo Go iOS https://apps.apple.com/us/app/expo-go/id982107779
- Expo Go Android https://play.google.com/store/apps/details?id=host.exp.exponent&gl=US
- Proxyman https://proxyman.io/
- Optional but recommended for the backend is to use the Docker dev environment https://github.com/delboy1978uk/lamp.
## installation
### frontend
Clone the repository, then remove our git repo info and initialise your own, and commit the files
```
git clone git@github.com:delboy1978uk/bone-native.git newprojectname
cd newprojectname
rm -fr .git
git init
git add .
git commit -a
```
### backend
A pre-configured project built using Bone Framework with OAuth2 login
https://github.com/delboy1978uk/bone-native-backend-api
This example uses the recommended Docker dev environment for the backend.
```
git clone git@github.com:delboy1978uk/lamp.git lampstack
cd lampstack
rm -fr .git
rm -fr code
git clone git@github.com:delboy1978uk/bone-native-backend-api.git code
cd code
rm -fr .git
git init
git add .
git commit -a
```
## setup
### backend
The backend (bone-native-backend-api) runs on a local k3d cluster as a dev site at `https://bone-native.localhost` (namespace `bone-native-backend-api-dev`), with an mkcert certificate.

Trust the mkcert root CA in the iOS simulator:
```
xcrun simctl keychain booted add-root-cert "$(mkcert -CAROOT)/rootCA.pem"
```

On a physical phone, set its Wi-Fi proxy to Proxyman on the Mac (port 9090) and turn on SSL proxying for `bone-native.localhost` in Proxyman. Alternatively, install and trust the mkcert root CA on the phone directly.

Create an OAuth2 client and a test user on the cluster:
```
kubectl -n bone-native-backend-api-dev exec -it deploy/site -c php -- vendor/bin/bone client:create
kubectl -n bone-native-backend-api-dev exec -it deploy/site -c php -- vendor/bin/bone user:create
```
The client is a public (PKCE) client with redirect URI `bone://oauth2/callback`.

### frontend
Frontend config files that should be changed are the `./app.json` in the project root and the files found in `./app/config`.
### backend
Backend Bone Framework config files are found in the `./config` folder.
Detailed instructions for how to configure the backend will be added in the future.
Quickly though, start up the lamp stack (see development section below) and then it's;
```
bin/terminal php
composer install
bone migrant:diff
bone migrant:migrate
bone migrant:generate-proxies
bone migrant:fixtures
bone assets:deploy
```
## development
Start up Proxyman, and set your device's Wi-Fi connection to use the proxy.

The backend is already running on the local k3d cluster at `https://bone-native.localhost`.

Start up the frontend
```
cd /path/to/bone-native-project
npx expo start
```
To stop the frontend, it's simply `CTRL-C`.

## environment
Copy `.env.example` to `.env` and edit it with your local values:
```
cp .env.example .env
```