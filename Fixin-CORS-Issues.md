To fix CORS errors that could come up in using Valet for local development, follow these instructions:

1. Create a new file at `/usr/local/etc/nginx/valet/` called `cors.conf` (the name can be set to anything)
1. Past the code below into the file within the main `server` block.
    ```
    add_header Access-Control-Allow-Credentials 'true';
    add_header Access-Control-Allow-Headers 'Content-Type,Authorization';
    ```
1. Restart Valet using `valet restart`