### Prerequisites
- Make sure you have the latest changes and have done
  ```
  $ npm run build
  ```
- Make sure you have a `.env` file with `POSTGRES_HOST=pginstance` in the scripts directory
- Make sure you have a `docker-compose.yml` file in the scripts directory"
- Make sure you can ssh into the Amazon EC2 instance:
  - In your `~/.ssh/config` file:
    ```
    Host aws-ucsc-amazon
      HostName aws-ucsc-amazon.com
      IdentityFile ~/.ssh/aws-ucsc-amazon.pem
      User ubuntu
    ```
  - `aws-ucsc-amazon.pem` file found in the discord
  - Test by running `$ ssh aws-ucsc-amazon`:

    <img src="https://github.com/user-attachments/assets/dedfa6f2-fe72-4074-9cf0-ea9eb12de211" width='500'>



### How to Deploy
1. Build the project (takes about 20 min)
   ```
   $ npm run build
   ```

2. Run the `deploy.sh` script. This will:
  - Builds docker image and saves it to `app.tar`
  - Transfers `app.tar` to aws server (takes about 1 hour)
  - Transfers SQL files to the aws server
  - Opens a tmux session and removes old docker image + loads the new docker image


### If Deploy Script Fails:
The deploy script can fail or hang in numerous cases:
- `duplicate session: runningAmazon`: old tmux session `runningAmazon` already exists 
  - this will stop subsequent commands from running
  - Fix: `Crtl + c` to stop the script and run subsequent commands manually in tmux session
- Out of space when running `sudo docker load -i app.tar`
  - Fix: free up some space by removing postgres image, stopped containers, unused docker images, unused volumes, and unused networks
    ```
    $ sudo docker image ls
    $ sudo docker rmi [id of postgres image]
    $ sudo docker container prune
    $ sudo docker image prune -a
    $ sudo docker volume prune
    $ sudo docker network prune
    Clear large system logs:
    $ sudo du -sh /var/log/*
    $ sudo truncate -s 0 /var/log/large_log_file.log

    ```
  - Manually run rest of commands:
    ```
    $ sudo docker load -i app.tar
    $ sudo docker-compose up
    ```
- error after `Ctrl + C` and `sudo docker-compose down`:

  <img src="https://github.com/user-attachments/assets/1bc7ac58-236c-496a-855b-46b0020e2a2b" width='500'>

  - Fix:
    ```
    $ cd ..
    $ cd build
    ```
- error after running `sudo docker-compose up`:
  ```
  app         | [2]   ▲ Next.js 14.2.3                                        
  app         | [2]   - Local:        http://localhost:3002                   
  app         | [2]                                                           
  app         | [2]  ✓ Starting...                                            
  **app         | [2] Error: ENOENT: no such file or directory, open '/home/app/admin-app/.next/prerender-manifest.json**                           
  app         | [2]     at async open (node:internal/fs/promises:639:25)      
  app         | [2]     at async Object.readFile (node:internal/fs/promises:1242:14)                                                                      
  app         | [2]     at async setupFsCheck (/home/app/admin-app/node_modules/next/dist/server/lib/router-utils/filesystem.js:188:40)                   
  app         | [2]     at async initialize (/home/app/admin-app/node_modules/next/dist/server/lib/router-server.js:61:23)                                
  app         | [2]     at async Server.<anonymous> (/home/app/admin-app/node_modules/next/dist/server/lib/start-server.js:249:36) {                      
  app         | [2]   errno: -2,                                              
  app         | [2]   code: 'ENOENT',                                         
  app         | [2]   syscall: 'open',                                        
  app         | [2]   path: '/home/app/admin-app/.next/prerender-manifest.json'                                                                           
  app         | [2] }                                                         
  app         | [2] npm run start-admin exited with code 1                    
  app         | --> Sending SIGTERM to other processes..                      
  app         | [1] npm run start-vendor-api exited with code SIGTERM         
  app         | --> Sending SIGTERM to other processes..                      
  app         | [4] npm run start-accounts exited with code SIGTERM           
  app         | --> Sending SIGTERM to other processes..                      
  app         | [6] npm run start-products exited with code SIGTERM           
  app         | --> Sending SIGTERM to other processes..                      
  app         | [5] npm run start-orders exited with code SIGTERM             
  app         | --> Sending SIGTERM to other processes..                      
  app         | [0]  ✓ Ready in 4.1s                                          
  app         | [0] npm run start-vendor exited with code 0                   
  app         | --> Sending SIGTERM to other processes..                      
  app         | [3]  ✓ Ready in 4.3s                                          
  app         | [3] npm run start-shopper exited with code 0                  
  app exited with code 1 
  ```
  - Fix: idk, rerun everything :(





