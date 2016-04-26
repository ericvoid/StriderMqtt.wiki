There are no unit tests, but there is an integration test. It runs using the
`NumbersTest` project's executable and the Python scripts in `testutils`
directory. Obviously, a reliable MQTT broker is also required.

The `NumbersTest` is a client that publishes a sequence of numbers to a topic,
and subscribes to that same topic. It runs until all the sequence is received
back. Its result can be verified for duplication, loss of messages and loss of
ordering.

The `runprocesses.py` script spaws many `NumbersTest` processes. You can for
example issue:

    python runprocesses.py 7 2 4 100

This will:

* start the run number 7 (used as prefix for client-ids and topics);
* use QoS 2;
* spaw 4 processes;
* make all clients subscribe to the same topic;
* make each client publish 100 numbers (from 1 to 100 inclusive);
* make each client receive 400 numbers (4 processes * 100 numbers each).

Just to make things a little more fun, the script randomly kills one of those
process from time to time.

In the end, each of them will have to have all the sequence of numbers of all
the clients. The script also validates the result.