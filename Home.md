This wiki contains all information on the Hive software and how to set it up on the testrack hardware. 

# What is Hive?
Hive is a project which allows us to test probe-rs against a multitude of probes and targets. The problem with properly testing debugging software like probe-rs is that such software interoperates very closely with debug probes and targets. In order to model those pieces of hardware it would be required to write a lot of mocks for all the available hardware which is a seemingly impossible task to do.

The idea of Hive is to be able to test probe-rs directly on the probe and target hardware. This comes with new challenges but enables us to be more confident of our code working properly on a variety of probes and targets which we tested probe-rs on using Hive.

Hive consists of a [hardware testrack](https://github.com/probe-rs/hive) and its corresponding [software](https://github.com/probe-rs/hive-software).

# The Software
Following it is briefly explained how the software works.

The software consists of three main parts which provide all the functionality required to actually perform tests on the hardware:

### Monitor
The monitor is the heart of the Hive testrack. It runs the webserver, all the necessary hardware initialization and the database used to store configuration and user data. Moreover, it manages critical things required for the tests to actually work like testprograms for example (more on that later). This binary is supposed to run constantly on the Hive testrack in order to provide all this functionality. The provided webserver is the only interface of Hive to the outside world and is used for a variety of things such as configuration and test request handling.

### Runner
The runner executes the tests on the hardware using the current probe-rs testcandidate. Therefore the runner binary is unique for each test run as the probe-rs testcandidate is expected to change every test run. It not only contains the testcandidate but also all means to control the testrack hardware to allow it to actually run the tests on the hardware without any help from the monitor.

The monitor and runner have a special relationship as the monitor executes the runner binary to perform tests and performs all necessary hardware preparation before execution. The binaries communicate with each other via IPC.

### Hive CLI
The Hive CLI allows probe-rs developers and GitHub runners to run tests on Hive testracks. It is not only a simple http client which issues requests to the monitor on the testrack but also contains more complex functionality as it builds the runner binary using the local probe-rs testcandidate and its tests provided by the developer.

A handy overview over all crates in the hive-software workspace is shown in the image below:
![Software overview](https://raw.githubusercontent.com/probe-rs/hive-software/master/assets/software_overview.jpg)

## Test principle
To understand how the software works it is important to understand how a Hive test is actually performed:
![Test principle](./assets/test_principle.jpg)
