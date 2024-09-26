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
  - Test by running `$ ssh aws-ucsc-amazon`
    ![image](https://github.com/user-attachments/assets/dedfa6f2-fe72-4074-9cf0-ea9eb12de211)



### How to Deploy
1. Build the project (takes about 20 min)
   ```
   $ npm run build
   ```

2. Run the `deploy.sh` script. This will:
- Builds docker image and saves it to `app.tar`
- Transfers app.tar to aws server (takes about 1 hour)
- Transfers SQL files to the aws server
- Removes old docker image, loads the new docker image


### If Deploy Script Fails:
The deploy script can fail or hang in numerous cases:
- `duplicate session: runningAmazon`: old tmux session `runningAmazon` already exists 
  - this will stop subsequent commands from running
  - Fix: `Crtl + c` to stop the script and run subsequent commands manually in tmux session
- Out of space when running `sudo docker load -i app.tar`
  - Fix: remove old `postgres` docker image 
    ```
    $ sudo docker image ls
    $ sudo docker rmi [id of postgres image]
    ```
- error after `Ctrl + C` and `sudo docker-compose down`:
![image](https://github.com/user-attachments/assets/1bc7ac58-236c-496a-855b-46b0020e2a2b)
  - Fix: redo everything 




