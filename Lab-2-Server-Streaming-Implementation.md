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

message GreetManyTimesRequest {
    Greeting greeting = 1;
}

message GreetManyTimesResponse {
    string result = 1;
}

service GreetService {
    // Server streaming
    rpc GreetManyTimes (GreetManyTimesRequest) returns (stream GreetManyTimesResponse) {};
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
    public void greetManyTimes(GreetManyTimesRequest request, StreamObserver<GreetManyTimesResponse> responseObserver) {
        String firstName = request.getGreeting().getFirstName();

        try {
            for (int i = 0; i < 10; i++) {
                String result = "Hi " + firstName + ", greet back " + i + " times";
                GreetManyTimesResponse response = GreetManyTimesResponse.newBuilder()
                        .setResult(result)
                        .build();

                responseObserver.onNext(response);
                Thread.sleep(2000L);
            }
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            responseObserver.onCompleted();
        }
    }
}
```

## Step 3: `GreetingServer`
* stop the previous the run and rerun the server by clicking the play button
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

        doServerStreamingCall(channel);

        System.out.println("Shutting down channel");
        channel.shutdown();
    }

    private void doServerStreamingCall(ManagedChannel channel) {
        // TODO
        GreetServiceGrpc.GreetServiceBlockingStub greetClient = GreetServiceGrpc.newBlockingStub(channel);

        // Server Streaming
        // TODO: we prepare the request
        Greeting greeting = Greeting.newBuilder()
                .setFirstName("Timo")
                .setLastName("Wang")
                .build();

        GreetManyTimesRequest greetManyTimesRequest = GreetManyTimesRequest.newBuilder()
                .setGreeting(greeting)
                .build();

        // TODO: we stream the responses (in a blocking manner)
        greetClient.greetManyTimes(greetManyTimesRequest).forEachRemaining(greetManyTimesResponse -> {
            System.out.println("greetManyTimesResponse result : " + greetManyTimesResponse.getResult());
        });
    }
}
```

* run the client by clicking the play button
![截圖 2019-11-20 下午8 09 16](https://user-images.githubusercontent.com/5511042/69237908-a99e0f80-0bd1-11ea-8c14-71be7493a6fa.png)