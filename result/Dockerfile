FROM node:26.13.1-alpine3.24 AS base 

# add curl for healthcheck
RUN apk add --no-cache curl tini

WORKDIR /usr/local/app

COPY package*.json ./
RUN npm ci --omit=dev && \
 npm cache clean --force && \
 mv /usr/local/app/node_modules /node_modules

#Set tini as the entrypoint for all stages
ENTRYPOINT ["/sbin/tini", "--"] 

FROM base AS dev
RUN npm install -g nodemon 
COPY --chown=node:node . .
ENV PORT=8080
EXPOSE 8080
USER node
CMD ["node", "server.js"]

FROM base AS final
ENV NODE_ENV=production
ENV PORT=8080
COPY --chown=node:node . .
USER node
EXPOSE 8080
CMD ["node", "server.js"]
