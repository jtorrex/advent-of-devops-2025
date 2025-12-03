## Build the image
build:
	time docker build -t advent-day2:v1 .

# Check size
change:
	echo "console.log('test');" >> src/index.ts

## Verify the non-root user
rebuild:
	time docker build -t advent-day2:v2 .

## Chekc cache usage
check-cache:
	docker build -t advent-day2:v3 . --progress=plain

cache-efficiency:
	docker build -t advent-day2:latest . \
  --progress=plain 2>&1 | grep -c "CACHED"

buildkit-features:
	RUN --mount=type=cache,target=/root/.npm \
    npm ci


