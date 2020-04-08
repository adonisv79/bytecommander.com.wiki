# Instructions
Create a file named 'Dockerfile' in your node project root and enter the following
```
FROM node:10

# Create app directory
WORKDIR /usr/src/app

# Install app dependencies
# A wildcard is used to ensure both package.json AND package-lock.json are copied where available (npm@5+)
COPY package*.json ./

# If you are building your code for development and want the dev dependencies use 'RUN npm install' only
RUN npm ci --only=production

# Run our production build script from package.json
run npm run build

# Copy the distributable files
COPY dist/* dist/

# Default port for our node project
EXPOSE 8080

# Execute node on index.js
CMD [ "node", "index.js" ]
```

Docker can ignore some files thru the '.dockerignore' file. create one and enter the following
```
# Repositories
.git

# IDEs
.vs
.idea

# Non-production items in our codes
docs
coverage
src
node_modules
npm-debug.log
```
this ensures devdependency files and other 