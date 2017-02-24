To run the api, you must setup a webserver with PHP and SQLite and the Phalcon module....OR run the supplied container!  The preferred method is to install [Docker](https://www.docker.com/) and then execute the following commands to fire it up:

```
cd /REPO-DIRECTORY/
docker-compose up
```
You should see something like this:
```
me@my-computer:/REPO-DIRECTORY/$ docker-compose up
Starting phalconjsonapi_php_1
Starting phalconjsonapi_web_1
Attaching to phalconjsonapi_php_1, phalconjsonapi_web_1
php_1 | *** Running /etc/my_init.d/00_regen_ssh_host_keys.sh...
php_1 | *** Running /etc/rc.local...
.....
```

You'll know it's working when you can access the api at it's exposed port: http://localhost:8080/
```json
{
  "meta": {
    "stopwatch": {
      "total_run_time": "3.47 ms",
      "laps": {
        "Booting App": "0.38 ms",
        "Loading Routes": "0.83 ms",
        "Processing Request": "2.25 ms"
      }
    }
  }
}
```
