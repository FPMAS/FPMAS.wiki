# Output

FPMAS defines several ways to easily output models data, even in a distributed
way. It is notably possible to output data in JSON or CSV format.

In order to do so, FPMAS relies on features defined in the [`fpmas::io`
namespace]().

- [Watcher](#watcher)
- [Output Streams](#output-streams)
  - [Cout](#cout)
  - [StringOutput](#stringoutput)
  - [FileOutput](#fileoutput)
  - [DistributedFileOutput](#distributedfileoutput)
- [Dynamic Data Output](#dynamic-data-output)

# Watcher

A basic concept used in FPMAS output is the
[`Watcher`](https://fpmas.github.io/FPMAS/namespacefpmas_1_1api_1_1io.html#a6a28e70ce859db06fc25482a97bee9f0).
The purpose of a `Watcher` is to dynamically fetch the value of a piece of data
of type `T` in order to serialize it. A `Watcher` is actually just an alias for
a standard [C++
function](https://en.cppreference.com/w/cpp/utility/functional/function) that
returns objects of type `T` when called without argument.

#### Example

For example, let's consider an `int data` instance. The most common way to
initialize a `Watcher` is using [lambda
expressions](https://en.cppreference.com/w/cpp/language/lambda):
```cpp
int data;

fpmas::api::io::Watcher<int> watcher([&data] () {return data;});
```

Notice the importance of the `&` in the captured `&data` parameter, which means
that `data` is captured by **reference**.

Defined this way, the `watcher` will return current value of data when its
called.

The following example demonstrates how the `Watcher` "follows" data
modifications without the need of being redefined:
```cpp
#include "fpmas.h"

FPMAS_DEFAULT_JSON_SET_UP();

int main(int argc, char** argv) {
	fpmas::init(argc, argv);
	{
		// Observed data
		int data = 2;

		// Watcher definition
		fpmas::api::io::Watcher<int> watcher([&data] () {return data;});

		std::cout << "Current data value: " << watcher() << std::endl;

		// Modifies the original data
		data = 10;

		std::cout << "Current data value: " << watcher() << std::endl;
	}
	fpmas::finalize();
}
```
Output:
```
Current data value: 2
Current data value: 10
```

# Output Streams

An other important concept of FPMAS outputs are
[`OutputStream`](https://fpmas.github.io/FPMAS/structfpmas_1_1api_1_1io_1_1OutputStream.html)
implementations, that are convenient wrappers around standard [C++ output
streams](https://en.cppreference.com/w/cpp/io).

## Cout

A simple output stream to send data to `std::cout`.

```cpp
#include "fpmas.h"

FPMAS_DEFAULT_JSON_SET_UP()

int main(int argc, char** argv) {
	fpmas::init(argc, argv);
	{
		std::string str = "Hello World";

		fpmas::io::Cout out;
		out << str << std::endl << str << std::endl;
	}
	fpmas::finalize();
}
```
Output:
```
Hello World
Hello World
```

## StringOutput

A simple output stream to send data to an `std::string`.

```cpp
#include "fpmas.h"

FPMAS_DEFAULT_JSON_SET_UP()

int main(int argc, char** argv) {
	fpmas::init(argc, argv);
	{
		std::string str = "Hello World";

		fpmas::io::StringOutput out;
		out << str << std::endl << str << std::endl;

		std::cout << out.str();
	}
	fpmas::finalize();
}
```
Output:
```
Hello World
Hello World
```

## FileOutput

The `FileOutput` opens a static file and closes it when the instance is
destroyed. An
[`std::ios::openmode`](https://en.cppreference.com/w/cpp/io/ios_base/openmode)
can also be specified to control the opening behavior. The following modes are
notably useful:
- `std::ios::out` (default): destroys the file content before opening
- `std::ios::app`: appends content at the end of the file (or create a new one
  if it does not exist)


```cpp
#include "fpmas.h"

FPMAS_DEFAULT_JSON_SET_UP()

int main(int argc, char** argv) {
	fpmas::init(argc, argv);
	{
		std::string str = "Hello World";

		// Opens the file in `out` mode (overrides previous content)
		fpmas::io::FileOutput out("file.txt");
		out << str << std::endl;

		// Closes `file.txt` and reopens it in `app` mode, so that the previous
		// content is not overriden
		out = {"file.txt", std::ios::app};
		out << "hey" << std::endl;
	}
	fpmas::finalize();
}
```
Output:
```
$ cat file.txt
Hello World
hey
```

## DynamicFileOutput

The `DynamicFileOutput` is actually the real purpose of the `OutputStream`
wrapper (otherwise, the standard `std::ostream` would have done the job). It's
purpose it to open a file depending on (1) the current process rank and (2) the
current time step.

The `DynamicFileOutput` constructor is defined as follows:
```cpp
DynamicFileOutput(
    std::string fileformat,
    fpmas::communication::MpiCommunicator& comm,
    fpmas::runtime::Runtime& runtime,
    std::ios::openmode mode = std::ios::out)`
```
`fileformat` is a regular string that can contains the special sequences `%r`
and `%t`: `%r` is replaced by the current process rank, and `%t` is replaced by
the current runtime date, **when the output is performed**, not at construction
time.
In consequence, a new file is opened each time an output is performed on the
`DynamicFileOutput`.

```cpp
#include "fpmas.h"

FPMAS_DEFAULT_JSON_SET_UP()

int main(int argc, char** argv) {
	fpmas::init(argc, argv);
	{
		std::string str = "Hello World";

		fpmas::scheduler::Scheduler scheduler;
		fpmas::runtime::Runtime runtime(scheduler);

		fpmas::io::DynamicFileOutput out(
				"file.%r.%t.txt",
				fpmas::communication::WORLD,
				runtime
				);

		// Writes data to "file.[rank].0.txt"
		runtime.setCurrentDate(0);
		out << str << std::endl;

		// Writes data to "file.[rank].12.txt"
		runtime.setCurrentDate(12);
		out << str << std::endl;
	}
	fpmas::finalize();
}
```

In this example, the same `DynamicFileOutput` instance is built on all
processes. However, when executed on 2 processes, 4 independent files will
actually be created: `file.0.0.txt` on process 0 and `file.1.0.txt` on process
1, and then `file.0.12.txt` and `file.1.12.txt`.

Output:
```
$ cat file.0.0.txt
Hello World
$ cat file.1.0.txt
Hello World
$ cat file.0.12.txt
Hello World
$ cat file.1.12.txt
Hello World
```

As demonstrated in the next examples, this mechanism can efficiently be used to
generate complex output while abstracting many distribution specific issues.

#### :memo: Note

Due to the `DynamicFileOutput` requirements, a file is reopened each time
`DynamicFileOutput::get()` or `operator<<` is called. This might produce
unexpected content loss when the open mode is `out`.
However, the file stays opened during each `<<` call chain.

For example, in `out` openmode:
```
dynamic_file_output << "Hello " << "World";
```
will print "Hello World" to the file. However:
```
dynamic_file_output << "Hello ";
dynamic_file_output << "World";
```
will only print "World" to the file, since the content is destroyed by the
content `<<` call.


# Dynamic Data Output

The [`fpmas::api::io::Output`]() interface is used to link a `Watcher`, used as
a data source, to an `OutputStream`, used as a data sink. Different
serialization techniques might be used to convert the raw data source to a
format that can be written to the output.

A predefined
[`Job`](https://fpmas.github.io/FPMAS/classfpmas_1_1scheduler_1_1Job.html)
can be scheduled to automatize model outputs. The `dump()` method can also be
used to manually perform data output.

Those concepts are presented in the following example with a generic and simple
output based on the C++ `<<` operator, the [`FormattedOutput`]().

See the [[Json Output]] and [[Csv Output]] tutorials for the corresponding
serialization techniques, that are likely to be more useful.

```cpp
#include "fpmas.h"

FPMAS_DEFAULT_JSON_SET_UP();

int main(int argc, char** argv) {
	fpmas::init(argc, argv);
	{
		// Example data
		std::size_t index = 0;
		std::vector<std::string> data {"Hey", "Ho"};

		// OutputStream
		fpmas::io::Cout output_stream;

		// Scheduler + runtime
		fpmas::scheduler::Scheduler scheduler;
		fpmas::runtime::Runtime runtime(scheduler);

		// Task used to switch index in {0, 1}
		fpmas::scheduler::detail::LambdaTask switch_index_task(
				[&index] () {index = (index+1)%2;}
				);
		fpmas::scheduler::Job switch_index({switch_index_task});

		// Data Watcher
		fpmas::io::Watcher<std::string> watcher = [&runtime, &data, &index] () {
			return data[index] + " from time step " + std::to_string(runtime.currentDate());
		};

		// An output that fetches data from `watcher` at each dump() and sends
		// it to `output_stream` using the << operator.
		fpmas::io::FormattedOutput<std::string> output(
				output_stream, watcher,
				true // Inserts new lines at each dump
				);

		// Switches index at each time step, from time step 1
		scheduler.schedule(1, 1, switch_index);
		// Performs output at each time step, after switch_index
		scheduler.schedule(0.1, 1, output.job());

		// Runs for 5 time steps
		runtime.run(5);
	}
	fpmas::finalize();
}
```
Output:
```
Hey from time step 0.000000
Ho from time step 1.000000
Hey from time step 2.000000
Ho from time step 3.000000
Hey from time step 4.000000
```
