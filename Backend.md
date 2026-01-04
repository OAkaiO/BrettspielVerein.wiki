# Overview
The back end is running on PHP and it's used in a mostly "pure" way. We don't have any enhanced HTML pages. Instead, the back end only reacts to requests, and then produces data as requested, or stores new information.

# Architecture
## Front controller
The backend follows the front controller pattern. This means, there is a single point of entry to the back end, `index.php`. In addition, there is a `.htaccess` file, which contains rules to forward all requests to the back end to that page. `index.php` then takes care of wrapping the incoming data into a `Request` object and forwards it to the correct controller, according to the request URL.

## Controllers
All `Controller`s extend from the class `RequestHandler`, which implements a visitor pattern with the `Request`: Handling a request will defer to the request what exact method to call on the handler, i.e. a `GetRequest` will call `handleGet` on the Controller, a `PostRequest` will call `handlePost`. This allows polymorphic distinction of what to do with a request.

## Parsers
`Controllers` themselves shouldn't do much. They only forward the request accordingly to the corresponding `Service`, after first having the the request parsed; this is done by a `Parser`. They expect a PHP object, and they verify that the contained fields match the specification. If they do, they return a `DTO`, which contains all data. If they don't, the `DTO` is returned with the contained errors, so that they can be reported.

## Service
A `Service` is a very generic term, but the business logic happens here. They expect `DTO`s and should be able to do all their processing based on them. The end result of calling a method in the `Service` should be, that there is a response code is set, and in case of errors, a corresponding error header is sent back as well.

# Errors
All errors lead to a `X-Error-Status` header that contains a short error description. It should not be overridden, meaning there can be multiple; multiple would usually only happen in case of missing data in a request, as normally, a work step only has one cause. In addition to that, different errors also produce different HTTP Response codes.

## 400
The request is not valid in some way, for example that the request body is not valid JSON, or not all required data is available.

## 404
This error comes up, if the front controller doesn't know the requested URL.

## 405
A `Controller` can return this value in case of it not being able to handle the given HTTP Method, i.e. a GET request when it's only supposed to be called with a POST.

## 500
A fallback code that indicates an error that is outside of user control. Would come up if calling another service on the back end, e.g. the DB, fails.

# Logging
Logging is done with [Monolog](https://github.com/Seldaek/monolog). Loggers are obtained by using the `LoggerFactory`, which supports a testing mode, which will make the logger log to memory. Otherwise, it will use the file specified in the .env file. If the file path is absolute, the absolute path is used, otherwise it will use the path relative to the .env file.

The log level can be specified in the .env file, and supports the levels of Monolog:
* `Debug`
* `Info`
* `Notice`
* `Warning`
* `Error`
* `Critical`
* `Alert`
* `Emergency`

In addition, `Off` can be specified, in that case the loggers will use a NoopHandler and not do anything.

At least handled exceptions should be logged.