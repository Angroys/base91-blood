# base91-blood: a port of the Python library base91 in Blood

base91-blood is an independent port of part of the Python library [base91](https://github.com/aberaud/base91-python) 1.0.1 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: binary data as text with 91 characters, shorter than Base64. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/encoding.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`encode` and `decode`, which skips characters outside the alphabet

**Limits:** `encode` takes bytes or bytearray, and `decode` takes text.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/base91-blood.git
cd base91-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("base91")
```

## Tests

3 tests in Blood, and 447 cases with the same result as the original. The port refused 1 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Encode 10 KB | 3.42 | 0.0366 | 94 times faster |
| Decode 10 KB | 3.14 | 0.0355 | 88 times faster |
| Encode 300 keys of 32 bytes | 2.94 | 0.547 | 5.4 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can base91-blood replace the Python library base91?

Only for the part it covers: `encode` and `decode`, which skips characters outside the alphabet. `encode` takes bytes or bytearray, and `decode` takes text. For input it does not cover it stops with an error. You build it yourself, and importing base91 still loads the original.

### Is base91-blood faster than base91?

In the main task (Encode 10 KB) this project measured 3.42 ms for the original and 0.0366 ms for the Blood version, which is 94 times faster. No measured task was slower.

### Does base91-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under BSD-3-Clause, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
