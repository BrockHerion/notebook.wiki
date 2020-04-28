## Overview

Golang, or Go, is an open source programming language developed by Google.

A simple Hello, World application looks as follows:

```go
package main
import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```

On Go's official webpage, it says that go programs are organized into _packages_

> A package is a collection of source files in the same directory that are compiled together. Functions, types, variables, and constants defined in one source file are visible to all other source files within the same package.

A collection of packages is known as a _module_

> A module is a collection of related Go packages that are released together.

Our application needs to be built in a module. When a module is built, it is built as a binary, or a .exe on Windows machines.

## Learning the language

Go's strength lies in it's ability to process requests quickly and efficiently. Hence, I decided to create a RESTful API to manage spending and planning for upcoming bills and expenses. 
