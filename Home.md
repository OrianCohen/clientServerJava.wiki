## **Welcome to the clientServerJava wiki!**

In this project we implement various algorithms that will help us solve problems.

_**TcpServer**_ 
***
[Tcp Server](https://github.com/OrianCohen/clientServerJava/blob/master/src/backend/TcpServer.java)
> The TCP Server will listen to incoming requests on port 8010.
> Once the tcp server will detects an incoming request he will get "accept" Operational Socket (סוקט תפעולי), the Tcp server will start handle the requests with the current handler -> [MainTasksIHandler](https://github.com/OrianCohen/clientServerJava/blob/master/src/backend/MainTasksIHandler.java)

**_Client_** 
***
[Client Server](https://github.com/OrianCohen/clientServerJava/blob/master/src/clientServer/Client.java)
> The client communicate with the TcpServer on port 8010, and send requests.

***

**_MainTaskHandler communicating with:_**
1. [ConnectedComponenet](https://github.com/OrianCohen/clientServerJava/blob/master/src/algorithms/ConnectedComponent.java)
2. [BFSAlgorithm](https://github.com/OrianCohen/clientServerJava/blob/master/src/algorithms/BFSAlgorithm.java)
1. [SubMarineAlgorithm](https://github.com/OrianCohen/clientServerJava/blob/master/src/algorithms/SubMarineAlgorithm.java)
***
_**ConnectedComponenet**_ 
* **Input**: Array of 2D matrix.
* **Output**: List of all connected components that have the value '1' without duplicates.
* **Example**:
Input:
[1, 0, 0]
[1, 0, 1]
[0, 0, 1]
Expected output: [[(0,0), (1,0)],[(1,2),(2,2)]]

***

_**BFSAlgorithm**_
* **Input**: Array of 2D matrix up to 50X50.
* **Output**: List of all the shortest routes from Index source to Index destination.
* **Example**:
> _Input_:
[1, 0, 0]
[1, 1, 1]
[0, 0, 1]
> Index source: (0,0)
> Index destination: (2,2)
> _Expected output_: [(0,0), (1,1),(2,2)]

***
_**SubMarineAlgorithm**_
* **Input**: Array of 2D matrix.
* **Output**: Number of all existing submarines in the matrix.
> A submarine can be two '1' vertically OR horizontally
> There can't be two of '1' diagonally, unless the role above applies
* **Example**:
> _Input:_
> [1, 0, 1, 1]
> [1, 0, 1, 1]
> [1, 0, 1, 1]
> _Expected output:_ 2
