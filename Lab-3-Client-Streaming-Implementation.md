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

message LongGreetRequest {
    Greeting greeting = 1;
}

message LongGreetResponse {
    string result = 1;
}

service GreetService {
    // Client Streaming
    rpc LongGreet (stream LongGreetRequest) returns (LongGreetResponse) {};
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
    public StreamObserver<LongGreetRequest> longGreet(StreamObserver<LongGreetResponse> responseObserver) {
        StreamObserver<LongGreetRequest> requestObserver = new StreamObserver<LongGreetRequest>() {
            String result = "";

            @Override
            public void onNext(LongGreetRequest value) {
                result += "Hi " + value.getGreeting().getFirstName() + "! \n";
            }

            @Override
            public void onError(Throwable t) {

            }

            @Override
            public void onCompleted() {
                LongGreetResponse longGreetResponse = LongGreetResponse.newBuilder()
                        .setResult(result)
                        .build();

                responseObserver.onNext(longGreetResponse);
                responseObserver.onCompleted();
            }
        };

        return requestObserver;
    }
}
```

## Step 3: `GreetingServer`
* stop the previous run and rerun the server by clicking the play button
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

        doClientStreamingCall(channel);

        System.out.println("Shutting down channel");
        channel.shutdown();
    }

    private void doClientStreamingCall(ManagedChannel channel) {
        // TODO: create an asynchronous client
        GreetServiceGrpc.GreetServiceStub asyncClient = GreetServiceGrpc.newStub(channel);

        CountDownLatch latch = new CountDownLatch(1);

        // TODO
        StreamObserver<LongGreetRequest> requestObserver = asyncClient.longGreet(new StreamObserver<LongGreetResponse>() {
            @Override
            public void onNext(LongGreetResponse value) {
                System.out.println("received a response from server");
                System.out.println(value.getResult());
            }

            @Override
            public void onError(Throwable t) {

            }

            @Override
            public void onCompleted() {
                latch.countDown();
            }
        });

        // streaming message #1
        System.out.println("sending message #1");
        requestObserver.onNext(LongGreetRequest.newBuilder()
                .setGreeting(Greeting.newBuilder().setFirstName("Stephane").build())
                .build());

        // streaming message #2
        System.out.println("sending message #2");
        requestObserver.onNext(LongGreetRequest.newBuilder()
                .setGreeting(Greeting.newBuilder().setFirstName("John").build())
                .build());

        // streaming message #3
        System.out.println("sending message #3");
        requestObserver.onNext(LongGreetRequest.newBuilder()
                .setGreeting(Greeting.newBuilder().setFirstName("Marc").build())
                .build());

        // we tell the server that the client is done sending data
        requestObserver.onCompleted();

        try {
            latch.await(3L, TimeUnit.SECONDS);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

* run the client by clicking the play button
![截圖 2019-11-20 下午8 09 16](https://user-images.githubusercontent.com/5511042/69237908-a99e0f80-0bd1-11ea-8c14-71be7493a6fa.png)