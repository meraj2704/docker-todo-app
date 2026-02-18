# Use Node.js official image
FROM node:20

# Set working directory
WORKDIR /app

# Copy package.json & package-lock.json first
COPY package*.json ./

# Install dependencies inside container
RUN npm install

# Copy the rest of your code
COPY . .

# Expose port
EXPOSE 3000

# Start the app
CMD ["node", "server.js"]