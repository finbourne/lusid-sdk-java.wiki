We have provided a set of examples within the [repository](https://github.com/finbourne/lusid-sdk-java/tree/master/sdk/src/test/java/com/finbourne/lusid/tutorials) that demonstrate how to call the LUSID API. The full tutorial series can be found at https://www.lusid.com/app/resources/tutorials.

## Running the Tutorials

The tutorials can be run as tests from within the [`sdk`](https://github.com/finbourne/lusid-sdk-java/tree/master/sdk) folder. First set up your [API credentials](https://github.com/finbourne/lusid-sdk-java/wiki/API-Credentials) (if using a `secrets.json` file place this in the `sdk/src/test/resources` folder) and then run the tests using the following command:

```
$ mvn -e -fae test
```

### Docker
The tutorials can also be run using `docker`. Build and run the container using `docker-compose`

```
$ docker-compose up --build && docker-compose rm -f
```

Alernatively run using `docker` commands

Build the container
```
$ docker build -t finbourne/lusid-sdk-java-test .
```

Run the tests
```
$ docker run --rm -it --name lusid-sdk-java-test -v `pwd`:/usr/src finbourne/lusid-sdk-java-test
```