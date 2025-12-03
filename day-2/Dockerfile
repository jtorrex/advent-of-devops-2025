#Requirements:
#    Maintain the same functionality
#    Reduce build time by minimum 50%
#    Optimize layer caching
#    Follow Docker best practices
#
#Target
#    Build Time Reduction: 50% or more
#    Cache Hit Rate: Maximize layer reuse
#    First Build: May be similar, but rebuilds should be fast

FROM node:20

# Install everything first (breaks cache on any file change)
WORKDIR /app
COPY . .

# Install dependencies (runs every time anything changes)
RUN npm install

# Build the application
RUN npm run build

# Install production dependencies
RUN npm prune --production

EXPOSE 3000

CMD ["node", "dist/index.js"]
