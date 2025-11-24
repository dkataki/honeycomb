##Add to your AMI or docker image:
##Download JVM agent:

curl -L -o opentelemetry-javaagent.jar \
https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/latest/download/opentelemetry-javaagent.jar

#Start Java app with agent:

java -javaagent:/otel/opentelemetry-javaagent.jar \
     -Dotel.exporter.otlp.endpoint=http://otel-agent:4317 \
     -Dotel.resource.attributes=service.name=myapp \
     -jar myapp.jar

#You put this into your startup script in the AMI
