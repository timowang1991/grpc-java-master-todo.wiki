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

message GreetEveryoneRequest {
    Greeting greeting = 1;
}

message GreetEveryoneResponse {
    string result = 1;
}

service GreetService {
    // bidi streaming
    rpc GreetEveryone (stream GreetEveryoneRequest) returns (stream GreetEveryoneResponse) {};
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
    public StreamObserver<GreetEveryoneRequest> greetEveryone(StreamObserver<GreetEveryoneResponse> responseObserver) {
        StreamObserver<GreetEveryoneRequest> requestObserver = new StreamObserver<GreetEveryoneRequest>() {
            @Override
            public void onNext(GreetEveryoneRequest value) {
                String result = "Hi " + value.getGreeting().getFirstName();
                GreetEveryoneResponse response = GreetEveryoneResponse.newBuilder()
                        .setResult(result)
                        .build();
                responseObserver.onNext(response);
            }

            @Override
            public void onError(Throwable t) {

            }

            @Override
            public void onCompleted() {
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

        doBiDiStreaming(channel);

        System.out.println("Shutting down channel");
        channel.shutdown();
    }

    private void doBiDiStreaming(ManagedChannel channel) {
        GreetServiceGrpc.GreetServiceStub asyncClient = GreetServiceGrpc.newStub(channel);

        CountDownLatch latch = new CountDownLatch(1);

        StreamObserver<GreetEveryoneRequest> requestObserver = asyncClient.greetEveryone(new StreamObserver<GreetEveryoneResponse>() {
            @Override
            public void onNext(GreetEveryoneResponse value) {
                System.out.println("Response " + value.getResult());
            }

            @Override
            public void onError(Throwable t) {

            }

            @Override
            public void onCompleted() {
                latch.countDown();
            }
        });

        Arrays.asList("Stephane", "John", "Marc", "Patricia").forEach(name -> {
            System.out.println("Sending: " + name);
            requestObserver.onNext(GreetEveryoneRequest.newBuilder()
                    .setGreeting(Greeting.newBuilder().setFirstName(name).build()).build());
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        });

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