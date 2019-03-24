## Setup

Install Docker. See the install instructions in the [Docker documentation](https://docs.docker.com/docker-for-mac/install/).  

## Run

From the root of the Swift SDK
```
docker pull swift:4.2
docker run -i -t -v $(pwd):/root/swift-sdk swiftdocker/swift:4.2 /bin/bash
cd ~/swift-sdk
swift package resolve && swift package clean
swift build
```

### To run all tests:
```
swift test
```

### To run all tests for a service
```
swift test --filter AssistantV1Tests.AssistantTests
```

### To run just one test
```
swift test --filter AssistantV1Tests.AssistantTests/testMessageInvalidWorkspaceID
```