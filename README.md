# E-comm

**backend :**

npm init

npm i cors dotenv express jsonwebtoken mongoose multer nodemon razorpay stripe validator cloudinary bcrypt

* cors - allow frontend to access backend
* dotenv- env variables
* express - use APIs
* jsonwebtoken - user authentication
* mongoose - database connectivity
* multer - to store images on cloudinary
* nodemon - restart backend itself when changes are made in the code
* razorpay and stripe - for online payment integration
* validator - for user data validation
* bcrypt - encrypt user's password and store it in database
* axios- to make api calls
* react-router-dom: for routes
* react-toastify - display toast notifications

  FILES:
* conig-configurations
* middleware
* models - models of mongoose(schema)
* controllers - main logic of backend
* routes

"server": "nodemon server.js" in scripts

"type": module

to run - npm run server

extension-thunder client

mongo db : new project -> create project -> create cluster -> create deploymnet -> connect (set username and password : niharika, 1234) -> create database user -> copy connection string (till mongodb.net) using this string we can connect mongoose package with mongodb and paste in it .env and replace password -> done -> network access -> add IP address -> allow access from anywhere

cloudinary : generate new api key -> new api key -> renam -> cope api key, secret and cloud name and paste in .env

The flow is: **Request -> Server -> Middleware -> Route -> Controller -> Model -> Database.**

admin file:

npm create vite@latest .

npm i axios react-router-dom react-toastify

npm install tailwindcss @tailwindcss/vite

npm fund
