## Build the image
build:
	docker build -t advent-day1:latest .

# Check size
size:
	docker images advent-day1:latest --format "{{.Repository}}: {{.Size}}"

## Verify the non-root user
check-user:
	docker run --rm advent-day1:latest whoami

## Run the application
run:
	docker run -p 8080:8080 -it advent-day1:latest

## Test the application
test:
	curl -s http://localhost:8080
