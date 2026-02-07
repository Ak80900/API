## API
API(Application Programming Interface) is simply a set of rules and protocols which allows different software applications to communicate with each other. API's allow one application to access the functionality of another application. For example a mobile app uses API to interact with server to retreive data or perform an action. Or a website might use API to interact with a payment gateway to process transactions. API can be based on different protocols and standards, but most common is web based API that used HTTP protocols(the same protocol used by world wide web) to transfer data.

## RestAPI VS FastAPI
**REST API** (Representational State Transfer API) and FastAPI are both web frameworks for building APIs (Application Programming Interfaces) in Python, but they have some key differences:

**Speed:** FastAPI is designed to be fast, and it’s built on top of the asynchronous features of Python. This makes it well-suited for building high-performance APIs. On the other hand, REST API is based on the synchronous request-response model, which is less performant compared to FastAPI.

**Syntax:** FastAPI uses modern Python features such as type hints and async/await, which make the code more readable and maintainable. REST API does not have any specific syntax, it’s more of an architectural style.

**Built-in features:** FastAPI comes with a lot of built-in features like automatic docs, validation, and serialization, which can help speed up development. REST API does not have built-in features like these.

**Popularity:** Django Rest Framework (DRF) is very popular and widely used to build REST APIs’ in python, whereas FastAPI is relatively new, but gaining popularity because of its performance and modern syntax.

**Scalability:** FastAPI is built on top of Starlette, which is a lightweight web framework that can handle a large number of concurrent connections, which makes it more scalable than REST API.


## Asynchronous Programming Example
Let’s take a classical example, a chess exhibition where one of the best chess players competes against a lot of people. And if there are 24 games with 24 people to play with and the chess master plays with all of them synchronically, it’ll take at least 12 hours (taking into account that the average game takes 30 moves, the chess master thinks for 5 seconds to come up with a move and the opponent — for approximately 55 seconds). But using the asynchronous mode gives chess master the opportunity to make a move and leave the opponent thinking while going to the next one and making a move there. This way a move on all 24 games can be done in 2 minutes and all of them can be won in just one hour.

So, this is what’s meant when people talk about asynchronous being really fast. It’s this kind of fast. The chess master doesn’t play chess faster, the time is just more optimized and it’s not get wasted on waiting around. This is how it works.

In this analogy, the chess master will be our CPU and the idea is that we wanna make sure that the CPU doesn’t wait or waits the least amount of time possible. It’s about always finding something to do.

A practical definition of Async is that it’s a style of concurrent programming in which tasks release the CPU during waiting periods, so that other tasks can use it. In Python, there are several ways to achieve concurrency, based on our requirement, code flow, data manipulation, architecture design and use cases we can select any of these methods.