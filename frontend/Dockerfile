FROM node:16-alpine

WORKDIR /app

# Set environment variable
ENV BACKEND_URL=http://host.docker.internal:8000

# Copy frontend code
COPY . /app

# Install dependencies
RUN npm install

# Start app
CMD ["node", "app.js"]