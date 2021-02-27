# Introduction
Welcome to MvcJsonMockAPI!

MvcJsonMockAPI permit you create a rest-API test in Spring Boot using Json to defined it. This permits us to split the end-point definition from our test logic and write our test faster. 

# Getting started
Below you can see an example:

```java
@MvcJsonMockApi(jsonPath = "controller-test.json")
class ControllerTest {

    private MvcJsonMock mvcJsonMock;

    @BeforeEach
    void setUp() {
        Controller controller = new Controller();
        this.mvcJsonMock = MvcJsonMockBuilder.standaloneSetup(controller).build();
    }

    @TestEndPoint(name = "elements-not-found-empty-body")
    void getElements_ElementsNotFound_EmptyBody() throws ApiException {
        this.mvcJsonMock.callEndPoint();
    }
}
```

The previous code will be our test class where we defined a test case. This test defines the following elements:

- **@MvcJsonMockApi** 

The annotation _@MvcJsonMockApi_ defines the property jsonPath, this property receives the end-point definition location. We'll see how to define it.

- **MvcJsonMock**

_MvcJsonMock_ defined the logic behind the scene. The first step is to create it in our beforeEach method using _MvcJsonMockBuilder_ this builder receive the controller as a parameter. Once we have our _MvcJsonMock_ initialize use it is as simple as calling the method _callEndPoint()_ in our test case.

- **@TestEndPoint**

We can have multiple end-points define in our definition. Each of these end-points receives a unique name. With the annotation _@TestEndPoint_ we can select the test end-point for a particular test case.

## End-point definition file

Our end-point will be defined in JSON format. Below we can see an example:

```json
[
  {
    "name": "elements-not-found-empty-body",
    "request": {
      "method": "GET",
      "path": "/elements",
      "queryParameters": [
        {
          "name": "show-expired",
          "value": "false"
        }
      ]
    },
    "response": {
      "status": 200,
      "body": ""
    }
  }
]
```

This JSON is composed of the following elements:

- **name [Mandatory]**

To identify it in our test case.

- **request [Mandatory]**

The request is defined:

  - method [Mandatory]

The method supported are GET, POST, PUT, DELETE, PATCH.

  - path [Mandatory]

Define the end-point path.

  - queryParameters [Optional]

Define the end-point query parameters using the format name - value. This property is optional.

  - body [Optional]

Define the end-point body. Currently, the library only supports content in JSON format. More formats are coming soon.

- **response [Mandatory]**

This section defines the expected response from our end-point.

  - status [Mandatory]

Expected status.

  - body [Optional]

If we don't define a body the expected body response will be empty.


## How to mock our service

A normal case when we are testing our end-points using unit testing is to mock our services. Below you can see an example of this:

```java
@MvcJsonMockApi(jsonPath = "controller-test.json")
class ControllerTest {

    private ServiceMock serviceMock;
    private MvcJsonMock mvcJsonMock;

    @BeforeEach
    void setUp() {
        this.serviceMock = mock(ServiceMock.class);
        Controller controller = new Controller(this.serviceMock);
        this.mvcJsonMock = MvcJsonMockBuilder.standaloneSetup(controller).build();
    }

    @TestEndPoint(name = "elements-not-found-empty-body")
    void getElements_ElementsNotFound_EmptyBody() throws ApiException {

        when(this.serviceMock.getElements()).thenReturn(Collections.emptySet());

        this.mvcJsonMock.callEndPoint();

        verify(this.serviceMock, times(1)).getElements();
    }
}
```