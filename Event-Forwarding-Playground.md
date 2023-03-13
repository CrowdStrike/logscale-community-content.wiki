The Event Forwarding Playground is a self-contained docker environment made available for the purposes of learning how to setup Event Forwarding in LogScale, analysing and testing the format of formatted events in the Kafka Topic and an environment to test Kafka Subscribers to collect the events from the topic.

The following 2 diagrams provide details on what the Playground is and how to use it.


### Containers and their their interactions
<img width="450" alt="EVENT FORWARDING SETUP - OVERVIEW" src="https://user-images.githubusercontent.com/92693754/224853624-c29f2410-4f49-4c1b-af10-8d7aa96e66ec.png">

* 


### Detailed interaction and flow through the environment
<img width="450" alt="EVENT FORWARDING SETUP - DETAILED" src="https://user-images.githubusercontent.com/92693754/224853548-f5e28a1c-4dca-469b-a663-a1e293cefc96.png">




# Start up the Cluster
1. 
2. docker-compose up

# Setup Steps
1. INSTALL LICENSE FILE
2. REPO 1 + INGEST TOKEN + JSON parser
3. SEND LOGS

curl http://<LOGSCALE URL>:8080/api/v1/ingest/raw \
     -X POST \
     -H "Authorization: Bearer  <INGEST TOKEN 1>" \
     -d '{"level":"INFO","type":"forward","message":"Forward this on to the Kafka Queue"}'

curl http://<LOGSCALE URL>:8080/api/v1/ingest/raw \
     -X POST \
     -H "Authorization: Bearer <INGEST TOKEN 1>" \
     -d '{"level":"INFO","type":"ignore","message":"Do not forward this on"}'

4. EVENT FORWARDER
	bootstrap.servers=broker:29092
	batch.size=100

	TOPIC: forwardedEvents

5. CREATE FORWARDING RULE
	type = forward


6. DISPLAY TOPICS
	docker exec -it broker bash
	/bin/kafka-topics --bootstrap-server=localhost:9092 --list

7. DISPLAY TOPiC MESSAGES
	/bin/kafka-console-consumer --bootstrap-server localhost:9092 --topic eventForward2 --from-beginning

8. CREATE NEW REPO RECEIVE FORWARDED LOGS
	INGEST TOKEN: <INGEST TOKEN>

9. CONFIGURE KAFKA CONNECT
curl -s http://<LOGSCALE URL>:8083/connectors -X POST -H "Content-Type: application/json" -d '{
  "name": "kafka-connect-splunk2",
  "config": {
    "name": "kafka-connect-splunk2",
    "connector.class": "com.splunk.kafka.connect.SplunkSinkConnector",
    "tasks.max": "3",
    "topics": "eventForward2",
    "splunk.indexes": "main",
    "splunk.hec.uri": "http://humio:8080",
    "splunk.hec.ssl.validate.certs": "false",
    "splunk.hec.raw": "true",
    "splunk.hec.ack.enabled": "false",
    "splunk.hec.token": "<INGEST TOKEN 2>",
    "value.converter": "org.apache.kafka.connect.json.JsonConverter",
    "key.converter": "org.apache.kafka.connect.storage.StringConverter",
    "key.converter.schemas.enable": "false",
    "value.converter.schemas.enable": "false"
  }
}'







