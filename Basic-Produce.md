This sample demonstrates how to produce records to the DXL streaming service.

The majority of the sample code is shown below:

### Sample Code

```python
CHANNEL_TOPIC = "my-topic"

# Create the message payload to be included in a record
message_payload = {
    "message": "Hello from OpenDXL"
}

# Create the full payload with records to produce to the channel
channel_payload = {
    "records": [
        {
            "routingData": {
                "topic": CHANNEL_TOPIC,
                "shardingKey": ""
            },
            "message": {
                "headers": {},
                # Convert the message payload from a dictionary to a
                # base64-encoded string.
                "payload": base64.b64encode(
                    json.dumps(message_payload).encode()).decode()
            }
        }
    ]
}

# Create a new channel object
with Channel(CHANNEL_URL,
             auth=ChannelAuth(CHANNEL_URL,
                              CHANNEL_USERNAME,
                              CHANNEL_PASSWORD,
                              verify_cert_bundle=VERIFY_CERTIFICATE_BUNDLE),
             verify_cert_bundle=VERIFY_CERTIFICATE_BUNDLE) as channel:
    # Produce the payload records to the channel
    channel.produce(channel_payload)
print("Succeeded.")
```

The first step is to create a payload dictionary which includes an array of
records to be sent to the channel. The `message.payload` item in each record
is flattened from a dictionary into a string and encoded using the `base64`
algorithm.

The next step is to create a `Channel` instance, which establishes a channel to
the streaming service. The channel parameters include the URL to the streaming
service, `CHANNEL_URL`, and credentials that the client uses to authenticate
itself to the service, `CHANNEL_USERNAME` and `CHANNEL_PASSWORD`.

The final step is to call the `produce()` method with the payload of records to
be produced to the channel. Assuming the records can be produced successfully,
the text "Succeeded." should appear in the console output.

### Output

If the records are successfully produced to the streaming service, the
following line should appear in the output window:

```
Succeeded.
```
