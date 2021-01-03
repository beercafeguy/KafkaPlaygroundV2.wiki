This wiki describes the commonly used kafka console commands.


##### Consume from a topic

kafka-console-consumer.bat --bootstrap-server localhost:9092 --from-beginning --group app_grp_1 --topic first_kafka_topic


##### Create a topic with 3 partitions 
kafka-topics.bat --bootstrap-server localhost:9092 --topic second_kafka_topic --replication-factor 1 --partitions 3 --create
kafka-topics.bat --bootstrap-server localhost:9092 --list
kafka-topics.bat --bootstrap-server localhost:9092 --topic second_kafka_topic --describe 


kafka-console-consumer.bat --bootstrap-server localhost:9092 --from-beginning --group app_grp_1 --topic second_kafka_topic 