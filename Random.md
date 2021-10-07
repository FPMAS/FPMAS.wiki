# Random

FPMAS provides two kinds of random generators: sequential and distributed
generators.

Sequential generators are used to generate the same random sequence on all
processes, while distributed generators are used to produce different random
sequences on each processes, while still being reproducible.

Random related features are contained in the [`fpmas::random`
namespace](https://fpmas.github.io/FPMAS/namespacefpmas_1_1random.html).

- [Example Set Up](#example-set-up)
- [Sequential Generators](#sequential-generators)
- [Distributed Generators](#distributed-generators)
- [Seeding Predefined Random Generators](#seeding-predefined-random-generators)
- [Random Distributions](#random-distributions)

# Example Set Up

The examples used in this tutorial are set up as follows, in a single `cpp` file:
```cpp
#include "fpmas.h"

FPMAS_DEFAULT_JSON_SET_UP();

int main(int argc, char** argv) {
	fpmas::init(argc, argv);
	{

	}
	fpmas::finalize();
}
```

# Sequential Generators

Sequential generators are basically redefinition of the [standard C++ random
generators](https://en.cppreference.com/w/cpp/numeric/random).

The following are notably defined:
- `fpmas::random::minstd_rand` (deterministic)
- `fpmas::random::mt19937` (deterministic)
- `fpmas::random::mt19937_64` (deterministic)
- `fpmas::random::random_device` (non-deterministic)

A seed can be specified for all the deterministic generators, in order to
ensure reproducibility.

The `random_device` can't be seeded, and is not reproducible, but can be used
as any other generator.

## Example

```cpp
#include "fpmas.h"

FPMAS_DEFAULT_JSON_SET_UP();

int main(int argc, char** argv) {
	fpmas::init(argc, argv);
	{
		std::cout << "== Sequential Generator (default seed) ==" << std::endl;
		fpmas::random::mt19937_64 rd;
		for(int i = 0; i < 10; i++)
			std::cout << rd() << std::endl;

		std::cout <<  "== Sequential Generator (seed: 8) ==" << std::endl;
		rd = fpmas::random::mt19937_64(8);
		for(int i = 0; i < 10; i++)
			std::cout << rd() << std::endl;

		std::cout <<  "== Sequential Generator Reproducibility (seed: 8) ==" << std::endl;
		rd = fpmas::random::mt19937_64(8);
		for(int i = 0; i < 10; i++)
			std::cout << rd() << std::endl;
	}
	fpmas::finalize();
}
```

#### Output

On two processes:
> mpiexec -n 2 ./fpmas-random-sequential

<table>
<tr><th>Rank 0</th><th>Rank 1</th></tr>
<tr>
<td><pre><code>
== Sequential Generator (default seed) ==
14514284786278117030
4620546740167642908
13109570281517897720
17462938647148434322
355488278567739596
7469126240319926998
4635995468481642529
418970542659199878
9604170989252516556
6358044926049913402
== Sequential Generator (seed: 8) ==
8930828567890437529
16926849584203755386
15906981515588336024
15864974948454100870
3717064955754180205
11817613494974652786
5684519559191850188
8542226530492980114
15212179944128918251
10624102484215572169
== Sequential Generator Reproducibility (seed: 8) ==
8930828567890437529
16926849584203755386
15906981515588336024
15864974948454100870
3717064955754180205
11817613494974652786
5684519559191850188
8542226530492980114
15212179944128918251
10624102484215572169
</code></pre></td>
<td><pre><code>
== Sequential Generator (default seed) ==
14514284786278117030
4620546740167642908
13109570281517897720
17462938647148434322
355488278567739596
7469126240319926998
4635995468481642529
418970542659199878
9604170989252516556
6358044926049913402
== Sequential Generator (seed: 8) ==
8930828567890437529
16926849584203755386
15906981515588336024
15864974948454100870
3717064955754180205
11817613494974652786
5684519559191850188
8542226530492980114
15212179944128918251
10624102484215572169
== Sequential Generator Reproducibility (seed: 8) ==
8930828567890437529
16926849584203755386
15906981515588336024
15864974948454100870
3717064955754180205
11817613494974652786
5684519559191850188
8542226530492980114
15212179944128918251
10624102484215572169
</code></pre></td>
</tr>
</table>

Random sequences are reproducible, and are exactly the same on the two
processes.

# Distributed generators

The
[`DistributedGenerator`](https://fpmas.github.io/FPMAS/classfpmas_1_1random_1_1DistributedGenerator.html)
is a wrapper around a sequential generator (defined as template argument) that
allows to produce independent but deterministic random sequences on each
processes. Distributed generators can hence be seeded as sequential generators.

#### Note
This does not change anything for the `random_device`, that is
non-deterministic anyway.

## Example

```cpp
#include "fpmas.h"

FPMAS_DEFAULT_JSON_SET_UP();

int main(int argc, char** argv) {
	fpmas::init(argc, argv);
	{
		std::cout << "== Distributed Generator (default seed) ==" << std::endl;
		fpmas::random::DistributedGenerator<> dist_rd;
		for(int i = 0; i < 10; i++)
			std::cout << dist_rd() << std::endl;

		std::cout <<  "== Distributed Generator (seed: 8) ==" << std::endl;
		dist_rd = fpmas::random::DistributedGenerator<>(8);
		for(int i = 0; i < 10; i++)
			std::cout << dist_rd() << std::endl;

		std::cout <<  "== Distributed Generator Reproducibility (seed: 8) ==" << std::endl;
		dist_rd = fpmas::random::DistributedGenerator<>(8);
		for(int i = 0; i < 10; i++)
			std::cout << dist_rd() << std::endl;
	}
	fpmas::finalize();
}
```

#### Output

On two processes:
> mpiexec -n 2 ./fpmas-random-distributed

<table>
<tr><th>Rank 0</th><th>Rank 1</th></tr>
<tr>
<td><pre><code>
== Distributed Generator (default seed) ==
6204874926517392238
631977179020359481
15262350177463864069
1275278976166057676
9823208261777837817
14575463871798177882
18372707170111505855
11780478036175976053
16845372135043671065
5730567359334639028
== Distributed Generator (seed: 8) ==
15219967064489128099
9884510173685387308
333415027364497987
11861211008504522350
16806279668531914308
13878429394841336680
8651433948778904354
10268887346747848151
6037704316304516302
9163643900792846159
== Distributed Generator Reproducibility (seed: 8) ==
15219967064489128099
9884510173685387308
333415027364497987
11861211008504522350
16806279668531914308
13878429394841336680
8651433948778904354
10268887346747848151
6037704316304516302
9163643900792846159
</code></pre></td>
<td><pre><code>
== Distributed Generator (default seed) ==
16849195202889857878
1871085612669245028
2294870969719553264
2678872468032537929
9896271551032607798
369936305187812054
930742850679778678
3847539523352305208
3604663437178641262
7648892732575037934
== Distributed Generator (seed: 8) ==
7255067476165170558
17709512313488358320
13534688814600427367
7880711385198881321
16099539081352196129
7775844610473128000
14474587245673982969
302396679106789303
4251605436143071840
17226368135453926051
== Distributed Generator Reproducibility (seed: 8) ==
7255067476165170558
17709512313488358320
13534688814600427367
7880711385198881321
16099539081352196129
7775844610473128000
14474587245673982969
302396679106789303
4251605436143071840
17226368135453926051
</code></pre></td>
</tr>
</table>

The example confirms that sequences are different on each process, but
reproducible.

# Seeding Predefined Random Generators

Several random generators are used internally by FPMAS to control the execution
of a simulation (for example, to control the agent execution order).

All those generators can be seeded using the [`fpmas::seed()`]() static method,
in order to produce different and reproducible executions. Notice that this
does **not** alter user defined generators.

# Random Distributions

FPMAS defines random distributions based on the standard [C++ random
distributions](https://en.cppreference.com/w/cpp/numeric/random). FPMAS classes
takes the same constructor argument as the corresponding C++ standard
distributions.

FPMAS distribution | Standard C++ Distribution
-------------------|---------------------------
[`fpmas::random::UniformIntDistribution`](https://fpmas.github.io/FPMAS/namespacefpmas_1_1random.html#a23dc7c593f8260da242cefd237ca8e18) | [`std::uniform_int_distribution`](https://en.cppreference.com/w/cpp/numeric/random/uniform_int_distribution)
[`fpmas::random::UniformRealDistribution`](https://fpmas.github.io/FPMAS/namespacefpmas_1_1random.html#a4ad22d20ea25e75206e433664b7a0c63) | [`std::uniform_real_distribution`](https://en.cppreference.com/w/cpp/numeric/random/uniform_real_distribution)
[`BernoulliDistribution`]() | [`std::bernoulli_distribution`](https://en.cppreference.com/w/cpp/numeric/random/bernoulli_distribution)
[`BinomialDistribution`]() | [`std::binomial_distribution`](https://en.cppreference.com/w/cpp/numeric/random/binomial_distribution)
[`fpmas::random::NormalDistribution`](https://fpmas.github.io/FPMAS/namespacefpmas_1_1random.html#ab48374532f5b05865d34cf57c8b5e868) | [`std::normal_distribution`](https://en.cppreference.com/w/cpp/numeric/random/normal_distribution)
[`fpmas::random::PoissonDistribution`](https://fpmas.github.io/FPMAS/namespacefpmas_1_1random.html#acc013969073992c63b84ea645dcf0894) | [`std::poisson_distribution`](https://en.cppreference.com/w/cpp/numeric/random/poisson_distribution)

More precisely, the following constructors are available:
- `fpmas::random::UniformIntDistribution(int a, int b)`: Generates random
  integers uniformly distributed in `[a, b]`.
- `fpmas::random::UniformRealDistribution(float a, float b)`: Generates random
  floating-point values uniformly distributed in `[a, b)`.
- `fpmas::random::BernoulliDistribution(float p)`: Generates random boolean
  values, such that the probability of obtaining `true` is `p`.
- `fpmas::random::BinomialDistribution(unsigned int t, float p)`: Generates random
  integers uniformly distributed according to a binomial distribution, with `t`
  trials and `p` as the probability to obtain `true` at each trial.
- `fpmas::random::NormalDistribution(float mean, float stddev)`: Generates
  floating-point numbers distributed according to a normal distribution
  centered on `mean`, with a standard deviation `stddev`.
- `fpmas::random::PoissonDistribution(float mean)`: Generates integer values
  distributed according to a Poisson distribution of parameter `mean`.

Moreover, the return type of each distribution can usually be configured
through template parameters. See each reference for more information.

A random generator, sequential or distributed, can then be passed to a random
distribution to generate random values, according to the properties of the
generator.

## Example

```cpp
#include "fpmas.h"

FPMAS_DEFAULT_JSON_SET_UP();

int main(int argc, char** argv) {
	fpmas::init(argc, argv);
	{
		fpmas::random::mt19937_64 rd;
		fpmas::random::DistributedGenerator<> dist_rd;

		fpmas::random::UniformIntDistribution<> int_distribution(0, 10);

		std::cout << "== Uniform Int Distribution (sequential) ==" << std::endl;
		for(int i = 0; i < 10; i++)
			std::cout << int_distribution(rd) << std::endl;

		std::cout << "== Uniform Int Distribution (distributed) ==" << std::endl;
		for(int i = 0; i < 10; i++)
			std::cout << int_distribution(dist_rd) << std::endl;

		fpmas::random::PoissonDistribution<> poisson_distribution(5);

		std::cout <<  "== Poisson Distribution (distributed) ==" << std::endl;
		for(int i = 0; i < 10; i++)
			std::cout << poisson_distribution(dist_rd) << std::endl;
	}
	fpmas::finalize();
}
```

#### Output

<table>
<tr><th>Rank 0</th><th>Rank 1</th></tr>
<tr>
<td><pre><code>
== Uniform Int Distribution (sequential) ==
8
2
7
10
0
4
2
0
5
3
== Uniform Int Distribution (distributed) ==
3
0
9
0
5
8
10
7
10
3
== Poisson Distribution (distributed) ==
7
6
4
7
3
5
8
6
5
10
</code></pre></td>
<td><pre><code>
== Uniform Int Distribution (sequential) ==
8
2
7
10
0
4
2
0
5
3
== Uniform Int Distribution (distributed) ==
10
1
1
1
5
0
0
2
2
4
== Poisson Distribution (distributed) ==
8
5
5
8
8
4
2
4
5
9
</code></pre></td>
</tr>
</table>

As shown with the `UniformIntDistribution`, a distribution can be passed either
a generated or distributed random number generator, what alters the output on
each processes accordingly.
