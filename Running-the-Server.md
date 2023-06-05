This is assuming Windows 10.

## Pre-requisites
[Docker](https://docs.docker.com/docker-for-windows/install/)

The scripts here assume docker-compose standalone. For Windows, this seemingly can be installed with the installer, but for Linux, see [here](https://docs.docker.com/engine/install/).
Simply running `sudo apt-get install docker-compose` apparently installs a version that is old and lacks the necessary functionality for these compose files.

You might want to add your server runner to docker group, to avoid its root privilege requirement

An example of such action might be as follows (via https://askubuntu.com/a/739861)

```shell
# add current user to docker group
sudo usermod -aG docker $USER
```

## Before Running the Server
Make sure you that you have executed 'nasher_install.bat' to build the module before continuing.

### Developer Functionality and DM whitelisting
If you want to whitelist public DM cd keys, add your own Discord webhook, and/or access developer functionality, edit [these 2das](https://github.com/b5635/the-frozen-north/tree/master/templates) and copy them to `override` for dev server functionality or `server/override` for production server functionality.

The entirety of the server folder and the override have gitignore rules to make sure these secrets are never committed. **Obviously, if you plan on committing this to an online repo, make double sure that these secrets aren't exposed.**
### Running the Development Server
Run `run_server_dev.bat` to start the server. 

**Make sure you have executed** `run_server_dev_seed.bat` **at least once it or it will shut down.**

### Running the Production Server
**Make sure you have executed** `run_server_dev_seed.bat` **at least once before running the following .bat file.**

Also, create a text file in `server/config` and call it `nwserver.env`. Add these three lines below:

```
NWN_PORT=<PORT OF CHOICE>
NWN_PUBLICSERVER=1
NWN_SERVERNAME=<NAME OF SERVER>
```

Next, create a text file in `server` and call it `docker-compose.yml`. Add the following lines (pulled from the dev yml files):
```
version: "3.7"

services:
    tfn-server:
        hostname: tfn_server
        container_name: tfn_server
        image:  nwnxee/unified:<REPLACE FROM docker-compose-dev.yml>
        env_file:            
            - ${PWD-.}/config/common.env
            - ${PWD-.}/config/nwserver.env
        restart: unless-stopped
        stdin_open: true
        tty: true
        volumes:
            - ${PWD-.}/logs:/nwn/run/logs.0
            - ${PWD-.}/:/nwn/home
            - ${PWD-.}/logs:/nwn/data/bin/linux-x86/logs.0
        ports:
            - "<PORT OF CHOICE>:<PORT OF CHOICE>/udp"
   influxdb:
        hostname: influxdb
        image: influxdb:1.7
        restart: unless-stopped
        env_file: ${PWD-.}/config/influxdb.env
        ports:
        - '8086:8086/tcp'
        - '8089:8089/udp'
        volumes:
        - influxdb:/var/lib/influxdb
   grafana:
        hostname: grafana
        image: grafana/grafana:6.0.1
        restart: unless-stopped
        depends_on:
        - influxdb
        env_file: ${PWD-.}/config/grafana.env
        ports:
        - '3000:3000/tcp'
        volumes:
        - ./grafana-provisioning:/etc/grafana/provisioning
        - grafana:/var/lib/grafana
volumes:
  influxdb:
  grafana:
```

### InfluxDB/Grafana

These are not needed to run the server, but offer some profiling functionality which can be interesting and useful.

Make a copy of `/config/grafana-template.env`, and save it as just `grafana.env`. Edit the contents of this with a password to log into Grafana.

Make a copy of `/config/influxdb-template.env`, and save it as just `influxdb.env`. 

Make a copy of `/grafana-provisioning/datasources/nwn.yml.template`, and remove the `.template` on the end of the file name. Edit the contents of this with InfluxDB passwords. Edit this file to contain the INFLUXDB_USER and INFLUXDB_USER_PASSWORD set in `influxdb.env`.

If all goes well, connecting to Grafana can be done by connecting to `https://<your server's IP address>:3000`, and entering the password set in `grafana.env`.


### Conclusion

Finally, execute `run_server.bat` to start the docker instance for the server. It will automatically build the module, copy the appropriate files and run the server.

If you run into any issues, please hop into [Discord](https://discord.gg/qKqRUDZ) and I will help.