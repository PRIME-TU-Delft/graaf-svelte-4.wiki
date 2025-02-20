## **DEPRECATED**
**will change after migrating to svelte 5**

The state of the application is managed by several objects. Some of which are client- and some serverside. We will cover each variation, how they interact with eachother, and what methods they implement. First we will look at a birdseye view of the application.

In short, `Program` coordinators can create and assign `Courses` to their Program. They can invite `Users` to contribute to those courses. Those contributors in turn can create and edit `Graphs`. A Graph consits of:

- `Domains` Overaching themes within a Course
- `Subjects` Individual topics within a Domain
- `Relations` Links between Domains and Subjects that define the flow of the Graph
- `Lectures` The Lectures of a Course, each covering one or more subjects

Course contributors can also create `Links`, that can be embedded in services like Brightspace to allow students access to the graph.

Users, Programs, Courses, Graphs, Links, Domains, Subjects, Relations, and Lectures are the central entities around which the entire application revolves.

> **Note** — Relations are a strictly clientside entity. They are created and maintained from the parents and children of Domains and Subjects, by their relevant Controllers. There are no "Relation" entities in the database.

## Clientside

### Controllers
Each entity has a clientside `Controller` that  represents their state, and implements several methods. These methods include, but are definitely not limited by, creation, deletion, saving, and validation. Because the state of these controllers can diverge from the server, **it is the developers responsibility to implement frequent save events after relevant UI interactions** _(eg. changing a Domain name)_. At no point will these controllers automatically save themselves.

> **Important** — All API calls should be contained to these Controller objects, to ensure their state remains synchronised with the server

### SVG Controllers
The visualisation of the Graphs is done using [D3.js](https://d3js.org), a well known data visualisation library in Javascript. In order to define their behaviour, Graphs, Domains, Subjects, Relations, and Lectures each have their own dedicated `SVGController`. A reference to their respective entity Controller lives inside these SVGControllers. 

## API
All server interactions happen through the API. This includes the creation, deletion, editing, and requesting of entities. As only POJO's _(Plain Old Javascript Objects)_ can be attached to API requests, DTO's _(Data Transfer Objects)_ need to be defined for each relevant entity. When an API call is made by an entity Controller, that controller "reduces" itself to a DTO, which can be attached to the request. When the server has to respond with entity data, it uses a similar proces to reduce itself to a DTO. When recieved by the client, it can "revive" itself back into a Controller.

Some Controllers are revived to be "lazy", this means any references they might have to other Controllers are unavailable _(eg. All Users, Graphs and Links associated to a Course)_. They can be "unlazified", which will call the API to get the remaining data. This is done so higher level entities like Programs, Courses, and Graphs don't always have to revive all of their related Controllers, reducing overhead.

> **Warning** — When entities get revived and/or unlazified seperately from one another, their state **will not match**! It is recommended to **never** have two concurrent, non-lazy entities in the same environment.

### Endpoints
The API has the following endpoints:

- api/course
  - **PUT** — update Course  
    @param `SerializedCourse`
  - **GET** — request all Courses  
    @returns `SerializedCourse[]`
  - api/course/[id]
    - **DELETE** — delete Course
    - api/course/[id]/graph
      - **GET** — request all Graphs related to this course  
        @returns `SerializedGraph[]`
- api/graph
  - **PUT** — update Graph  
    @param `SerializedGraph`  
  - api/graph/[id]
    - **DELETE** — delete Graph  
    - api/graph/[id]/domain
      - **POST** — create Domain in graph  
        @returns `SerializedDomain`
      - **GET** — request all Domains related to this Graph  
        @returns `SerializedDomain[]`
    - api/graph/[id]/subject
      - **POST** — create Subject in graph  
        @returns `SerializedSubject`
      - **GET** — request all Subjects related to this Graph  
        @returns `SerializedSubject[]`
    - api/graph/[id]/lecture
      - **POST** — create Lecture in graph  
        @returns `SerializedLecture`
      - **GET** — request all Lectures related to this Graph  
        @returns `SerializedLecture[]`  
- api/domain
  - **PUT** — update Domain  
    @param `SerializedDomain`  
  - api/domain/[id]
    - **DELETE** — delete Domain
- api/subject
  - **PUT** — update Subject  
    @param `SerializedSubject`  
  - api/subject/[id]
    - **DELETE** — delete Subject
- api/lecture
  - **PUT** — update Lecture  
    @param `SerializedLecture`  
  - api/lecture/[id]
    - **DELETE** — delete Lecture

## Serverside
The server interacts with the database upon requests through the API. When such a request is recieved, `Helper` objects are used to invoke the ORM. We use these Helper objects so that, in the event a different ORM is chosen in the future, it should be a drop in solution. Currently we use [Prisma](www.prisma.io) for our our ORM.

> **Important** — Thus, all ORM related code should be contained to these Helper objects

Any return values or errors cascade down back from the Helper objects, to the API, to the clientside Controllers.