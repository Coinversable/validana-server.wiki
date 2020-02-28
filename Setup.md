## Setup:
* For a quick test setup docker-compose is properly easiest, however Windows Home does not support docker.

### Setup server with database using docker-compose:
* (processor) See the [Validana Processor](https://github.com/Coinversable/validana-processor/wiki/Setup) for instructions.
* (non-processor) See the [Validana Node](https://github.com/Coinversable/validana-node/wiki/Setup) for instructions.

### Setup server using docker:
* Setup the [Validana Node](https://github.com/Coinversable/validana-node/wiki/Setup) or [Validana Processor](https://github.com/Coinversable/validana-processor/wiki/Setup).
* Download and install docker ([Windows Pro/Education](https://download.docker.com/win/stable/Docker%20for%20Windows%20Installer.exe), [Mac](https://download.docker.com/mac/stable/Docker.dmg), [Linux](https://docs.docker.com/install/#supported-platforms), you can ignore the popup asking you to create an account).
* Download the [Dockerfile](https://raw.githubusercontent.com/Coinversable/validana-server/master/Dockerfile) file.
* Fill in the variables in the docker file. (Alternately you can provide them when starting the docker using `-e VARNAME=VALUE` flags.) See [Config](Config) for what everything does.
  * If you are running a test environment you properly want to set VSERVER_CACHING to false.
* Run `docker build -f Dockerfile -t vserver .` where the server was downloaded.

### Setup server standalone:
* Setup the [Validana Node](https://github.com/Coinversable/validana-node/wiki/Setup) or [Validana Processor](https://github.com/Coinversable/validana-processor/wiki/Setup).
* Download and install [node.js](https://nodejs.org/en/).
* Create a [config file](Config) for the server. (Alternately use environment variables.)
  * If you are running a test environment you properly want to set VSERVER_CACHING to false.

## Starting:
### Start server using docker:
* The first time use `docker run --name vserver -d vserver`.
* Subsequent times use `docker start vserver`.
* Log can be viewed using `docker logs vserver`.
* Using default settings you can now for example request all contracts at: http://localhost:8080/v1/contracts

### Start server standalone:
* Run `npm start path/to/config.json` (From the folder the server is downloaded to.)
  * Everything will be logged to the standard output, most notably watch the first few seconds to see if there are problems with the setup.
* Using default settings you can now for example request all contracts at: http://localhost:8080/v1/contracts

## Shutdown:
### Shutdown server using docker:
* Run `docker stop vserver`.

### Shutdown server standalone:
* Send a SIGINT for a graceful shutdown, send a SIGTERM for an attempted graceful shutdown, but a hard shutdown after 10 seconds, send a SIGKILL for an immediate shutdown.