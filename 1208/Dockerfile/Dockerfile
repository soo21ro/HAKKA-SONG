FROM node:22-alpine
WORKDIR /site
RUN npm install --global serve
COPY . .
ENV PORT=10000
EXPOSE 10000
CMD ["sh", "-c", "serve -s . -l tcp://0.0.0.0:${PORT:-10000}"]
