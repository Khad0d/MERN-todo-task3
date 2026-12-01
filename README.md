# MERN-todo-task3
In this project, I built a simple To-Do app on AWS using MERN (MongoDB, Express, React, Node.js).

## Step 0 – Create the Server

I created an Ubuntu 24.04 server on AWS and logged in with SSH. I added 2 GB of swap memory so the small server would not run out of memory.

## Step 1 – Backend

### Install Node.js

Node.js lets JavaScript run on a server. npm installs JavaScript packages.

```bash
sudo apt update
sudo apt upgrade
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt-get install -y nodejs
node -v
npm -v
mkdir Todo
cd Todo
npm init
```

![Node setup](node-setup.png)

![package.json](package-json.png)

### Install Express

Express is the backend framework. It handles requests to the app.

```bash
npm install express dotenv
node index.js
```

I opened port 5000 on AWS and the app worked in my browser.

![Express](express.png)

### Routes and Models

I created routes for adding, listing and deleting tasks, and a model that defines what a task looks like. I installed Mongoose to work with MongoDB.

```bash
mkdir routes models
npm install mongoose
```

### MongoDB Database

I created a free MongoDB Atlas cluster and saved the connection string in a `.env` file. The `.env` file keeps the password out of the code, and it is not uploaded to GitHub.

![Database connected](db-connected.png)

### Test with Postman

I used Postman to add tasks (POST), list them (GET) and delete them (DELETE).

![Postman](postman.png)

My tasks were saved in MongoDB Atlas.

![Atlas database](atlas-db.png)

## Step 2 – Frontend

React is the frontend. It is the page the user sees.

```bash
npx create-react-app client
npm install concurrently nodemon --save-dev
cd client
npm install axios
```

I created three components: Input, ListTodo and Todo. I opened port 3000 and started the app.

```bash
npm run dev
```

![Todo app](todo-app.png)

## Problems I Fixed

- I pasted code twice by mistake. I cleared the file with `:%d` in vim and pasted it once.
- I typed `vi.env` without a space and got "command not found". The right command is `vi .env`.
- I forgot `sudo` on `swapon` and got "Permission denied".
- I cleared package.json by mistake, so I rebuilt it with `npm init -y` and reinstalled the packages.

## Changes from the Guide

- I used Ubuntu 24.04 and t3.micro instead of Ubuntu 20.04 and t2.nano.
- I used Node.js 22 because Node.js 18 is no longer supported.
- I used MongoDB Atlas because mLab no longer exists.

## What I Learned

- What the MERN stack is and how its parts work together
- How to build a backend with Node.js and Express
- How to store data in MongoDB Atlas
- How to test an API with Postman
- How to build a frontend with React
- How to keep secrets safe in a .env file
