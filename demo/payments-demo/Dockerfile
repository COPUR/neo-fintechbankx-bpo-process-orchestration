# Local demo image only (demo/up.sh builds it as bpo-payments-demo:local; it is never pushed).
FROM eclipse-temurin:26-jre
WORKDIR /app
COPY build/libs/payments-demo.jar /app/payments-demo.jar
USER 10001:10001
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-Djava.io.tmpdir=/tmp", "-jar", "/app/payments-demo.jar"]
