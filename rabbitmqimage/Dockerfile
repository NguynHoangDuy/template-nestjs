FROM rabbitmq:3-management

# Enable plugins
RUN rabbitmq-plugins enable --offline rabbitmq_management rabbitmq_stomp

# Copy custom config and definitions
COPY rabbitmq.conf /etc/rabbitmq/rabbitmq.conf
COPY definitions.json /etc/rabbitmq/definitions.json

EXPOSE 5672 15672
