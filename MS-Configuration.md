# Addition of Client-side files to the server

**Setup resource directory**
* In the `build` directory create a `res` directory if it does not already exist.
* Copy over or create symlinks from `macros`, `BrickModels`, `chatplus_en_us.txt`, `names`, and `maps` in your client `res` directory to the server `build/res` directory
* Unzip the navmeshes [here](https://github.com/FrancoisDigitel/Private-Darkflame-Server/blob/main/resources/navmeshes.zip) and place them in `build/res/maps/navmeshes`

**Setup locale**
* In the `build` directory create a `locale` directory if it does not already exist
* Copy over or create symlinks from `locale.xml` in your client `locale` directory to the `build/locale` directory

**Client database**
* Use `fdb_to_sqlite.py` in lcdr's utilities on `res/cdclient.fdb` in the unpacked client to convert the client database to `cdclient.sqlite`
* Move and rename `cdclient.sqlite` into `build/res/CDServer.sqlite`
* Run each SQL file in the order in which they appear [here](https://github.com/FrancoisDigitel/Private-Darkflame-Server/tree/main/migrations/cdserver) on the SQLite database



# Server Configuration


After the server has been built there should be four `ini` files in the `build` director Go through them and fill in the database credentials and configure other settings if necessary.

Inside of `authconfig.ini` add the following 
* 

Inside of `chatconfig.ini` add the following 
* 

Inside of `masterconfig.ini` add the following 
* 

Inside of `worldconfig.ini` add the following 
* 

# Data integrity check

Here is a list of all the needed files and folders.

**Verify**

Your build directory should now look like this:
* AuthServer
* ChatServer
* MasterServer
* WorldServer
* authconfig.ini
* chatconfig.ini
* masterconfig.ini
* worldconfig.ini
* **locale/**
  * locale.xml
* **res/**
  * CDServer.sqlite
  * chatplus_en_us.txt
  * **macros/**
    * ...
  * **BrickModels/**
    * ...
  * **maps/**
    * **navmeshes/**
      * ...
    * ...
* ...