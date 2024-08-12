# Browser-based Admin Portal 

The [Admin Portal](https://github.com/midiaries/datahub/wiki/Glossary#admin-portal) consists of two components – a web frontend and an API backend. 

The files for these components can be cloned from the following [midiaries GitHub](https://github.com/midiaries) repositories: 

* Frontend: https://github.com/midiaries/admin-frontend 

* Backend: https://github.com/midiaries/admin-backend 


## Admin Portal dependencies 

In order to use the Admin Portal, you or the IT team that you are working with will need to have access to or installations of the following: 

* [Node](https://nodejs.org/) 
  * v16 works best for CI builds and expectations currently, but newer versions may work as well 
  * If you do not currently have C++ Build Tools installed, install them while installing Node 

* [Yarn](https://classic.yarnpkg.com/) 
  * You can stick with plain [NPM](https://www.npmjs.com/) but... yarn makes things prettier and faster! 

* [ffmpeg](https://ffmpeg.org/) 
  * Note the paths to ffmpeg and ffprobe, as these are both necessary for the backend to function 

* A [MySQL 5.7 database](https://dev.mysql.com/doc/relnotes/mysql/5.7/en/) with username and password 
  * 5.7 is used currently due to some query limitations and how the data is stored in JSON structures 
  * 8.0 also works (at least on Windows) 
  * Future versions of MiDRF aim to allow a broader range of database options, such as PostgreSQL and MariaDB 

* [Google Cloud Platform (GCP)](https://cloud.google.com/docs) access 
  * The MiDRF API relies on GCP for the Cloud Storage API (to temporarily store the audio file during transcription) and the Speech-to-Text API (to create the actual transcript text for the audio file) 
  * This will require a JSON file containing a service account that has access to the Storage API, referenced in the backend's .env file 
  * Future versions of MiDRF hope to provide a transcription service that can be swapped out to other providers 

* An SMTP email account 
  * This is necessary if you would like to add additional users to have access to your Admin Portal 
  * Any Gmail account can serve as an SMTP account 

In order to deploy the Admin Portal, you or the IT team that you are working with will need either: 
* A [Docker](https://www.docker.com/) host for the frontend and backend containers 

* A server that can run the Node Backend server and somewhere to deploy the production build of the Frontend server  


## Admin Portal configurations 

After cloning the frontend and backend, the environment variables for the Admin Portal can be configured via simple .env files. Each repository contains an `example.env` file to ensure that key variables are provided and expedite the setup process. 

In both repositories, copy `example.env` to `.env`, and then configure the following variables: 


### Frontend 

* `API_BASE_URL`: location of API during development running via yarn dev 
  * example: `http://localhost:3000` 
  * Will rewrite `http[s]://frontend-example-url/api` to this path, dealing with CORS and other issues for you 

* `STORAGE_PATH`: absolute or relative path to local/Docker file storage directory 
  * If you are running this locally and placed `storage` in the parent directory, set to the relative path `../storage` 
  * If you are running this using Docker, set to `/opt/storage/` 

* `VUE_APP_API_BASE_URL`: location of API during production (e.g. container name and port specified in backend `.env`) 
  * example: `http://container-name:3000` 
  * Will rewrite `http[s]://frontend-example-url/api` to this path, dealing with CORS and other issues for you 

* `VIRTUAL_HOST`: used for some reverse proxies to auto-detect and configure 
  * example: `frontend-url.localhost` 

* `TZ`: time zone the server is running in 
  * example: `America/Detroit` 


### Backend 

* `APP_BASE`: full URL of site 
  * example: `https://app-name.your-url.edu` 

* `APP_NAME`: name displayed in headers on site 
  * example: `MI Diaries` 

* `DBHOST`: database server - hostname 

* `DBNAME`: database server - database name 

* `DBUSER`: database server - username for connection 

* `DBPASS`: database server - user password for connection 

* `DBTYPE`: database server – type 
  * Just use `mysql` for now, or it'll probably break 

* `FFMPEG_PATH`: path on server to `ffmpeg` executable 
  * If using the Dockerfile in the repo, will be at `/usr/local/bin/ffmpeg` 

* `FFPROBE_PATH=`: path on server to `ffprobe` executable 
  * If using the Dockerfile in the repo, will be at `/usr/local/bin/ffprobe` 

* `FORM_SECRET`: secret key to use for forms and mobile app to talk to your Admin Portal 
  * Can use the [MiDRF App-Builder](https://builder.mi-diaries.org/build) to generate it for you 

* `FROM_EMAIL`: email address for sending password reset, account activations, signups, notices, etc 
  * example: `App Support<apps@mi-diaries.org>` 

* `FROM_SIGNATURE_EMAIL`: The contact email included in the signature of the setup emails. 

* `GCS_BUCKET_NAME`: bucket name on Cloud Storage 
  * example: `youractualbucketname` 

* `GCS_FOLDER_NAME`: folder name on Cloud Storage, made inside `GCS_BUCKET_NAME` location 
  * example: `transcriber_uploads` 

* `GCS_PRIVATE_KEY_PATH`: path on server to the GCS service account key 
  * if using the Docker compose file in the repo, you can just use `./gcs-key.json` and set up the mount in `docker-compose.yml` 

* `GCS_USE_FOLDER`: whether to drop uploads in a folder or not 
  * just use `true` unless you have good reason not to! 

* `JWT_AUDIENCE`: A JSON Web Token authentication setting. 

* `JWT_ISSUER`: A JSON Web Token authentication setting. 

* `NODE_ENV`: environment the system is running in - `development` or `production` - to pass to the node server 
  * enables hot reload and watching files, vs proper production methods 

* `PORT`: port the API server will listen on 
  * example: `3000` 
  * if using the Docker compose file in the repo, you can stick with `3000` 

* `RECAPTCHA_SECRET`: Google ReCaptcha key for signup captchas 
  * currently unused 

* `SECRET`: long random string or phrase (without spaces) to use as an encryption base for authentication tokens 
  * example: `ImNotSureWhatYouWantFromThisButHereItIsAnyway` 

* `SMTP_HOST`: email server name 
  * example: `mail.yourdomain.com` 
  * If you are using a personal Gmail account, use: `smtp.gmail.com` 

* `SMTP_PASS`: user pass when accessing `SMTP_HOST` 
  * If you are using a personal Gmail account, insert an app password here, not your account password 

* `SMTP_USER`: username when accessing `SMTP_HOST` 

* `STORAGE_PATH`: absolute or relative path to local/Docker file storage directory 
  * If you are running this locally and have `storage` in the parent directory, set to the relative path `../../storage`  
  * If you are running this using Docker, set to `/opt/storage/` 

* `SUBJECT_PREFIX`: capitalized characters used to prefix Subject IDs  
  * example: `MCD` 
  * produces IDs in form of `{SUBJECT_PREFIX}-{zero-padded numbering of SUBJECT_LENGTH}` 

* `SUBJECT_LENGTH`: number of characters to use for Subject IDs 
  * example: `5` 
  * examples above would produce `MCD-00001`, `MCD-00002`, etc 

* `TZ`: time zone the server is running in 
  * example: `America/Detroit` 

* `VIRTUAL_HOST`: used for some reverse proxies to auto-detect and configure 
  * example: `backend-url.localhost`  


### Other First-Time Configuration Steps 

* If you are running MiDRF locally, versus via Docker, create a new directory named `storage` at the path you specify in the backend .env file above, then create two new directories, `stream` and `wav` inside of the `storage` directory 

* Update your mySQL server settings to allow for report generation by opening a client command line with access to your mySQL server and running the following command: `SET GLOBAL sql_mode=(SELECT REPLACE(@@sql_mode, 'ONLY_FULL_GROUP_BY',''));` 

* Navigate to `\admin-frontend\src\plugins\` and open the file named `app-strings.js` with a compatible IDE or text editor 
  * Set the variable named `formSecret` to equal the `FORM_SECRET`value from the admin-backend .env file 
  * Set the variable named `subjectPrefix` to equal the `SUBJECT_PREFIX` value from the admin-backend .env file 
  * This is also where you can set the admin portal display name by changing the value of the `appName` variable 


## Initializing the Admin Portal locally 

Once you have configured the frontend and backend `.env` files and completed the other setup steps, you can follow the following steps to run the Admin Portal locally on your computer: 


### Starting up the backend 

* Open a new terminal window and change the directory to where you have the files for the backend  

* Run `yarn install` and wait while it fetches and installs all the dependencies needed 
  * If you get a `node-gyp failure to build` error while running `yarn install` and your version of Python is 3.12 or higher, then install [python-setuptools](https://setuptools.pypa.io/en/latest/index.html) and run `yarn install` again. 

* Once completed, run `yarn sequelize db:migrate` to initialize the database with all the migrations 
  * This step sets up all the tables, configures some starting defaults, and preps everything for you 
  * While the migrations run, it'll output what it's doing and what step it is on, including outputting the default Username and Password for logging in the first time 

* Once migrations are completed successfully, you can run `yarn dev` to start the backend; include `--fix`  if there are any line break errors 

* When successful, the screen should show something similar to: 
```
yarn run v1.22.19 
  $ nodemon src/ 
  [nodemon] 1.19.4 
  [nodemon] to restart at any time, enter `rs` 
  [nodemon] watching dir(s): *.* 
  [nodemon] watching extensions: js,mjs,json 
  [nodemon] starting `node src/` 
  info: MCD API v1.8.3 started on http://localhost:3002` 
```

### Starting up the frontend 

* Open a new terminal window and change the directory to where you have the files for the frontend   

* Run `yarn install` and wait while it fetches and installs all the dependencies needed 
  * If you get a `node-gyp failure to build` error while running `yarn install` and your version of Python is 3.12 or higher, then install [python-setuptools](https://setuptools.pypa.io/en/latest/index.html) and run `yarn install` again. 

* Once completed, pick a port number (e.g. 8080) that's free on your system, and run `yarn serve --port {that port}` 
  * example: `yarn serve --port 8082` 

* It'll build everything needed to run the frontend, and once completed, the screen should show something similar to: 
```
DONE  Compiled successfully in 5738ms 

  App running at: 
  - Local:   http://localhost:8082/ 
  - Network: http://xxx.yyy.zzz.ttt:8082/ 
  Note that the development build is not optimized. 

  To create a production build, run yarn build.
```

### Accessing your local Admin Portal 

* Open your browser and visit the URL listed above and add `/admin` at the end 
  * In the example provided above, this would be `http://localhost:8082/admin` 

* On first setup, you'll need to login with the following credentials: 
  * Email Address: `[setup@this.app`](mailto:setup@this.app) 
  * Password: `ChangeMePlease!` 


### Steps to Update the Admin Portal 

* Fetch changes for both the admin-frontend and admin-backend repos 

* Run `yarn install` in both directories 
  * Run `yarn sequelize:db migrate` in your admin-backend directory to ensure your database is updated with any additional columns or formatting 

* Re-update your mySQL server settings to allow for report generation by opening a client command line with access to your mySQL server and running the following command: `SET GLOBAL sql_mode=(SELECT REPLACE(@@sql_mode, 'ONLY_FULL_GROUP_BY',''));` 

* Cross check the`example.env` files provided in each directory against your .env files for each to make sure there are no new configuration settings you need to include 
  * Add any new configuration settings if there are 

* Re-update the variables in your`admin-frontend/src/plugins/app-strings.js` to match the configuration settings in your .env files 

* Launch each normally, as described above! 


## Additional Admin Portal technical information  

The frontend is written in JavaScript, utilizing [Vue](https://vuejs.org/) styled with [Vuetify](https://vuetifyjs.com/), and the API is running on top of [FeathersJS](https://feathersjs.com/) to provide an easy to use and extensible framework for both database interaction and the handling of Diaries from the mobile app or directly inside the admin portal. 


## Configuring the online sign-up form 

MiDRF comes with a browser-based sign-up form that is linked to the database of your Admin Portal, allowing participants to easily register for your project using an online form. The steps below will help you to configure the sign-up form for your project. 

* Navigate to `\admin-frontend\src\router\views\` and open the file named `Signup.vue` with a compatible IDE or text editor 

* In the line `<span class="font-weight-bold text-decoration-underline">IMPORTANT</span>: (extra info e.g. signing up children etc)`, change the text ` (extra info e.g. signing up children etc)` to any important sign-up information you would like displayed at the top of the form 

* In the line beginning with `Thank you for your interest in participating in PROJECT NAME`, change the text `PROJECT NAME` to the name of your research project. 

* In the line ` To view the full Research Participant Information and download a copy of the Consent Form, please visit (CONSENT LINK)`, change the text `(CONSENT LINK)` to a URL where participants can view your consent form. 

* If you would like to collect Date of Birth information on your sign-up form, locate the code section shown below and delete the `<!---` and ` --->` lines  
```
<!--- 
<v-col class="py-1" cols="12" sm="4"> 
     <EditorDate 
          :clone="user.metadata" 
          field="dateOfBirth" 
          label="Date of Birth" 
          :maxDate="$moment().subtract(3, 'year').format('YYYY-MM-DD')" 
          :required="true"> 
     </EditorDate> 
</v-col> 
--->
```

  * Additional sample questions from the original MI Diaries project are included as commented-out code below the email request section and above the Helpful Information section. These questions are available for reference if your project requires additional sign-up information from participants. 

* The line `Thank you very much for registering in this project. Our research team will be in contact with you soon via email with instructions for recording yourself, and with regular diary prompts. If you don't hear from us within 48 hours, please check your spam folder.` is displayed to participants after they submit their form. You can edit this text to display the confirmation information you would like participants to see after completing the form. 

After you have edited and saved `Signup.vue`, you can view your sign-up form in your browser by visiting the URL you specified in the `.env` file and adding `/signup` at the end; e.g., an instance of MiDRF being run locally on port 8082 would have the sign-up form at `http://localhost:8082/signup`