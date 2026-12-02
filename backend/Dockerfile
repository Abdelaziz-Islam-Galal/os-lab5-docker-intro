FROM node:26-alpine

# npm install fails if working directory is /, idk why exactly
WORKDIR /app

COPY package*.json ./
RUN npm install

# copy code into the container
COPY . .

# applying the comment: // Ensure this path exists in your container or is mounted to a volume
RUN mkdir -p data

# expose port 3000
EXPOSE 3000

CMD ["node", "server.js"]

# References
# - https://hub.docker.com/_/node