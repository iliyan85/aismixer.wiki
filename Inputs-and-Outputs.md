# Inputs and Outputs

aismixer receives AIS NMEA 0183 streams and forwards processed data to
configured outputs.

## Current scope

- UDP inputs
- Secure UDP inputs
- Forwarding to configured outputs

TODO: Document verified transport options, connection behavior, and output
types.

## Data flow

```text
Inputs -> AIS NMEA processing -> Outputs
```

This diagram is conceptual and does not define processing order.

## Related pages

- [[Configuration]]
- [[Secure UDP and nmea-sproxy|Secure-UDP-and-nmea-sproxy]]
- [[Home]]
