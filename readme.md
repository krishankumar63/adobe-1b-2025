docker build --platform linux/amd64 -t smart-searcher:latest .

docker run -it --rm -v "$(pwd)/MAIN":/app/main smart-searcher