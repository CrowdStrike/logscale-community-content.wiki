The Event Forwarding Playground is a self-contained docker environment made available for the purposes of learning how to setup Event Forwarding in LogScale, analysing and testing the format of formatted events in the Kafka Topic and an environment to test Kafka Subscribers to collect the events from the topic.

The following 2 diagrams provide details on what the Playground is and how to use it.


### Containers and their their interactions
<img width="450" alt="EVENT FORWARDING SETUP - OVERVIEW" src="https://user-images.githubusercontent.com/92693754/224853624-c29f2410-4f49-4c1b-af10-8d7aa96e66ec.png">

Once the Playground is up there will be 3 containers running the latest stable releases of LogScale and Kafka from the Humio docker repository and a version of Kafka Connect. These instances are not configured to persist configurations and therefore you may find that between restarts you lose configuration settings.

Using docker-compose the containers communicate over a shared network and are available via port mapping from localhost of the host environment or if allowed directly from external systems.


### Detailed interaction and flow through the environment
<img width="450" alt="EVENT FORWARDING SETUP - DETAILED" src="https://user-images.githubusercontent.com/92693754/224853548-f5e28a1c-4dca-469b-a663-a1e293cefc96.png">

The playground follows the following workflow when running and configured for Event Forwarding as per steps detailed below:

1. Test events are POSTed to the LogScale raw ingest API using the configured ingest token
2. The associated parser is invoked to extract KV fields
3. An Event Forwarding rule send Events where the query "type=forward" matches to the Event Forwarder
4. The Event Forwarder places the Event on the configured Kafka Topic
5. The contents of the Topic can be viewed via the Kafka-consumer CLI from within the Kafka container
6. Kafka Connect is monitoring the Topic for new Events. On arrival Kafka Connect picks up the Event and applied a default JSON formatter
7. Kafka Connect sends the Event back to LogScale to a different repository using the HEC end-point and associated ingest token.

**Note: The playground includes the LogScale and Splunk Kafka Connect plugins. Other plugins can be added for testing by copying them to the data directory and referencing them in the Kafka Connect configuration** 


# Setup up the Playground
1. Clone the LogScale Community Content repository

   `git clone https://github.com/CrowdStrike/logscale-community-content.git`

2. Change to the EventForwarding-Playground directory

   `cd logscale-community-content/Config-Samples/EventForwarding-Playground`

3. Rename the desired docker-compose file based on which Kafka Connect plugin you want to play with

   `mv docker-compose-splunk.yml docker-compose.yml`

4. Start the playground

   `docker-compose up`

# Details instructions for setting up Event Forwarding
Once the environment is running access the LogScale management UI on port 8080. It should be accessible from localhost as well as the hosts remote address - http://localhost:8080

1. You will need to provide a valid Self-Hosted License file when prompted. A Trial license can be obtained from here - https://www.crowdstrike.com/products/observability/falcon-logscale/. For Enterprise customers with active Subscriptions please reach out to your Account Manager.

2. Create a new Repository called "Repo1"

3. Create an Ingest Token called "Repo1" and set the parser to "json". Take a copy of the Ingest Token you will need it later when referenced as [REPO1 INGEST TOKEN]

4. Send 2 test Events and confirm that they appear in Repo1. 

    `curl http://[LOGSCALE URL]:8080/api/v1/ingest/raw \
    &nbsp;&nbsp;&nbsp;-X POST \
    &nbsp;&nbsp;&nbsp;-H "Authorization: Bearer [REPO1 INGEST TOKEN]" \
    &nbsp;&nbsp;&nbsp;-d '{"level":"INFO","type":"forward","message":"Forward this on to the Kafka Queue"}'`

    `curl http://[LOGSCALE URL]:8080/api/v1/ingest/raw \
    &nbsp;&nbsp;&nbsp;-X POST \
    &nbsp;&nbsp;&nbsp;-H "Authorization: Bearer [REPO1 INGEST TOKEN]" \
    &nbsp;&nbsp;&nbsp;-d '{"level":"INFO","type":"ignore","message":"Do not forward this on"}'`

4. Create a new Event Forwarder

   `My Organisation | Event Forwarder | New Event Forwarder`

   Specify the following settings:

         Name: NewEventForwarder

         Topic: forwardedEvents

         Properties:
            * bootstrap.servers=broker:29092
            * batch.size=100

5. Create a Forwarding rule that forwards everything with "type=forward" to the new Event Forwarder
   
   `Repo1 | Settings | Event Forwarding | Add Forwarding Rule`

   Specify the following settings:
  
         The results of: type=forward

         Are forwarded through: NewEventForwarder

   If available, Test the Connection

6. REPEAT STEP 4

   Once you have repeated Step 4 you should see 2 new log messages in Repo1

7. DISPLAY TOPICS

   From the host running the Playground open a shell on the Kafka docker and list out the topics

	`docker exec -it broker bash`

	`/bin/kafka-topics --bootstrap-server=localhost:9092 --list`

  You should see a Topic called "forwardedEvents"

8. DISPLAY TOPIC MESSAGES

   From the same shell connection in Step 7 issue the following command

	`/bin/kafka-console-consumer --bootstrap-server localhost:9092 --topic eventForward2 --from-beginning`

   You should see 1 Event, the one with "type=forward"

9. CREATE NEW REPO RECEIVE FORWARDED LOGS

   Create a new Repository called "Repo2"

   Create an Ingest Token called "Repo2" and set the parser to "json". Take a copy of the Ingest Token you will need it later when referenced as [REPO2 INGEST TOKEN]

10. CONFIGURE KAFKA CONNECT
 
    Update the value of [REPO2 INGEST TOKEN] in the following command and issue it on the command line of the host running the Playground

   curl -s http://localhost:8083/connectors -X POST -H "Content-Type: application/json" -d '{<br>
   &nbsp;&nbsp;&nbsp;"name": "kafka-connect-splunk",<br>
   &nbsp;&nbsp;&nbsp;"config": {<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"name": "kafka-connect-splunk",<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"connector.class": "com.splunk.kafka.connect.SplunkSinkConnector",<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"tasks.max": "3",<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"topics": "eventForward",<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"splunk.indexes": "main",<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"splunk.hec.uri": "http://humio:8080",<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"splunk.hec.ssl.validate.certs": "false",<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"splunk.hec.raw": "true",<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"splunk.hec.ack.enabled": "false",<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"splunk.hec.token": "[REPO2 INGEST TOKEN]",<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value.converter": "org.apache.kafka.connect.json.JsonConverter",<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"key.converter": "org.apache.kafka.connect.storage.StringConverter",<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"key.converter.schemas.enable": "false",<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value.converter.schemas.enable": "false"<br>
   &nbsp;&nbsp;&nbsp;}<br>
   }'<br>

11. REPEAT STEP 4

   Once you have repeated Step 4 you should see 2 new Events in Repo1 and the single Event in Repo2 that matches "type=forward".