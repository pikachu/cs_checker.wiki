1. Make sure you've run

   ```
   npm install .    # In project root directory
   ```

2. Install Postgres
  * Linux `sudo apt-get install posgresql`
  * Non-Linux `brew install postgres`

3. Create postgres user and database

   ```
   sudo su - postgres  
   psql  
   CREATE USER <your account username> PASSWORD 'password';  
   CREATE DATABASE cs_checker with owner <your account username> ;  
   \q  
   ```

4. Fill your username and password into the .env file

   ```
   DB_HOST='localhost'
   DB_USER='<your user name>'
   DB_PASSWORD='password'
   DB_NAME='cs_checker'
   ```

5. Create tables

   ```
   npm run migrate       # in project directory
   ```

