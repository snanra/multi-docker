FROM node:alpine
WORKDIR "/app"
COPY ./package.json ./
RUN npm install
COPY . .
# The 'start' in the below command, is a scripts mention in pakage.json file.
CMD ["npm", "run", "start"]