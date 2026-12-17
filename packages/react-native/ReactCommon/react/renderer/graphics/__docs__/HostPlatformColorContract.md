# Host Platform Color Contract

[🏠 Home](../../../../../../../__docs__/README.md)

The shared color code in [`Color.cpp`](../Color.cpp) relies on each platform's
`HostPlatformColor.h` behaving the same way.
[`tests/HostPlatformColorContract.h`](../tests/HostPlatformColorContract.h)
writes that behavior down as a check that runs against any host, including one
maintained in another repository. Running it needs no iOS or Android app.

## 🚀 Usage

### The contract

For colors made from RGBA bytes or from fractions (not semantic or dynamic
platform colors):

| Host function                               | Must return                                           |
| ------------------------------------------- | ----------------------------------------------------- |
| `red/green/blue/alphaFromHostPlatformColor` | each channel as a number from 0 to 255                |
| `colorComponentsFromHostPlatformColor`      | each channel as a fraction from 0 to 1                |
| `hostPlatformColorFromRGBA`                 | a color whose channels read back as the given bytes   |
| `hostPlatformColorFromComponents`           | a color whose channels read back as the nearest bytes |
| `hostPlatformColorIsColorMeaningful`        | `true` exactly when alpha is not 0                    |

`alphaFromColor`, `redFromColor`, `greenFromColor` and `blueFromColor` round the
channel getters to a byte. On a host whose getters return fractions, they return
0 or 1 for every color.

### Run the check

The check runs with the other ReactCommon C++ tests, which need the Android SDK
(for its CMake) and a C++20 compiler. From the repository root:

```sh
yarn install
./gradlew :private:react-native-fantom:testReactCommon
```

To rerun only this check after that build, with the SDK's `ctest`:

```sh
ctest --test-dir private/react-native-fantom/build/tester/react-common-tests \
  -R HostPlatformColorContractTest --output-on-failure
```

Without the Android SDK, any C++20 compiler and GoogleTest can build the color
tests on their own:

```sh
RC=packages/react-native/ReactCommon
G=$RC/react/renderer/graphics
c++ -std=c++20 -I $RC -I $G/platform/cxx -I <googletest>/include \
  $G/Color.cpp $G/ColorComponents.cpp $G/tests/ColorTest.cpp \
  $G/tests/HostPlatformColorContractTest.cpp \
  <googletest>/lib/libgtest.a <googletest>/lib/libgtest_main.a -o color_tests
./color_tests
```

[`HostPlatformColorContractTest.cpp`](../tests/HostPlatformColorContractTest.cpp)
runs the check against three providers. A provider is a struct with a `Color`
type and static functions with the names the check calls.

- `HostPlatformColorFunctions`: the `HostPlatformColor.h` the build compiles. It
  must pass.
- `FloatHostProvider`: a host that stores four floats instead of a packed
  integer. It must pass, which shows the contract does not depend on how a host
  stores colors.
- `FractionChannelHostProvider`: the same host with channel getters that return
  fractions. The test passes when the check rejects it.

### Check your own host

Build the check with your platform's `HostPlatformColor.h` on the include path
and `ColorComponents.cpp` linked, and call it with no provider:

```cpp
#include <gtest/gtest.h>
#include <react/renderer/graphics/tests/HostPlatformColorContract.h>

TEST(MyHostColorTest, meetsContract) {
  EXPECT_EQ(
      facebook::react::test::hostPlatformColorContractViolations(),
      std::vector<std::string>{});
}
```

Each line the check returns names the function, the input and the value it
expected. To model a host without building it, write a provider like
`FloatHostProvider` and pass it as the template argument.

### See a failure

To see what a broken host reports, point `floatHostMeetsContract` at the broken
provider:

```diff
   EXPECT_EQ(
-      hostPlatformColorContractViolations<FloatHostProvider>(),
+      hostPlatformColorContractViolations<FractionChannelHostProvider>(),
       std::vector<std::string>{});
```

The test then fails with 27 violations, starting with:

```text
red(fromRGBA(255, 255, 255, 255)) is 1, expected 255
```

and including:

```text
red(fromRGBA(170, 187, 204, 255)) is 0.666667, expected 170
```

Undo the change before you open a pull request.

### Report what you find

- **Your host fails the check:** report it to the repository that maintains your
  host, with the lines the check printed.
- **A host in this repository fails it:** `buildHostMeetsContract` fails on that
  platform's build. Open a bug report here with the lines it printed.
- **You think the contract itself is wrong:** open an issue or a pull request
  here that changes the check and says which host needs the change.

For example, a report to a host's repository:

> **Description:** `redFromHostPlatformColor` returns a fraction, so
> `redFromColor(colorFromRGBA(170, 187, 204, 255))` returns 1.
>
> **Expected:** 170.
>
> **Actual:** 1. Every channel reads as 0 or 1, so a color packed from these
> getters is `0x01010101` for opaque white and `0x00000000` for `0x44112233`.
>
> **Steps to reproduce:** add a test that expects
> `hostPlatformColorContractViolations()` to return nothing to the host's C++
> tests. It fails with
> `red(fromRGBA(170, 187, 204, 255)) is 0.666667, expected 170` and 26 more
> violations. `FractionChannelHostProvider` in React Native's
> `HostPlatformColorContractTest.cpp` models the same behavior.

## 📐 Design

The check calls a host only through a provider, so the same check runs against
the host the build compiles and against a model of any other host. It compares
rounded bytes, so hosts that store floats and hosts that store packed integers
both pass. It uses inputs that never land halfway between two bytes, so every
host rounds them the same way.

## 🔗 Relationship with other systems

### Part of

- Graphics primitives in `react/renderer/graphics`.

### Used by this

- The `HostPlatformColor.h` in each `platform/` folder and
  [`ColorComponents.h`](../ColorComponents.h): the functions and type the check
  calls.
