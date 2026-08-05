# Agenda Go！

> A CLI made by golang

## Prerequisites

Installation and simple application of cobra

For more details, refer to the [blog](https://blog.csdn.net/Yezo13/article/details/83243202)

## Installation and Running

```shell
$ go get github.com/Zophyr/AgendaGo
```

## Program Design

The "AgendaGo" for this assignment is a variant of the "Agenda" meeting management system from our junior training. Therefore, we will emulate the program design used in the "Agenda" during the junior training.

### Architecture Design

#### Three-Layer Architecture

During the junior training, a three-layer structure design was adopted. Therefore, we will implement AgendaGo following this design approach.

##### Presentation Layer `cmd`

- Responsible for user interaction operations, such as command execution and performing specific commands.
- Responsible for receiving user input. It receives the instructions, parameters, and related data from user input, and transmits the data to the business logic layer.
- Responsible for outputting information. Outputs program execution status and interactive statements.

##### Business Logic Layer `service`

- Executes business logic, calling relevant APIs provided by the `entity` layer for operations.
- Judges the legality of data and commands transmitted by the presentation layer.

##### Entity Layer `entity`

- Exposes related data operation interfaces.
- Directly operates on data.
- File reading and storage.

### Command Design

#### POSIX/GNU-Style Parameter Processing

```shell
Available Commands:
  add           Add participators to a meeting
  clearMeeting  Clear all the meeting
  createMeeting Create a meeting
  delete        Delete the meeting
  delete        Delete a participator from meeting
  deleteUser    Delete one account of Agenda and log out
  help          Help about any command
  login         User login
  logout        User logout
  queryMeeting  Query the meeting by its title
  queryUser     Show all registered users
  quitMeeting   Help the current user to quit the correctsponding meeting by its title
  register      Used to register account
```

[Detailed Introduction to AgendaGo Commands](https://github.com/Zophyr/AgendaGo/blob/master/cmd-design.md)
