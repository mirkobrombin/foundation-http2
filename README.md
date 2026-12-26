# HTTP/2

An HTTP/2 client and server for Foundation. One connection carries any number
of requests at the same time, bodies flow in both directions at once, and
nobody has to hold them in memory.

- `Open` makes a client from the settings of `fetch`. Any number of tasks can
  use its `Handle` through clones. All requests to a server share a connection.
- `Send` waits for the whole answer and takes at most as many bytes as the
  request allows.
- `Flow` gives the answer piece by piece. When the body of the request comes in
  `Pieces` too, both sides can speak in turn. Dropping it tells the server to
  stop.
- `Listen` starts a server, with TLS or without. Its `Calls` give the requests
  of all clients, each with the `Parts` of its body.
- `Answer` sends what comes back: `Send` all at once, or `Head`, `Data` and
  `End`. `EndWith` adds headers after the body, as gRPC needs them. Tasks that
  answer together each take a `Clone`.
- `Gather` collects a whole body up to a limit.
- `Close` lets both a client and a server finish what they have.

The other side is only told to go on when its data is taken, so a slow reader
slows the sender down and not the other requests. `Data` ends when there is
room for more.

A request that the server has not touched is sent again on its own. One that
was lost with its connection is only sent again when doing it twice is the same
as doing it once, as with `GET` and `PUT`. A body in pieces is never sent twice.

When the other side has been silent for the time of `Patience` while requests
are open, it is asked for a sign of life, and given up if there is none.

A server bounds what each client can ask of it: open requests, also those that
the client has given up while a task still works on them, the size of headers,
and frames that cost nothing to send, such as pings.

Without TLS, both sides must know that they speak HTTP/2, for it does not start
as HTTP/1.1 here. With TLS, clients that do not offer `h2` are turned away. It
does not send answers that nobody has asked for, follow links, open tunnels or
use proxies.

## Use

```text
dependency crew ^0.1.2 registry foundation
dependency fetch ^0.1.2 registry foundation
dependency http2 ^0.1.0 registry foundation
dependency octets ^0.1.5 registry foundation
```

A client, and a server that says hello to everybody:

```foundation
import crew
import fetch
import http2
import octets

task ask($handle http2.Handle) void {
    const asking = handle.Send(fetch.Get("https://example.com/"))
    const asked = $asking.wait()
    match asked {
        Ok(response): {
            if response.IsFine() {
                print("done")
            }
        }
        Err(reason): print(http2.Reason(reason))
    }
}

task greet($call http2.Call) void {
    const http2.Call {
        Method Path Host Headers Parts Reading Answer
    } = call
    const sending = Answer.Send(
        200,
        fetch.NewHeaders(),
        octets.FromText("hello " + Path)
    )
    const sent = $sending.wait()
    sent else reason {
        print(http2.Reason(reason))
        return
    }
}

task serve() void {
    const listened = http2.Listen(http2.At("0.0.0.0", 8080))
    const server = listened else reason {
        print(http2.Reason(reason))
        return
    }
    const http2.Server { Port Calls Running } = server
    const keeper = crew.Keep()
    const tasks = keeper.Tasks.clone()
    while true {
        const received = Calls.receive()
        const call = received else {
            break
        }
        const sent = tasks.send(spawn greet($call))
        sent else {
            break
        }
    }
}
```

The server passes all 147 checks of h2spec 2.6.0 in its strict mode, with TLS
and without. The client was tried against the servers of Go and nghttp2, the
server with curl, nghttp and h2load.

## License

MIT OR Apache-2.0.
