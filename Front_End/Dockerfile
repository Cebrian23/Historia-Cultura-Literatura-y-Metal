FROM denoland/deno:latest

WORKDIR /app

COPY . .

RUN deno task build

CMD ["run", "--allow-net", "--allow-env", "--allow-read", "--allow-ffi", "main.ts"]