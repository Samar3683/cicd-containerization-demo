# Install dependencies
npm install

# Test the app locally first
npm start &
sleep 3
curl http://localhost:3000
curl http://localhost:3000/health
pkill node

# Now test Docker (Docker is pre-installed in Codespaces!)
docker build -t cicd-demo:test .

# Run the container
docker run -d -p 3000:3000 --name test-container cicd-demo:test

# Test it
sleep 3
curl http://localhost:3000
curl http://localhost:3000/health
curl http://localhost:3000/info

# Check container status
docker ps

# View logs
docker logs test-container

# Stop and remove
docker stop test-container
docker rm test-container

# Test with Docker Compose
docker-compose up -d
docker-compose ps
curl http://localhost:3000
docker-compose logs
docker-compose down