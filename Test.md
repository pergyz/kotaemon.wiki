docker network create kotoll

docker run -d --name kotaemon -e GRADIO_SERVER_NAME=0.0.0.0 -e GRADIO_SERVER_PORT=7860 -p 7860:7860 --network kotoll -it ghcr.io/cinnamon/kotaemon:main-full  
docker exec -it kotaemon /bin/bash

docker run -d --name ollama -p 11434:11434 --network kotoll -it ollama/ollama  
docker exec -it ollama /bin/bash  
ollama pull llama3.1:8b  
ollama pull nomic-embed-text