## Step 1: proto file
* edit file

```
// file path: src/main/proto/greet/greet.proto

syntax = "proto3";

package greet;

option java_package = "com.proto.greet";
option java_multiple_files = true;

message Greeting {
    string first_name = 1;
    string last_name = 2;
}

message GreetRequest {
    Greeting greeting = 1;
}

message GreetResponse {
    string result = 1;
}

service GreetService {
    // Unary
    rpc Greet (GreetRequest) returns (GreetResponse) {};
}
```

* click `generateProto` on the right of IntelliJ

![image](https://user-images.githubusercontent.com/5511042/69237347-71e29800-0bd0-11ea-98ef-cb9a8000c4a9.png)

## Step 2: `GreetServiceImpl`
* edit file
```
// file path: src/main/java/com/github/simplestep/grpc/greeting/server/GreetServiceImpl.java

package com.github.simplestep.grpc.greeting.server;

import com.proto.greet.*;
import io.grpc.stub.StreamObserver;

// TODO: extend
public class GreetServiceImpl extends GreetServiceGrpc.GreetServiceImplBase {
    @Override
    public void greet(GreetRequest request, StreamObserver<GreetResponse> responseObserver) {
        String firstName = request.getGreeting().getFirstName();

        String result = "Hi " + firstName + ", welcome to hello grpc";
        responseObserver.onNext(GreetResponse.newBuilder().setResult(result).build());
        responseObserver.onCompleted();
    }
}
```

## Step 3: `GreetingServer`
* edit file
```
// file path: src/main/java/com/github/simplestep/grpc/greeting/server/GreetingServer.java
package com.github.simplestep.grpc.greeting.server;

import io.grpc.Server;
import io.grpc.ServerBuilder;

import java.io.File;
import java.io.IOException;

public class GreetingServer {

    public static void main(String[] args) throws IOException, InterruptedException {
        System.out.println("Hello gRPC");

        // TODO: plaintext server
        Server server = ServerBuilder.forPort(50052)
                .addService(new GreetServiceImpl())
                .build();

        server.start();

        Runtime.getRuntime().addShutdownHook(new Thread(() -> {
            System.out.println("Received Shutdown Request");
            server.shutdown();
            System.out.println("Successfully stopped the server");
        }));

        server.awaitTermination();
    }
}
```

* run the server by clicking the play button
![截圖 2019-11-20 下午8 06 09](https://user-images.githubusercontent.com/5511042/69237723-46ac7880-0bd1-11ea-9f48-7b4b6bb7dc30.png)

## Step 4: `GreetingClient`

* edit file
```
// file path: src/main/java/com/github/simplestep/grpc/greeting/client/GreetingClient.java

import com.proto.greet.*;

import io.grpc.ManagedChannel;
import io.grpc.ManagedChannelBuilder;

import io.grpc.stub.StreamObserver;

public class GreetingClient {

    public static void main(String[] args) {
        System.out.println("Hello gRPC client");

        GreetingClient main = new GreetingClient();
        main.run();
    }

    public void run() {
        ManagedChannel channel = ManagedChannelBuilder
                .forAddress("localhost", 50052)
                .usePlaintext()
                .build();

        doUnaryCall(channel);

        System.out.println("Shutting down channel");
        channel.shutdown();
    }

    private void doUnaryCall(ManagedChannel channel) {
        // TODO
        GreetServiceGrpc.GreetServiceBlockingStub greetClient = GreetServiceGrpc.newBlockingStub(channel);

        // Unary
        // TODO: created a protocol buffer greeting message
        Greeting greeting = Greeting.newBuilder()
                .setFirstName("Timo")
                .setLastName("Wang")
                .build();

        // TODO: do the same for a GreetRequest
        GreetRequest greetRequest = GreetRequest.newBuilder().setGreeting(greeting).build();

        // TODO: call the RPC and get back a GreetResponse (protocol buffers)
        GreetResponse greetResponse = greetClient.greet(greetRequest);

        System.out.println("greetResponse : " + greetResponse.getResult());
    }
}
```

* run the client by clicking the play button
![截圖 2019-11-20 下午8 09 16](https://user-images.githubusercontent.com/5511042/69237908-a99e0f80-0bd1-11ea-8c14-71be7493a6fa.png)