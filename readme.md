docker build --platform linux/amd64 -t smart-searcher:latest .

docker run --rm -v "$(pwd)/MAIN:/app/MAIN" --network none smart-searcher:latest